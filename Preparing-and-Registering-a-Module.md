
> **Module engineering guide.** How to take a trained detection model and register it with the [Risk Scoring Framework](#) as a conforming module. The worked example is a **scam text classifier** built on a MobileBERT-class encoder, but the model is treated as a black box throughout: any model that meets the requirements in §2 can be packaged the same way.

The [Risk Scoring Engine](#) is a **module host**. It contains no detection logic. Every harm-category decision comes from a module that satisfies the contract and is registered at runtime. The engine orchestrates, fuses, thresholds, and explains; **the module detects**.

This page covers what happens *after* you have a model: fitting it to the engine's budgets, mapping its outputs to engine signals, calibrating it for fusion, packaging and signing the bundle, implementing `execute()`, and registering it.

> **Out of scope.** Dataset construction, label taxonomy design, and training are model-engineering concerns and are not covered here. This page assumes a trained classifier that emits a probability distribution over your classes.

We package `scam_text_onnx_v2`, the module Risk Scoring §4.8 references. Its heuristic companion `scam_rules_v1` registers separately against the same category and the engine fuses their scores. Neither knows the other exists.

---

## Table of Contents

1. [What the Engine Expects](#1-what-the-engine-expects)
2. [Model Requirements](#2-model-requirements)
3. [Fitting the Budgets](#3-fitting-the-budgets)
4. [Signal Mapping](#4-signal-mapping)
5. [Calibration](#5-calibration)
6. [Conformance Gates](#6-conformance-gates)
7. [Bundle Assembly](#7-bundle-assembly)
8. [The execute() Implementation](#8-the-execute-implementation)
9. [Registration](#9-registration)
10. [Pre-Registration Checklist](#10-pre-registration-checklist)
11. [Common Pitfalls](#11-common-pitfalls)

---

## 1. What the Engine Expects

The engine interacts with every module through **three artifacts only**. Nothing else is visible:

1. **The `ModuleManifest`**: the contract (capabilities, budgets, thresholds, hashes).
2. **The bundle**: the signed package of model or rule artifacts.
3. **The `ModuleResult`** returned by `execute()`.

### 1.1 The manifest is the contract

Every field has a concrete consequence at registration or runtime:

| Field | Consequence if wrong or missing |
|-------|---------------------------------|
| `moduleId` | Registration rejected; must be globally unique. |
| `category` | Routed to the wrong fusion bucket, or rejected. |
| `version` (semver) | Rollback and hot-swap logic breaks. |
| `moduleType` | Wrong execution adapter selected (the heuristic adapter has no inference session). |
| `supportedModalities` | The `SignalBundle` is pre-filtered to these; undeclared signals are never passed. |
| `modelRefs[].hash` | Mismatch quarantines the module, which then never executes. |
| `performanceBudget.maxLatencyMs` | Exceeded, and the module goes `DEGRADED`. |
| `performanceBudget.maxMemoryMb` | Registration rejected on low-memory device tiers. |
| `recommendedThresholds[profile]` | Advisory only, but a bad value skews the profile band the operator inherits. |
| `runtimeRequirements` | Wrong backend selected, or module skipped on incompatible devices. |
| `integrityHashes.bundle` | Bundle rejected before any code runs. |

### 1.2 `execute()` is the only interface

The engine calls `execute(signals)` **exactly once per scoring event per active module** and calls no other method. It receives a `SignalBundle` pre-filtered to declared modalities and returns a `ModuleResult` within `maxLatencyMs`.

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

**Accuracy is optimized within the budgets, not the other way around.** A module that is more accurate but exceeds its latency budget is timed out and degraded, which helps no one.

---

## 2. Model Requirements

Four requirements. A model that meets them can be packaged as a module regardless of architecture, framework, or how it was trained.

| Requirement | Value | Why |
|---|---|---|
| **Output shape** | Probability distribution over classes, summing to 1 | The engine fuses raw probabilities. Use softmax, never sigmoid. |
| **Bundle size** | ≤ 8 MB, all artifacts included | Registration limit. Covers the model, tokenizer, vocabulary, and every JSON file. |
| **P90 latency** | ≤ 30 ms for a text module (Stage 2), ≤ 80 ms for an image module (Stage 3) | Fits the engine's progressive ladder. Measured including any tokenization or tensor work inside `execute()`. |
| **Peak memory** | Declare what you measure | Registration checks each module against platform maximums. Declaring the ceiling when you use a fraction of it blocks other modules on low-memory tiers. |

**The example.** A quantized MobileBERT-class encoder with a reduced vocabulary lands near 6 MB and comfortably inside the Stage 2 latency budget, which is why it works as a reference. Nothing on this page depends on that choice.

**Other models can be brought inside the budgets.** Standard reduction techniques apply: INT8 quantization, vocabulary pruning for text models (the embedding table usually dominates, so this is the largest single lever), knowledge distillation into a smaller student, layer reduction, and shorter input sequences or lower input resolution. What matters to the engine is the four numbers above, not how you reached them.

**Heuristic modules skip §2 and §3 entirely.** A rule set has no model to fit; it ships `ruleRefs` in place of `modelRefs` and everything from §4 onward is identical.

---

## 3. Fitting the Budgets

Two constraints in the runtime are worth knowing before you export, because both fail silently.

**Export with fixed input shapes.** Set `dynamic_axes=None`, opset 16, no custom ops, and no unbounded reshapes. Pad every input to its declared maximum. Dynamic axes either fail at trace time or produce wrong output in the browser with no error.

**Validate in a real browser, not Node.** The WASM and Node builds of the inference runtime share weights but differ in execution. A model that passes in Node can be wrong in the browser. Run a headless-browser inference test before signing.

For a text model there is a third: **the tokenizer is not part of the model graph.** It runs in JavaScript inside `execute()`, which means it ships as a bundle artifact, counts against the size budget, and counts against the latency budget. Any divergence between the tokenizer used in training and the one shipped in the bundle produces confidently wrong scores with no error anywhere. Test round-trip token-ID equality against the training tokenizer on a fixed sample set.

Record measured latency and memory in `benchmark_report.json`. Those numbers become the values you declare in the manifest, with headroom.

---

## 4. Signal Mapping

The engine receives class-level detail through `ModuleResult.signals`, not through your class names. Map each class to a stable signal ID and a weight.

| Model class | Engine signal ID | Weight | Notes |
|---|---|---:|---|
| `safe` | _(none emitted)_ | 0.00 | No signal; zero contribution. |
| `urgency_pressure` | `urgency_cue` | 0.35 | Alone, stays below the gate on `general`. |
| `prize_reward` | `reward_scam_language` | 0.80 | The signal Risk Scoring §8.1 shows this module emitting. |
| `financial_fraud` | `investment_fraud_language` | 0.95 | High severity, high confidence when it fires. |
| `phishing_credential` | `credential_harvest_lure` | 1.00 | Maximum. |

Three rules govern the mapping.

**One signal ID per severity tier.** If two classes share an identifier, outcomes at 0.80 and 1.00 produce identical explanation text and a reviewer reading the audit trail cannot tell them apart.

**Signal IDs must match `explanationTemplate` exactly.** Unrecognized IDs are logged as diagnostic warnings and produce an incomplete explanation.

**The composite score is a weighted sum over the distribution**, which is why the output must sum to 1: the result is then guaranteed to land in `[0,1]` without clamping.

```js
const WEIGHTS = {
  safe: 0.00, urgency_pressure: 0.35,
  prize_reward: 0.80, financial_fraud: 0.95, phishing_credential: 1.00,
};
function compositeScore(probs) {
  return Object.entries(WEIGHTS)
    .reduce((sum, [cls, w]) => sum + (probs[cls] ?? 0) * w, 0);
}
```

### 4.1 Advisory thresholds

The manifest declares one advisory float per profile in `recommendedThresholds`. The engine's banding uses configuration-owned tables; your value informs the operator, it does not set the bands. Set them conservatively, and raise them later by manifest update without retraining.

| Target profile | Recommended | Notes |
|---|---:|---|
| `child_safe` | 0.15 | Prize and reward framing is heavily targeted at minors. |
| `student` | 0.10 | Most conservative. |
| `enterprise` | 0.40 | Phishing exposure justifies stricter than `general`. |
| `general` | 0.55 | Matches the value Risk Scoring §4.8 uses. |
| `custom` | omit | Operator-defined outside the module. |

---

## 5. Calibration

The fusion layer averages module scores as **raw probabilities**. An uncalibrated model that emits 0.97 for legitimate copy distorts every downstream computation, and the engine cannot detect it, because module internals are opaque.

This matters more in a fused category than a standalone one. `scam_text_onnx_v2` is averaged with `scam_rules_v1`, whose scores come from rule weights and are calibrated by construction. A systematically overconfident ML module drags every fused scam score upward.

Target **ECE ≤ 0.05** on a held-out calibration set drawn from validation, never test. Temperature scaling is the usual first choice and is preferred for out-of-distribution robustness; isotonic regression is the fallback when temperature scaling leaves ECE above roughly 0.07.

What the engine cares about is the artifact, not the method:

```json
{
  "method": "temperature_scaling",
  "temperature": 1.83,
  "fitted_on": "scam_eval_v1.2_val"
}
```

**Write `method` even at its default.** `execute()` branches on it, and a worker that only divides logits by `temperature` will silently ship an uncalibrated model when the file contains isotonic bins instead.

---

## 6. Conformance Gates

A module conforms when all three gates pass. Accuracy alone is not conformance.

**Runtime.** P90 within the declared `maxLatencyMs` with headroom; peak memory at or below the declared `maxMemoryMb`; warm-start under 200 ms; total bundle under 8 MB. Latency measured end to end inside `execute()`, including tokenization or tensor materialization.

**Calibration.** ECE ≤ 0.05 on the held-out calibration set, and `execute()` demonstrably applies the method recorded in `calibration.json`.

**Accuracy and bias.** Your targets, plus per-subgroup false-positive rates reported in `model_card.md`. The engine does not enforce accuracy thresholds; the operator enabling your module does. What the engine enforces is that the model card exists and records them.

For a scam module the subgroup that matters most is legitimate financial and retail advertising, because those share vocabulary with fraud and blocking them is the most visible failure the module can produce. Report that rate separately from the general safe-class rate.

---

## 7. Bundle Assembly

### 7.1 Structure

```
scam_text_onnx_v2/
├── manifest.json          ← the contract
├── model.int8.onnx        ← quantized classifier
├── tokenizer.json         ← normalization + tokenization rules
├── vocab.txt              ← vocabulary
├── calibration.json       ← calibration parameters
├── labels.json            ← index → class mapping
├── thresholds.json        ← per-profile recommendations
├── preprocessing.json     ← input serialization rules
├── model_card.md          ← REQUIRED: training data, limits, subgroup rates
├── benchmark_report.json  ← REQUIRED: measured latency and memory
└── integrity.sha256       ← per-artifact digests
```

`tokenizer.json` and `vocab.txt` are load-bearing artifacts, not documentation. A vocabulary mismatch is undetectable at runtime, so both are hashed like the model.

### 7.2 Two levels of hashing

They are not the same value, and conflating them is a common silent mistake.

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

`modelRefs[].hash` is checked when each artifact is fetched. `integrityHashes.bundle` is checked before any code runs. Computing the bundle digest from the model file alone leaves the tokenizer, vocabulary, calibration, and manifest unprotected.

Any deterministic walk order works, provided the verifier uses the same one. Fix it once and record it alongside the signing key.

Compute digests as the **last** release step, after the final model. A hash committed before the final build quarantines the bundle at load.

### 7.3 The manifest

```json
{
  "moduleId":   "scam_text_onnx_v2",
  "category":   "scam",
  "version":    "2.1.0",
  "moduleType": "ml",
  "supportedModalities": ["text", "ocr"],
  "modelRefs": [
    { "name": "classifier", "url": "/modules/scam_text_onnx_v2/model.int8.onnx", "hash": "sha256:<model_digest>" },
    { "name": "tokenizer",  "url": "/modules/scam_text_onnx_v2/tokenizer.json",  "hash": "sha256:<tokenizer_digest>" },
    { "name": "vocabulary", "url": "/modules/scam_text_onnx_v2/vocab.txt",       "hash": "sha256:<vocab_digest>" }
  ],
  "runtimeRequirements": { "wasmRequired": true, "webGpuPreferred": false },
  "performanceBudget":   { "maxLatencyMs": 60, "maxMemoryMb": 24 },
  "recommendedThresholds": { "child_safe": 0.15, "student": 0.10, "enterprise": 0.40, "general": 0.55 },
  "recommendedActions": { "low": "label", "medium": "label", "high": "blur", "critical": "block" },
  "fusionWeights": { "scam_text_onnx_v2": 1.0 },
  "explanationTemplate": "Scam detection identified: {signals}.",
  "integrityHashes": { "bundle": "sha256:<bundle_digest>" },
  "lastUpdated": "2026-06-01T00:00:00Z"
}
```

`maxLatencyMs: 60` against a P90 target of 30 ms is deliberate. The budget is the timeout ceiling before the engine marks the module `DEGRADED`, not the performance to aim for. Leave headroom for cold caches and slow devices.

`webGpuPreferred: false` because a small encoder over short inputs does not recover the cost of GPU dispatch; WASM is the more predictable path.

Sign the bundle with ECDSA P-256. Nothing executes before the signature verifies.

> `recommendedActions` uses AEGIS canonical actions (`label`, `blur`, `block`). Manifests authored with legacy whitepaper actions (`warn`, `mask`) are normalized on load. **TODO: confirm the normalization table.**

---

## 8. The execute() Implementation

The only code the engine runs, inside a Worker spawned by the Module Runtime Manager.

```ts
async function execute(signals: SignalBundle): Promise<ModuleResult> {
  const t0 = now();

  const text   = serializeFields(signals.text, signals.ocrText);  // training format
  const ids    = tokenize(text, vocab);                           // in JS, counts against budget
  const logits = await session.run(ids);                          // session warmed at load
  const probs  = calibrate(logits, calibration);                  // temperature or isotonic

  return {
    category:    "scam",
    score:       compositeScore(probs),      
    confidence:  confidenceBand(max(probs)),   // high / medium_high / medium / low
    signals:     signalsAbove(probs),
    moduleId:    "scam_text_onnx_v2",
    moduleType:  "ml",
    latencyMs:   now() - t0,
    uncertainty: 1 - max(probs),
  };
}
```

```js
// ocrText is present only when the OCR gate fired. Never assume it.
const ocr = signals.ocrText?.lines.join(" ") ?? "";
const text = serializeFields(signals.text, ocr);
const { logits } = await session.run({ input_ids: tokenize(text, vocab) });
```

**If your module consumes images**, the input side differs in one important way. `signals.images[]` supplies `ImageHandle` objects whose `tensor(shape)` is a **lazy method, not a property**, resolved inside the Worker only when an image stage runs. Passing the method reference to `session.run()` instead of awaiting it is the most common integration bug in image modules.

---

## 9. Registration

```ts
// 1. Register by manifest: validates schema and verifies the bundle signature.
const handle = await aegis.modules.register(manifest);
//    Internally: validateManifest() → verifyBundleSignature() → registry.add()
//    Throws on schema error or bad signature. Artifacts are NOT loaded yet.

// 2. Enable for the profiles that should run it.
aegis.modules.enable("scam_text_onnx_v2", "child_safe");
aegis.modules.enable("scam_text_onnx_v2", "student");
aegis.modules.enable("scam_text_onnx_v2", "enterprise");
aegis.modules.enable("scam_text_onnx_v2", "general");
//    Enabling does not load artifacts; loading stays lazy.

// 3. (Optional) Disable for a profile: unloads artifacts if no profile uses it.
aegis.modules.disable("scam_text_onnx_v2", "custom");
```

Register `scam_rules_v1` the same way. Both target `category: "scam"` and the engine fuses their scores.

What happens next, per the [module lifecycle](#):

1. `REGISTERED`: manifest validated, signature verified; artifacts not loaded.
2. `LOADING`: on first use or idle prefetch, artifacts fetched and each hash verified. A mismatch quarantines the module, which then never executes.
3. `WARM`: session created and warmed with a dummy input.
4. `ACTIVE`: `execute()` called per scoring event for the active profile.
5. `DEGRADED`: on timeout or error, dropped for the scan and retried next event at reduced confidence.

Gating through configuration, without code:

```js
const aegis = new Aegis({
  apiKey: "aegis_dev_...",
  targetProfile: "child_safe",
  riskScoring: { modules: { enabled: ["scam", "phishing", "adult_content", "gambling"] } }
});
```

Hot-swapping to a new version happens between scans: download, verify hashes, initialize in parallel, drain the old instance, swap the registry entry, unload. Any failure rolls back to the pinned version.

**Registration is identical for every module type.** `register(manifest)`, then `enable(moduleId, profile)`. The registry treats ML, heuristic, and hybrid modules the same.

---

## 10. Pre-Registration Checklist

- [ ] `manifest.json` validates; `moduleId` is globally unique; `category` is correct.
- [ ] `supportedModalities` matches what `execute()` actually consumes.
- [ ] Model emits a distribution summing to 1 (softmax, not sigmoid).
- [ ] `performanceBudget` reflects measured P90 and peak memory, declaring what you use rather than the platform maximum.
- [ ] Measured latency includes tokenization or tensor materialization, not just `session.run()`.
- [ ] Runtime and training tokenizers produce identical token IDs on a fixed sample set.
- [ ] Per-profile `recommendedThresholds` set conservatively for every enabled profile.
- [ ] Every `modelRefs[].hash` matches its artifact, including tokenizer and vocabulary.
- [ ] `integrityHashes.bundle` covers the whole bundle, not the model alone.
- [ ] Bundle signed (ECDSA P-256); signature verifies locally.
- [ ] Digests computed as the last release step, after the final model.
- [ ] `model_card.md` records training data, limits, and subgroup false-positive rates.
- [ ] `benchmark_report.json` records P50/P90/P99 on reference hardware.
- [ ] Calibration applied, ECE ≤ 0.05, and `execute()` branches on `calibration.method`.
- [ ] Total bundle size, all artifacts included, under 8 MB.
- [ ] `execute()` validated in a real browser, not just Node.

---

## 11. Common Pitfalls

| Pitfall | Symptom | Fix |
|---|---|---|
| Tokenizer drift between training and runtime | Confidently wrong scores, no error anywhere | Ship the tokenizer as a hashed artifact; test round-trip token IDs. |
| Sigmoid output head | Scores don't sum to 1; composite score can exceed 1; fusion distorted | Use softmax; the engine expects a distribution. |
| Latency measured on `session.run()` only | Passes benchmarks, goes `DEGRADED` in production | Tokenization and tensor work run inside `execute()` and count. |
| Declaring the maximum memory budget | Blocks other modules from registering on low tiers | Declare measured peak. |
| Treating `ImageHandle.tensor` as a property | `session.run()` receives a function; inference fails or returns garbage | It is a lazy method: `await signals.images[0].tensor(SHAPE)`. |
| Assuming `ocrText` is present | Throws on DOM-text creatives | It appears only when the OCR gate fires; guard it. |
| Temperature-only calibration path | Isotonic params ignored; model ships uncalibrated | Branch on `calibration.method`. |
| Bundle hash from the model only | Tokenizer, vocabulary, and calibration unprotected | Hash every file for `integrityHashes.bundle`. |
| Hash committed before final build | Bundle quarantined at load | Compute digests last. |
| `dynamic_axes` left enabled | Trace failure, or silently wrong results in the browser | Export with `dynamic_axes=None`, opset 16, fixed padded shapes. |
| Testing only in Node | Crashes or wrong results only in the browser | Run a browser inference test before signing. |
| Two classes sharing one signal ID | Different severities produce identical explanation text | One signal ID per severity tier. |

---


## See Also

- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework): the engine contract this module satisfies
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction): produces the `CreativeSnapshot` behind the `SignalBundle`
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration): `riskScoring.modules.*` and profiles
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine): threshold tables and binding actions
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)
