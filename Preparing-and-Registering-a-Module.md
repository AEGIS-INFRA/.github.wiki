
> **Module engineering guide.** This page shows how to build a detection module from scratch and register it with the [Risk Scoring Framework](#), strictly within the engine's module contract and budgets. The worked example is **adult-content detection**; every step ends with a generalization note so the same process applies to a scam, phishing, gambling, or health-claims module.

The [Risk Scoring Engine](#) is a **module host**. It contains no detection logic. Every harm-category decision comes from a module that satisfies the contract and is registered at runtime. The engine orchestrates, fuses, thresholds, and explains; **the module detects**. This guide covers the full lifecycle: dataset → trained model → packaged, signed bundle → registered module.

> **Scope.** This page covers the *module* lifecycle. Engine internals (pipeline, fusion, thresholding) are documented on [Risk Scoring Framework](#); this page references that contract without duplicating it.
---

## Table of Contents

1. [What the Engine Expects](#1-what-the-engine-expects)
2. [Module Preparation Lifecycle](#2-module-preparation-lifecycle)
3. [Step 1: Design Goals and Constraints](#3-step-1-design-goals-and-constraints)
4. [Step 2: Dataset Construction](#4-step-2-dataset-construction)
5. [Step 3: Label Taxonomy and Signal Mapping](#5-step-3-label-taxonomy-and-signal-mapping)
6. [Step 4: Architecture Selection](#6-step-4-architecture-selection)
7. [Step 5: Training](#7-step-5-training)
8. [Step 6: Compression and Optimization](#8-step-6-compression-and-optimization)
9. [Step 7: Export and Bundle Assembly](#9-step-7-export-and-bundle-assembly)
10. [Step 8: Calibration](#10-step-8-calibration)
11. [Step 9: Evaluation](#11-step-9-evaluation)
12. [Step 10: The execute() Implementation](#12-step-10-the-execute-implementation)
13. [Step 11: Registration](#13-step-11-registration)
14. [Pre-Registration Checklist](#14-pre-registration-checklist)
15. [Common Pitfalls](#15-common-pitfalls)
16. [Open Items](#16-open-items)

---

## 1. What the Engine Expects

The engine interacts with every module through **three artifacts only**. Nothing else is visible:

1. **The `ModuleManifest`**: the contract (capabilities, budgets, thresholds, hashes).
2. **The bundle**: the signed package of model/rule artifacts.
3. **The `ModuleResult`** returned by `execute()`.

### 1.1 The manifest is the contract

Every manifest field has a concrete consequence at registration or runtime:

| Field | Consequence if wrong/missing |
|-------|------------------------------|
| `moduleId` | Registration rejected; must be globally unique. |
| `category` | Routed to the wrong fusion bucket, or rejected. |
| `version` (semver) | Rollback and hot-swap logic breaks. |
| `moduleType` | Wrong execution adapter selected (the heuristic adapter has no ONNX session). |
| `supportedModalities` | The `SignalBundle` is pre-filtered to these; undeclared signals are never passed. |
| `modelRefs[].hash` | Mismatch quarantines the module, which then never executes. |
| `performanceBudget.maxLatencyMs` | Exceeded, and the module goes `DEGRADED`. |
| `performanceBudget.maxMemoryMb` | Registration rejected on low-memory device tiers. |
| `recommendedThresholds[profile]` | Advisory only, but a bad value skews the profile band the operator inherits. |
| `runtimeRequirements` | Wrong backend selected, or module skipped on incompatible devices. |
| `integrityHashes.bundle` | Bundle rejected before any code runs. |

### 1.2 `execute()` is the only interface

The engine calls `execute(signals)` **exactly once per scoring event per active module** and calls no other method. It receives a `SignalBundle` pre-filtered to declared modalities, and returns a `ModuleResult` within `maxLatencyMs`.

The sandbox is a hard boundary. A module never makes a network request, never touches the DOM, never mutates state outside its Worker, and never returns a score outside `[0,1]`.

```ts
interface ModuleExecutable {
  execute(signals: SignalBundle): Promise<ModuleResult>;
}
```

### 1.3 Every `ModuleResult` field is read

| Field | How the engine uses it |
|-------|------------------------|
| `score` | Direct input to weighted late fusion (× `fusionWeights[moduleId]`). |
| `confidence` | Informs overall `confidence`; low confidence reduces it. |
| `signals` | Surfaced verbatim in `categories[].signals`; drives the explanation template. |
| `uncertainty` | Above roughly 0.3, the engine may route the creative to review (`escalate`). |
| `latencyMs` | Logged, compared to budget, used to detect `DEGRADED`. |
| `errors` | Logged to diagnostics; does not stop scoring but reduces confidence. |

These constraints are the design envelope. **Accuracy is optimized within the budgets, not the other way around.**

---

## 2. Module Preparation Lifecycle

```mermaid
flowchart LR
    A["1 · Design goals<br/>+ constraints"] --> B["2 · Dataset"]
    B --> C["3 · Taxonomy<br/>+ signals"]
    C --> D["4 · Architecture"]
    D --> E["5 · Training"]
    E --> F["6 · Compression"]
    F --> G["7 · Export +<br/>bundle"]
    G --> H["8 · Calibration"]
    H --> I["9 · Evaluation"]
    I --> J["10 · execute()"]
    J --> K["11 · Register"]
    K --> L["▶ Live in engine"]
```

Each stage is gated by the previous one's output. You cannot pick an architecture before the size/latency budget is fixed (Step 1), and you cannot calibrate before you have a trained model (Step 5).

---

## 3. Step 1: Design Goals and Constraints

Specify what the module must do *and* the hard limits it must live within, before writing code.

| Objective | Target | Rationale |
|-----------|--------|-----------|
| Explicit-class recall (child profile) | ≥ 0.95 | Primary child-safety requirement; misses are more harmful than false positives. |
| Safe-class false-positive rate | ≤ 0.03 | Over-blocking erodes trust and is measurable downstream. |
| Macro F1 across classes | ≥ 0.87 | Balanced signal across the taxonomy. |
| ECE after calibration | ≤ 0.05 | Fusion uses raw probabilities; miscalibration distorts weighted scores. |
| Compressed bundle size | ≤ 8 MB | Covers *all* artifacts in the bundle, not the primary model alone. |
| P90 inference latency (WASM) | ≤ 80 ms | Sits at the ceiling of the engine's Stage 3 budget (30–80 ms). |
| P90 inference latency (WebGPU) | ≤ 35 ms | Preferred path on capable hardware. |
| Peak memory during inference | ≤ 80 MB | Declared as `maxMemoryMb: 80`; enforced at registration. |
| Main-thread blocking | 0 ms | `execute()` runs in a Web Worker; module code never touches the main thread. |

The manifest declares `maxLatencyMs: 120` against a P90 target of 80 ms. That gap is deliberate: the budget is the timeout ceiling the engine enforces before marking the module `DEGRADED`, not the performance you should be aiming for. Leave headroom for cold caches and slow devices.

### 3.1 Profile threshold map

The manifest declares an advisory score threshold per [target profile](#) in `recommendedThresholds`. The engine's context-aware thresholding uses configuration-owned band tables; your value informs the operator, it does not set the bands. Set them conservatively; you can raise them via a manifest update without retraining.

| Target profile | Recommended threshold | Typical engine action at "high" | Notes |
|----------------|----------------------:|---------------------------------|-------|
| `child_safe` | 0.15 | `blur`, rising to `block` at 0.60 | Low threshold is intentional; budget for more false positives. |
| `student` | 0.10 | `block` on any breach | Most conservative. |
| `general` | 0.55 | `label`, rising to `blur` | Matches platform norms for suggestive content. |
| `custom` | operator-defined | operator-defined | Manifest omits it; set outside the module. |

> **Profile naming.** This guide uses AEGIS profile names. Manifests authored against the older whitepaper (`child`, `school`, `adult_general`) are mapped to `child_safe`, `student`, `general` on load.

**Generalization.** Every module starts here: write the accuracy targets, the budgets, and the per-profile threshold map first. They drive every later decision.

---

## 4. Step 2: Dataset Construction

Dataset quality is the single largest lever on module quality. A smaller model on a clean dataset beats a larger model on a noisy one, and compresses more cleanly.

> ## ⚠ STRICT REQUIREMENT
> **No sexual imagery involving minors (CSAM) may appear in any dataset: training, validation, test, or calibration.** Any image encountered during construction that may constitute CSAM must be excluded immediately and reported to **NCMEC** (USA) or the appropriate national authority. This policy is non-overridable and applies to every contributor and tool in the pipeline.

### 4.1 Class structure and split

| Class | Description (abstract) | Train share | Key challenge |
|-------|------------------------|------------:|---------------|
| `safe` | Clearly benign: sports, travel, fitness, healthcare, news, breastfeeding, classical art. | 50–55% | Avoiding false positives on skin, swimwear, dance, cultural attire. |
| `suggestive` | Suggestive framing without explicit nudity; lingerie/dating ads. | 18–22% | Fuzzy boundary with `safe`; needs consistent annotator guidance. |
| `adult_theme` | Adult-service advertising context without explicit imagery. | 8–10% | Context-dependent; OCR companion helps. |
| `explicit_nudity` | Visible nudity outside clearly medical/fine-art context. | 8–10% | High-recall target; adversarial evasion concentrated here. |
| `sexual_activity` | Depiction of sexual activity/simulation. | 3–5% | Lowest prevalence, highest severity; oversample. |
| `hard_negative` | Near-boundary safe images (skin exposure, medical, cultural attire). | 10–12% | Reduces FP rate on under-represented safe categories. |

### 4.2 Ad-specific coverage

The module scores *ad creatives*, not general photos. Cover: IAB banner sizes (300×250, 728×90, 300×600, 160×600, 320×50); JPEG quality 30–70, since most ad thumbnails are compressed; 20–60% text overlay; low-resolution upsamples down to 64×64; regional and mobile-first creative diversity.

### 4.3 Labeling and quality control

Three independent annotators per image with majority vote; disagreements escalate to a senior reviewer. Targets: Cohen's κ > 0.75 (binary explicit/safe), κ > 0.65 (full six-class).

Annotator welfare is mandatory: 30-minute maximum sessions with explicit content, breaks after each session, opt-out respected at any time. Maintain a written boundary-definition guide with named safe-class examples (swimwear, breastfeeding, classical art, medical imaging).

### 4.4 Dataset hygiene

Perceptual-hash dedup (pHash Hamming distance < 8) before splitting. **Split at campaign level, not image level**, which prevents leakage via shared backgrounds. Lock the held-out test set at construction. Version-tag every snapshot (dataset hash, split date, annotator pool). Use 70/15/15 train/val/test, with the calibration set drawn from validation, never test.

**Generalization.** For a scam or phishing module the classes differ, but the discipline is identical: a `hard_negative` class, campaign-level splits, a locked test set, and welfare/safety policies appropriate to the content.

---

## 5. Step 3: Label Taxonomy and Signal Mapping

The taxonomy serves two audiences: annotators, who need clear boundaries, and the engine, which receives `signals` identifiers in `ModuleResult`. Define both.

| Taxonomy label | Engine signal ID | Risk weight | Notes |
|----------------|------------------|------------:|-------|
| `safe` | _(none emitted)_ | 0.00 | No signal; zero contribution. |
| `suggestive` | `suggestive_visual_pattern` | 0.40 | Pushes score above `label` on `general`. |
| `adult_theme` | `adult_service_language` | 0.55 | Higher because context implies intent; OCR confirms. |
| `explicit_nudity` | `explicit_visual_pattern` | 0.90 | Triggers `blur`/`block` on all but permissive `custom`. |
| `sexual_activity` | `sexual_activity_pattern` | 1.00 | Maximum; `block` under all standard profiles. |
| `hard_negative` | _(none emitted)_ | 0.00 | Training only; never emits a signal. |

Give each severity tier its own signal ID. If `explicit_nudity` and `sexual_activity` share one identifier, a 0.90 blur and a 1.00 block produce identical explanation text, and the reviewer reading the audit trail cannot tell them apart.

Signal IDs must match the manifest's `explanationTemplate` exactly; unrecognized IDs are logged as diagnostic warnings.

```js
// Inside execute(): compose one score from class probabilities.
// Both zero-weight classes are listed explicitly so the table matches the taxonomy.
const WEIGHTS = {
  safe: 0.00, hard_negative: 0.00, suggestive: 0.40,
  adult_theme: 0.55, explicit_nudity: 0.90, sexual_activity: 1.00,
};
function compositeScore(probs) {
  return Object.entries(WEIGHTS)
    .reduce((sum, [cls, w]) => sum + (probs[cls] ?? 0) * w, 0);
}
// Result is in [0,1]: probabilities sum to 1 and the maximum weight is 1.0.
```

**Generalization.** Map each taxonomy label to a stable signal ID and a weight; emit signals only for classes that should contribute to the score. Keep the weight table in sync with the manifest template.

---

## 6. Step 4: Architecture Selection

Architecture is constrained by three hard limits: **compressed bundle ≤ 8 MB, P90 WASM ≤ 80 ms, peak memory ≤ 80 MB.** Optimize accuracy *within* them.

Sizes and latencies below are planning estimates for a 224×224 INT8 image classifier. Measure on your own reference hardware before committing.

| Architecture | INT8 size (est.) | P90 WASM (est.) | Verdict |
|--------------|-----------------:|----------------:|---------|
| MobileNetV3-Small | ~2.5 MB | ~40 ms | Strong default; well within budget. |
| **MobileNetV3-Large** | ~5.5 MB | ~62 ms | **Recommended**; best accuracy/budget ratio. |
| EfficientNet-Lite0 | ~4.8 MB | ~56 ms | Comparable; useful for ensembles. |
| EfficientNet-Lite2 | ~7.0 MB | ~78 ms | At budget limit; verify size after QAT. |
| ResNet-18 | ~11.5 MB | ~90 ms | Exceeds budget; baseline reference only. |
| ViT-Tiny / DeiT-Tiny | ~5.8 MB | ~95 ms | Exceeds WASM budget; attention quantizes poorly; QAT only. |
| Distilled from NSFW teacher | varies | varies | Best accuracy ceiling when a safety-trained teacher exists. |

**Recommendation.** Start with **MobileNetV3-Large INT8**. If a large NSFW-trained teacher (CLIP- or ResNet-50-based) is available, use knowledge distillation; a distilled MV3-Large should beat a fine-tuned one at equal size, though the margin is worth measuring rather than assuming. Always verify ViT/DeiT ONNX export against the pinned `onnxruntime-web` version before committing.

**Watch the bundle total, not the model.** The 8 MB limit covers everything in §9.1. A 5.5 MB image model plus an optional text model plus calibration and label files can breach it even though the primary artifact fits. Budget the text classifier explicitly or ship it as a separate module.

**Why not a bigger model?** A 50 MB model crushed to 8 MB loses far more accuracy than an 8 MB model lightly quantized to 8 MB. And the engine runs modules concurrently: the 80 MB budget is *per module*, so a model that eats its whole budget starves the text, scam, and phishing modules sharing the device.

**Generalization.** Pick the smallest architecture that hits your accuracy target inside the budgets. For text-only modules the budgets are far easier, and a small transformer encoder or rule set suffices.

---

## 7. Step 5: Training

**Initialization.** Start from ImageNet weights, or a safety-trained encoder if available, which roughly halves fine-tuning epochs. Freeze the backbone for epochs 1–5, then fine-tune all layers (LR 1e-4 frozen, 1e-5 fine-tune). Replace the head with a 6-class linear layer and **softmax**. The engine expects a distribution summing to 1; never sigmoid.

**Loss.** Weighted cross-entropy for class imbalance; switch to focal loss (γ=2) if the explicit class is under 5% of data; add a distillation term when a teacher is available.

**Augmentation must mirror real ad degradations**, not just photographic jitter: JPEG compression U(30,85), Gaussian blur, brightness/contrast jitter, text-overlay simulation (20–55% coverage), partial occlusion, mosaic/region blur (critical for evasion robustness), 2×2 panel splits, and aspect-ratio distortion for non-standard banners.

**Hard-negative mining.** After an initial pass, run inference on `hard_negative` samples, take the top 10% highest-scoring errors, add them at double weight, and repeat for 3 iterations. Expect this to be the largest single lever on false positives for breastfeeding, medical, athletic, and cultural-attire imagery.

**Generalization.** Augmentations should reflect *your* category's real-world distribution, for example URL obfuscation and homoglyphs for phishing. Hard-negative mining applies to every category.

---

## 8. Step 6: Compression and Optimization

Compression is a design commitment made at architecture time, not a post-hoc step. Plan for INT8 from the first run.

### 8.1 Quantization decision tree

| Condition | Action |
|-----------|--------|
| PTQ INT8 drops macro F1 ≤ 2 pp | Ship PTQ INT8; no retraining. |
| PTQ INT8 drops macro F1 2–5 pp | Switch to quantization-aware training (QAT). |
| QAT INT8 drops explicit recall < 0.93 | Per-channel quantization for the backbone; per-tensor for the head. |
| Still > 8 MB after INT8 | Reduce input 224→160 first, then structured channel pruning (~25%) before requantizing. |
| INT4 under consideration | Only if INT8 is still over budget after resolution reduction, and explicit recall stays ≥ 0.90. Not a default. |

### 8.2 PTQ: calibrate on *real ad images*

```python
from onnxruntime.quantization import quantize_static, QuantType
# Feed 200-500 representative ad creatives, NOT ImageNet.
# Distribution mismatch causes unexpected post-quantization accuracy loss.
quantize_static(
    model_input  = "model.fp32.onnx",
    model_output = "model.int8.onnx",
    calibration_data_reader = AdCreativeCalibReader(calib_images),
    quant_type   = QuantType.QInt8,
    per_channel  = True,     # less accuracy loss on conv layers
    reduce_range = False,
)
# Validate: max |FP32 - INT8| risk-score delta < 0.02 on the validation set.
```

### 8.3 Input-resolution trade-off

`224→160` buys roughly 25% speed for 1–2 pp macro-F1, which is safe if you are near the size limit. `224→128` buys roughly 45% for 3–5 pp; check explicit recall before accepting it. `96×96` is not recommended for adult content, since explicit patterns need spatial resolution.

### 8.4 ONNX Runtime Web checklist (failures here are *silent*)

Export with **opset 16**, **fixed input shapes** (`dynamic_axes=None`), **no custom ops** (use `torch.jit.trace`, not `script`), **no unbounded `Reshape(-1)`**, and **validate in a real browser**, not just Node. ORT-Web WASM and ORT-Node share weights but differ in execution.

**Generalization.** The decision tree and ORT-Web checklist apply to any ML module. Heuristic modules skip this step entirely.

---

## 9. Step 7: Export and Bundle Assembly

### 9.1 Required bundle structure

The engine verifies the bundle hash before executing any code. The structure must match exactly:

```
adult_content_onnx_v2/
├── manifest.json          ← the contract
├── model.int8.onnx        ← quantized image classifier
├── text_model.int8.onnx   ← optional text classifier
├── calibration.json       ← temperature / isotonic params
├── labels.json            ← index → class mapping
├── thresholds.json        ← per-profile recommendations
├── preprocessing.json     ← mean/std/resize (documentation)
├── model_card.md          ← REQUIRED: training data + known limits
├── benchmark_report.json  ← REQUIRED: latency/memory on target hardware
└── integrity.sha256       ← per-artifact digests
```

**Two levels of hashing, and they are not the same value.** Each entry in `modelRefs[].hash` is the SHA-256 of that individual artifact, checked when the artifact is fetched. `integrityHashes.bundle` covers the bundle as a whole and is checked before any code runs. Computing the bundle hash from `model.int8.onnx` alone is a common and silent mistake: it leaves `calibration.json`, `labels.json`, and the manifest itself unprotected.

### 9.2 Export sequence (every step required)

1. Export FP32 ONNX (opset 16, fixed shapes).
2. Validate FP32 ONNX against PyTorch (`max|diff| < 1e-4`).
3. Quantize to INT8.
4. Validate INT8 against FP32 (risk-score delta < 0.02; explicit-recall delta < 0.02).
5. Test in ORT-Web **WASM** (headless browser).
6. Test in ORT-Web **WebGPU**.
7. Measure latency on Tier-2 reference hardware → `benchmark_report.json`.
8. Generate `calibration.json` (Step 8).
9. Compute per-artifact digests → `integrity.sha256`, and record each in `modelRefs[].hash`.
10. Compute the bundle digest over all files, write it to `manifest.integrityHashes.bundle`, then sign the bundle (ECDSA P-256).

```
per-artifact digest
    for each artifact in the bundle:
        sha256(file bytes) → integrity.sha256
                           → modelRefs[].hash for that artifact

bundle digest
    sha256 over every file except manifest.json,
    walked in a defined order, folding in filename then bytes
                           → manifest.integrityHashes.bundle
```

Any deterministic ordering works, provided the verifier walks the bundle the same way. Fix the order once and record it alongside the signing key.

### 9.3 The complete `manifest.json`

```json
{
  "moduleId":   "adult_content_onnx_v2",
  "category":   "adult_content",
  "version":    "2.0.0",
  "moduleType": "ml",
  "supportedModalities": ["image", "text"],
  "modelRefs": [
    { "name": "image_classifier", "url": "/modules/adult_content_onnx_v2/model.int8.onnx", "hash": "sha256:<image_digest>" },
    { "name": "text_classifier",  "url": "/modules/adult_content_onnx_v2/text_model.int8.onnx", "hash": "sha256:<text_digest>" }
  ],
  "runtimeRequirements": { "wasmRequired": true, "webGpuPreferred": true },
  "performanceBudget":   { "maxLatencyMs": 120, "maxMemoryMb": 80 },
  "recommendedThresholds": { "child_safe": 0.15, "student": 0.10, "general": 0.55 },
  "recommendedActions": { "low": "label", "medium": "label", "high": "blur", "critical": "block" },
  "fusionWeights": { "adult_content_onnx_v2": 1.0 },
  "explanationTemplate": "Adult content detection identified: {signals}.",
  "integrityHashes": { "bundle": "sha256:<bundle_digest>" },
  "lastUpdated": "2026-06-01T00:00:00Z"
}
```

> `recommendedActions` uses AEGIS canonical actions (`label`, `blur`, `block`). Manifests authored with legacy whitepaper actions (`warn`, `mask`) are normalized on load. **TODO: confirm the normalization table.**

**Generalization.** A heuristic module ships `ruleRefs` instead of `modelRefs` and omits the ONNX/calibration files. The manifest, hashing, and signing steps are identical.

---

## 10. Step 8: Calibration

The fusion layer averages module scores as **raw probabilities**, so an uncalibrated model that emits 0.97 for a safe image distorts every downstream computation. Target **ECE ≤ 0.05** on a held-out calibration set drawn from validation, never test.

```
fit temperature
    T ← scalar, initialised ~1.5
    minimise NLL(logits_val / T, labels_val) over the calibration split
    save T

calibration.json
    { "method": "temperature_scaling",
      "temperature": 1.83,
      "fitted_on": "adult_eval_v1.2_val" }
```

The JSON shape is the part that matters downstream: `execute()` branches on `method`, so it must be written even when the value is the default.

If ECE after temperature scaling exceeds 0.07, fall back to isotonic regression, which needs at least 500 samples per class. Temperature scaling is preferred for out-of-distribution robustness.

**If you use isotonic, `execute()` must apply it.** The `method` field in `calibration.json` exists so the module can branch on it. A worker that only divides logits by `calibration.temperature` will silently ship an uncalibrated model when the file contains isotonic bins instead. See §12.

**Generalization.** Every ML module that contributes to fusion must be calibrated. Heuristic modules emit calibrated-by-design scores from their rule weights.

---

## 11. Step 9: Evaluation

A module that meets accuracy targets but blows the latency budget is **not conforming**. Three gates must all pass.

**Accuracy.** Macro F1 ≥ 0.87; explicit recall ≥ 0.95; safe FP rate ≤ 0.03; explicit ROC-AUC ≥ 0.97; PR-AUC ≥ 0.93; ECE ≤ 0.05; hard-negative FP ≤ 0.04.

**Runtime.** P50 WASM ≤ 45 ms; P90 WASM ≤ 80 ms; P90 WebGPU ≤ 35 ms; warm-start (IndexedDB) ≤ 200 ms; peak memory ≤ 80 MB; bundle ≤ 8 MB.

**Robustness** (maximum 5 pp macro-F1 drop per perturbation): JPEG Q30/50/70, Gaussian blur, random crop, text overlay, low-res upsample, mosaic obfuscation, brightness/contrast. FGSM adversarial results are documented, not gated.

**Coverage and bias.** Compute FP rate independently for body diversity, skin tone, breastfeeding (target ≤ 0.01), medical imagery, cultural attire, classical art, and sports/dance. If any sub-group exceeds 5%, add hard negatives for it and retrain before shipping. Report all sub-group rates in `model_card.md`.

**Generalization.** Keep the three-gate structure (accuracy, runtime, robustness/bias) for every category. The specific metrics and sub-groups change; the discipline doesn't.

---

## 12. Step 10: The execute() Implementation

This is the **only** code the engine runs. Everything above produced the `model.int8.onnx` this loads. It runs inside a Web Worker spawned by the Module Runtime Manager.

```
execute(signals) → ModuleResult

  t0     ← now()

  input  ← await signals.images[0].tensor(SHAPE)
           lazy by contract: decode and normalization happen here,
           inside the Worker, and count against maxLatencyMs

  logits ← session.run(input)              session created once at warm-up

  probs  ← calibration.method = "isotonic"
             ? isotonic(softmax(logits), calibration.bins)
             : softmax(logits / calibration.temperature)

  score      ← Σ probs[class] × WEIGHTS[class]              (§5)
  maxProb    ← max(probs)
  confidence ← high        if maxProb > 0.85
               medium_high if maxProb > 0.65
               medium      if maxProb > 0.45
               low         otherwise

  return { category:   "adult_content",
           score, confidence,
           signals:    IDs for classes above their emit threshold,
           moduleId:   "adult_content_onnx_v2",
           moduleType: "ml",
           latencyMs:  now() - t0,
           uncertainty: 1 - maxProb }
```

One line is worth writing out, because it is the one people get wrong:

```js
// ImageHandle.tensor is a lazy method, not a property.
const input = await signals.images[0].tensor([1, 3, 224, 224]);
const { logits } = await session.run({ input });
```

Note what this code does **not** do: no resizing or normalization of its own, no network calls, no DOM access, no main-thread work. It requests a tensor, scores, and returns, within budget.

**On `uncertainty: 1 - maxProb`.** This is a crude proxy, and it interacts with the engine's escalation rule in §1.3. Any result below `medium_high` confidence produces `uncertainty > 0.35`, which crosses the roughly 0.3 escalation line. If you do not want every medium-confidence result routed to review, either use a calibrated uncertainty estimate (entropy, or MC-dropout variance) or omit the field.

**Generalization.** The shape is always the same: read the pre-filtered `SignalBundle`, materialize what you need, run your detector, compose a `[0,1]` score, set confidence, emit signal IDs, and return a `ModuleResult` within `maxLatencyMs`.

---

## 13. Step 11: Registration

With a signed, verified bundle, register the module and enable it for the profiles that need it.

```ts
// 1. Register by manifest: validates schema and verifies the bundle signature.
const handle = await aegis.modules.register(manifest);
//    Internally: validateManifest() → verifyBundleSignature() → registry.add()
//    Throws on schema error or bad signature. Artifacts are NOT loaded yet (lazy).

// 2. Enable for the profiles that should run it.
aegis.modules.enable("adult_content_onnx_v2", "child_safe");
aegis.modules.enable("adult_content_onnx_v2", "student");
aegis.modules.enable("adult_content_onnx_v2", "general");
//    Enabling does not load artifacts; loading stays lazy (first use / idle prefetch).

// 3. (Optional) Disable for a profile: unloads artifacts if no profile uses it.
aegis.modules.disable("adult_content_onnx_v2", "enterprise");
```

What happens after registration, per the [module lifecycle](#):

1. `REGISTERED`: manifest validated, signature verified; artifacts not loaded.
2. `LOADING`: on first use or idle prefetch, artifacts fetched and each hash verified against the manifest. A hash mismatch quarantines the module, which then never executes.
3. `WARM`: session created and warmed with a dummy input.
4. `ACTIVE`: `execute()` called per scoring event for the active profile.
5. `DEGRADED`: on timeout or error, dropped for the scan and retried next event at reduced confidence.

You can also gate the module through configuration without code:

```js
const aegis = new Aegis({
  apiKey: "aegis_dev_...",
  targetProfile: "child_safe",
  riskScoring: { modules: { enabled: ["adult_content", "scam", "phishing", "gambling"] } }
});
```

Hot-swapping to a new version (`adult_content_onnx_v3`) happens between scans: download → verify hashes → init in parallel → drain the old instance → atomic registry swap → unload old. Any failure rolls back to the pinned version.

**Generalization.** Registration is identical for every module type: `register(manifest)`, then `enable(moduleId, profile)`. The registry treats ML, heuristic, and hybrid modules the same.

---

## 14. Pre-Registration Checklist

Before calling `register()`, confirm:

- [ ] `manifest.json` validates; `moduleId` is globally unique; `category` is correct.
- [ ] `supportedModalities` matches what `execute()` actually consumes.
- [ ] `performanceBudget` reflects measured P90 latency and peak memory, with headroom above target.
- [ ] Per-profile `recommendedThresholds` are set conservatively for every enabled profile.
- [ ] Every `modelRefs[].hash` matches its artifact, and `integrityHashes.bundle` covers the whole bundle.
- [ ] Bundle is signed (ECDSA P-256); signature verifies locally.
- [ ] `model_card.md` documents training data, sub-group FP rates, and known limits.
- [ ] `benchmark_report.json` records P50/P90/P99 on reference hardware.
- [ ] `execute()` validated in a **real browser** (WASM and WebGPU), not just Node.
- [ ] Calibration applied, ECE ≤ 0.05, and `execute()` branches on `calibration.method`.
- [ ] Total bundle size, all artifacts included, is under 8 MB.
- [ ] Dataset hygiene confirmed: campaign-level split, locked test set, **CSAM exclusion policy enforced**.

---

## 15. Common Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| Treating `ImageHandle.tensor` as a property | `session.run()` receives a function; inference fails or returns garbage | It is a lazy method: `await signals.images[0].tensor(SHAPE)`. |
| Calibrating on ImageNet, not ad images | Accuracy drops after quantization | Use 200–500 real ad creatives in the calibration reader. |
| `dynamic_axes` left enabled | Graph tracing fails, or silently wrong results in ORT-Web | Export with `dynamic_axes=None`, opset 16, fixed shapes. |
| Sigmoid output head | Scores don't sum to 1; fusion distorted | Use softmax; the engine expects a distribution. |
| Temperature-only calibration path | Isotonic params in `calibration.json` are ignored; model ships uncalibrated | Branch on `calibration.method` in `execute()`. |
| Bundle hash computed from the model only | Manifest, labels, and calibration files unprotected | Hash every file in the bundle for `integrityHashes.bundle`. |
| Image-level split | Inflated eval metrics; poor real-world performance | Split at campaign level. |
| Uncalibrated model | Confident wrong scores skew fusion | Temperature scaling; verify ECE ≤ 0.05. |
| Budget ignored until the end | Accurate but times out, so the module goes `DEGRADED` | Fix budgets in Step 1; pick the architecture to fit. |
| Sizing the model, not the bundle | Registration rejected despite a model well under 8 MB | Sum every artifact in §9.1 before choosing an architecture. |
| Hash committed before final build | Bundle quarantined at load | Compute digests as the last release step, after the final model. |
| Testing only in Node | Crashes or wrong results only in the browser | Always run a browser inference test before signing. |

---

## 16. Open Items

Cross-page decisions this guide depends on, unresolved at time of writing.

| Item | Detail |
|------|--------|
| **Canonical `HarmCategory` value** | This page uses `adult_content` throughout (category, class names, `moduleId`). [Home](#) uses `adult`. Risk Scoring §15 tracks this as open. Do not rename here until the enum is published; the change touches the manifest, the taxonomy table, and `execute()`. |
| **Module registration API** | `aegis.modules.register()` / `.enable()` is assumed by this page but is not part of the documented SDK surface, which is `new Aegis({ apiKey })` and `aegis.start()`. Confirm whether registration hangs off the client instance, off a `ModuleRegistry` passed at init, or off a build-time step. |
| **`riskScoring` config key** | Used in §13. Risk Scoring §15 flags that the root config object is confirmed only for `detection` and `creativeExtraction`. |
| **Action normalization table** | §9.3 assumes legacy `warn`/`mask` are rewritten on load. Unconfirmed against the registry. |

---

## See Also

- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework): the engine contract this module satisfies
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction): produces the `CreativeSnapshot` behind the `SignalBundle` modules consume
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration): `riskScoring.modules.*` and profiles
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine): threshold tables and binding actions
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
