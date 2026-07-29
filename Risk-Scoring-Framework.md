# Risk Scoring Framework

> **Component deep-dive.** Design specification for the `RiskScoringEngine`: the middle layer of AEGIS CORE that consumes a [`CreativeSnapshot`](#) from the extractor, runs harm-category modules over it, fuses their outputs, and emits a **risk assessment** to the [Policy Engine](#).

```
Upstream  ── CreativeExtractor      → CreativeSnapshot (detection + extraction)
Middle    ── RiskScoringEngine      → RiskAssessment   (scoring, this page)
Downstream── PolicyEngine           → binding Decision (enforcement, overrides)
```

**The engine is a module host, not a classifier.** It contains no detection logic. Every harm-category decision comes from a *module* satisfying a fixed contract. The engine orchestrates, fuses, scores, and explains; the module detects.


---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [Core Data Contracts](#3-core-data-contracts)
4. [Module System and Lifecycle](#4-module-system-and-lifecycle)
5. [Runtime Execution Model](#5-runtime-execution-model)
6. [Fusion and Thresholding](#6-fusion-and-thresholding)
7. [Explanation and Confidence](#7-explanation-and-confidence)
8. [Output and the Policy Boundary](#8-output-and-the-policy-boundary)
9. [Worked Example](#9-worked-example)
10. [Engine Procedure](#10-engine-procedure)
11. [Configuration](#11-configuration)
12. [Metrics and Events](#12-metrics-and-events)
13. [Privacy and Security](#13-privacy-and-security)
14. [Failure Modes](#14-failure-modes)
15. [Open Design Questions](#15-open-design-questions)

---

## 1. Design Goals

- **Local-first privacy.** All inference runs on-device. Nothing about the creative or the user's browsing leaves the machine for scoring.
- **Model agnosticism.** A module can use ONNX, TensorFlow.js, transformers.js, a rule engine, or any mix. The engine never learns which.
- **Extensibility over harm categories.** New categories are added by registering a module, without changing the pipeline.
- **Graceful degradation.** Memory limits, missing acceleration, load failures, and timeouts don't crash the host. The assessment always completes, possibly at reduced confidence.

Two browser constraints shape everything downstream: end-to-end P90 under 300 ms, and no more than ~5 ms of main-thread block per scan. Both are targets to tune against.

---

## 2. Architecture

<img width="500" alt="Architecture diagram" src="https://github.com/user-attachments/assets/959e7dbd-ef05-4979-b929-1b9262dbe9b7" />

| Component | Responsibility |
| --- | --- |
| **Input Adapter** | Validates and normalizes the incoming `CreativeSnapshot`; rejects malformed input. |
| **Signal Extraction Layer** | Derives a typed `SignalBundle` containing text fields, an OCR gate, lazy image handles, layout, behavioural data, and context. |
| **Module Registry** | Catalog of registered modules with manifests, versions, and integrity hashes. |
| **Module Runtime Manager** | Loads, initializes, executes, and unloads modules within declared budgets. |
| **Heuristic Rule Engine** | Executes JSON rule sets for `heuristic` modules. |
| **ML Inference Adapter** | Abstracts inference runtimes behind a single `InferenceSession` interface. |
| **Progressive Inference Scheduler** | Runs stages in cost order, applies early exit, and materializes tensors on demand. |
| **Multimodal Fusion Layer** | Merges `ModuleResult` objects into per-category scores. |
| **Context-Aware Thresholding** | Maps fused scores to risk levels using profile band tables. |
| **Explanation Builder** | Composes rationale from triggered signals and supporting evidence. |
| **Model Integrity & Version Manager** | Verifies signatures and hashes and manages pinning and rollback. |
| **Diagnostics & Local Telemetry** | Stores local per-session data; aggregated telemetry is opt-in. |

**Module opacity.** The engine doesn't inspect module internals. It knows the manifest, the returned `ModuleResult`, and whether the module finished within budget. Nothing else. That's what allows a model to be swapped without revalidating the pipeline.

---

## 3. Core Data Contracts

### 3.1 `SignalBundle`

Derived from a `CreativeSnapshot` and passed to modules, pre-filtered to each module's declared modalities.

```ts
interface SignalBundle {
  text: {
    headline?: string; bodyText?: string; ctaText?: string;
    disclaimer?: string; sponsorLabel?: string; all: string;
  };
  ocrText?: { lines: string[]; confidence: number };
  images: ImageHandle[];
  layout: { widthPx: number; heightPx: number; hasOverlay: boolean; zIndex: number };
  behavioral: { redirectChain?: string[]; unusualMutations?: boolean };
  context: { targetProfile: TargetProfile; jurisdiction: string; deviceTier: 1 | 2 | 3 };
}

interface ImageHandle {
  region: "primary" | "thumbnail" | "background";
  naturalWidth: number;
  naturalHeight: number;
  tensor(shape: [1, 3, number, number]): Promise<Float32Array>;
}
```

Text, layout, and context are materialized eagerly because they're cheap. **Image tensors are lazy, and this is load-bearing:** a `[1,3,224,224]` tensor is 150k floats, and the ladder in §5.2 is built so image stages often never run. Tensors resolve inside the scheduler's Worker right before an image stage needs them, never during signal extraction and never on the main thread.

Modules don't resize or normalize. They request a shape and get it prepared.

### 3.2 `ModuleManifest`

```ts
interface ModuleManifest {
  moduleId: string;                       
  category: HarmCategory;
  version: string;                        
  moduleType: "ml" | "heuristic" | "hybrid";
  supportedModalities: Modality[];        // "text" | "image" | "ocr" | "layout"
  modelRefs?: ModelRef[];                 // URLs + integrity hashes (ML)
  ruleRefs?: RuleSetRef[];                // URLs + hashes (heuristic)
  inputRequirements: InputSpec;
  runtimeRequirements: RuntimeSpec;       // wasmRequired? webGpuPreferred?
  fusionWeights: FusionWeights;
  recommendedThresholds: Record<TargetProfile, number>;   
  recommendedActions: Record<RiskLevel, EnforcementAction>;
  explanationTemplate: string;
  performanceBudget: { maxLatencyMs: number; maxMemoryMb: number };
  integrityHashes: { bundle: string };    
  lastUpdated: string;                   
}
```

`recommendedThresholds` is a single advisory float per profile: the module author's opinion about where their score turns actionable.

### 3.3 `ModuleResult`

```ts
interface ModuleResult {
  category: HarmCategory;       // matches the manifest, always
  score: number;                // [0.0, 1.0]
  confidence: "low" | "medium" | "medium_high" | "high";
  signals: string[];
  evidence?: ModuleEvidence;
  latencyMs: number;
  moduleId: string;
  moduleType: "ml" | "heuristic" | "hybrid";
  uncertainty?: number;         // [0,1]
  errors?: ModuleError[];       // non-fatal
}
```

### 3.4 `CategoryResult`

One `CategoryResult` can aggregate several modules, so it carries a contributor list rather than a single `moduleId`.

```ts
interface CategoryResult {
  category: HarmCategory;
  score: number;                // fused
  level: RiskLevel;             // "none" | "low" | "medium" | "high" | "critical"
  appliedThreshold: number;
  profile: TargetProfile;
  confidence: Confidence;
  signals: string[];            // union of contributor signals
  contributingModules: Array<{
    moduleId: string;
    moduleType: "ml" | "heuristic" | "hybrid";
    score: number;              // pre-fusion
    weight: number;             // applied during fusion
  }>;
}
```

### 3.5 `RiskAssessment`

```ts
interface RiskAssessment {
  overallRisk: "none" | "low" | "medium" | "high" | "critical";
  overallScore: number;
  categories: CategoryResult[];
  recommendedAction: EnforcementAction;   // advisory
  explanation: string;
  confidence: "low" | "medium" | "medium_high" | "high";
  targetProfile: TargetProfile;
  stagesExecuted: string[];
  inferenceLatencyMs: number;
  privacyMode: { localOnly: boolean; containsRawContent: boolean };
}
```

---

## 4. Module System and Lifecycle

### 4.1 Module types

- **`heuristic`**: JSON rule sets. Cheap, fast (1–5 ms *(proposed)*), brittle, fully explainable.
- **`ml`**: quantized on-device models.
- **`hybrid`**: a combination.

Several modules can target the same category; results are fused ([§6](#6-fusion-and-thresholding)).

### 4.2 Registration

The registry validates schema and types, checks semver, requires at least one modality, verifies budgets against platform maximums, confirms artifact URLs are well-formed, and requires an integrity hash for every artifact.

### 4.3 Loading and caching

Artifacts wont be loaded at registration. They're fetched on first use or prefetched at idle, and cached by URL + integrity hash. A hash mismatch invalidates the entry and forces a fresh download.

### 4.4 Profile gating

Each `TargetProfile` (`child_safe`, `student`, `enterprise`, `general`, `custom`) carries a module enable map. A disabled module is skipped entirely: not loaded, no Worker, nothing charged against the budget. Profile changes take effect on the next scan.

### 4.5 Signing and verification

Bundles are signed. Nothing executes before the signature checks out and every artifact matches its hash. A failure quarantines the module and the engine carries on with the rest. Unverified code never runs, under any configuration.

### 4.6 Capability checks

Before init, the manager checks the browser against `runtimeRequirements`. A module requiring `SharedArrayBuffer` + COOP/COEP won't activate without them; a module that merely prefers WebGPU falls back to WASM. Every check and fallback is logged.

### 4.7 Version swapping

Swaps happen between scans, never mid-inference: verify new artifacts → initialize in parallel → drain the old instance → swap atomically → unload. Any failure rolls back to the pinned version.

### 4.8 Illustrative manifests

Values below are plausible starting points, not tuned.

```json
{
  "moduleId": "scam_text_onnx_v2",
  "category": "scam",
  "version": "2.1.0",
  "moduleType": "ml",
  "supportedModalities": ["text", "image"],
  "runtimeRequirements": { "wasmRequired": true, "webGpuPreferred": true },
  "performanceBudget": { "maxLatencyMs": 120, "maxMemoryMb": 80 },
  "recommendedThresholds": { "child_safe": 0.15, "general": 0.55, "student": 0.10 },
  "recommendedActions": { "high": "blur", "critical": "block" },
  "integrityHashes": { "bundle": "sha256:..." }
}
```

```json
{
  "moduleId": "gambling_rules_v1",
  "category": "gambling",
  "version": "1.4.2",
  "moduleType": "heuristic",
  "supportedModalities": ["text", "ocr", "layout"],
  "performanceBudget": { "maxLatencyMs": 5, "maxMemoryMb": 2 },
  "recommendedThresholds": { "child_safe": 0.30, "general": 0.65, "student": 0.25 },
  "recommendedActions": { "medium": "label", "high": "blur", "critical": "block" },
  "integrityHashes": { "bundle": "sha256:..." }
}
```

Six Canonical actions are supported.  `allow`, `label`, `blur`, `block`, `escalate`, `report`. The registry rewrites legacy  terms on load: `mask → blur`, `warn → label`, `defer → escalate`, `alert → report`.

### 4.9 Lifecycle states

<img width="781" alt="image" src="https://github.com/user-attachments/assets/ffd193de-2c4e-46d6-ac8f-0558d1653539" />


| State | Meaning |
|-------|---------|
| `UNREGISTERED` | Manifest not yet submitted. |
| `REGISTERED` | Manifest validated; artifacts not loaded. |
| `LOADING` | Artifacts being fetched and verified. |
| `WARM` | Loaded; session ready; warmed. |
| `ACTIVE` | Executing on the current request. |
| `DEGRADED` | Non-fatal error; retried next scan; reduced confidence. |
| `DISABLED` | Disabled for the active profile. |
| `QUARANTINED` | Verification failed; never executes. |
| `UNLOADED` | Artifacts released. |

### 4.10 The `execute()` contract

`execute(signals)` is the only method the engine calls on a module. It returns a `ModuleResult` within `maxLatencyMs`, measured around the whole call including any `tensor()` materialization.

**The sandbox is a hard boundary.** A module is designed never to make a network request, touch the DOM, mutate state outside its Worker, and return a score outside `[0,1]`. 

The runtime manager bounds every call. On expiry it synthesizes a degraded result and moves the module to `DEGRADED`.

---

## 5. Runtime Execution Model

### 5.1 Worker isolation

Module inference runs in dedicated Workers, spawned at warm-up and kept alive across scans so no scan pays spawn cost. Transfer materialized tensors rather than cloning them. The main thread does two things per scan: submit the snapshot, receive the assessment.

### 5.2 Progressive inference ladder

Stages run in cost order; expensive stages are gated.

*Budgets are targets to tune against, not measurements.*

| Stage | Operation | Budget (proposed) | Gating |
|-------|-----------|-------------------|--------|
| 1 | Heuristic rules + text patterns | 1–5 ms | Always runs. |
| 2 | Text classifier | 10–30 ms | Stage 1 ambiguous, or per profile. |
| 3 | Image classifier on primary crop | 30–80 ms | Image present and budget allows. First tensor materialization. |
| 4 | OCR + OCR-text classification | 50–150 ms | Image-dominant creative with no DOM text. |
| 5 | Embedding similarity | 20–50 ms | Borderline cases only. |
| 6 | Full multimodal fusion | full budget | Conflicting signals or score near threshold. |

### 5.3 Scheduling rules

- **Early exit.** On a critical-level score the scheduler fuses what it has and emits with a reduced `stagesExecuted` set, unless the profile demands a full pass.
- **Category gating.** Only modules enabled for the profile run; disabled categories cost nothing.
- **Memory.** On deviceTier 3 the scheduler drops image and OCR stages.
- **Caching.** Cache assessments by snapshot content hash, invalidated on module-version or profile change. Within a scan, cache tensors per requested shape.

---

## 6. Fusion and Thresholding

### 6.1 Fusion

```
FUSE(results, weights) -> fused score

    mean  <- weighted mean of result.score over results,
            weight = weights[result.moduleId], default 1.0
    floor <- highest score among heuristic results exceeding
            CRITICAL_FLOOR (proposed: 0.95), else 0
    return  max(mean, floor)
```


### 6.2 Thresholding

Bands are per-category and per-profile not global. A gambling score of `0.50` lands at `high` under `child_safe` and `medium` under `general`.

```
FUNCTION BAND(score, category, profile)
    RETURNS (level, appliedThreshold)

    t ← threshold table for (category, profile) = { low, medium, high, critical }

    level ← critical  if score ≥ t.critical
            high      if score ≥ t.high
            medium    if score ≥ t.medium
            low       if score ≥ t.low
            none      otherwise

    return level, (t[level] if level ≠ none else 0)
```

### 6.3 Overall score

Max-anchored, so one severe category dominates rather than being averaged away. Inputs are fused category scores, not raw module scores.

```
OVERALL(categories) → level, score

    triggered ← categories where level ≠ none
    if empty: return none, 0

    score ← 0.7 · max(triggered.score) + 0.3 · mean(triggered.score)
    return LEVEL_FOR(score), score
```

> **Where thresholding lives.** The engine computes per-category *levels* and an *advisory* action. The `PolicyEngine` applies overrides, allowlists, blocked-category rules, and the protection-level ceiling to produce the binding action. Band tables are documented on [Policy & Decisions](#).

---

## 7. Explanation and Confidence

Every assessment is explainable. The Explanation Builder composes rationale from each triggering module's `explanationTemplate` and `signals`. For example: *"Reward/gambling-style solicitation; betting terms and bonus-offer language detected."* This string is safe to surface in a `label` or `blur` interstitial.

Confidence is reported separately from score. Under `riskScoring.confidence.minForAutoAction`, low-confidence non-`allow` results downgrade toward `escalate` instead of acting automatically.

---

## 8. Output and the Policy Boundary

### 8.1 Assessment shape

Worked by hand from [§9](#9-worked-example) to show field relationships, not captured output.

```json
{
  "overallRisk": "high",
  "overallScore": 0.795,
  "categories": [
    {
      "category": "scam",
      "score": 0.81,
      "level": "high",
      "appliedThreshold": 0.55,
      "profile": "general",
      "confidence": "high",
      "signals": ["reward_scam_language", "urgency_cue"],
      "contributingModules": [
        { "moduleId": "scam_rules_v1",     "moduleType": "heuristic", "score": 0.78, "weight": 1.0 },
        { "moduleId": "scam_text_onnx_v2", "moduleType": "ml",        "score": 0.84, "weight": 1.0 }
      ]
    },
    {
      "category": "deceptive_claim",
      "score": 0.71,
      "level": "medium",
      "appliedThreshold": 0.45,
      "profile": "general",
      "confidence": "medium_high",
      "signals": ["unverifiable_offer"],
      "contributingModules": [
        { "moduleId": "claims_rules_v1", "moduleType": "heuristic", "score": 0.71, "weight": 1.0 }
      ]
    }
  ],
  "recommendedAction": "blur",
  "explanation": "Promotional content contains high-risk reward scam language.",
  "confidence": "high",
  "targetProfile": "general",
  "stagesExecuted": ["rules", "text", "image"],
  "inferenceLatencyMs": 145,
  "privacyMode": { "localOnly": true, "containsRawContent": false }
}
```

### 8.2 Division of responsibility

| Concern | Owner |
|---------|-------|
| Per-category calibrated scores | **RiskScoringEngine** |
| Risk levels via profile thresholds | **RiskScoringEngine** (advisory) |
| Recommended action | **RiskScoringEngine** (advisory) |
| Allowlists / blocked categories | **PolicyEngine** |
| User "show once" overrides | **PolicyEngine** |
| Protection-level ceiling | **PolicyEngine** |
| Remote enterprise policy precedence | **PolicyEngine** |
| **Final binding action** | **PolicyEngine** |

Scoring can be retuned without changing enforcement, and enforcement changed without re-validating the scorer.

---

## 9. Worked Example

The same creative under two profiles, to isolate what the profile changes. A sponsored native card reading *"Earn 10,000 coins now, tap to claim your reward"*, with no fusion weights configured.

### 9.1 Under `child_safe`

| Step | Operation | Result |
|------|-----------|--------|
| 1 | Signal extraction | Text fields, `sponsored` label, one `ImageHandle`. No tensor materialized. |
| 2 | Profile gating | `child_safe` enables scam and gambling modules. `earlyExit` is forced off. |
| 3 | Stage 1: `scam_rules_v1` | `0.78`, confidence `medium`. Already above the `child_safe` critical band, but early exit is disabled, so the ladder continues. |
| 4 | Stage 2: `scam_text_onnx_v2` | `0.84`, confidence `high`. |
| 5 | Stage 3: image classifier | First tensor materialization. No additional category triggered. |
| 6 | FUSE (scam) | `(0.78 + 0.84) / 2 = 0.81`. No floor applies. |
| 7 | BAND (scam) | `child_safe` bands `{ 0.15, 0.25, 0.35, 0.55 }` → `critical`, threshold `0.55`. |
| 8 | Second category | `gambling_rules_v1` → `0.71` against bands `{ 0.10, 0.15, 0.20, 0.45 }` → `critical`, threshold `0.45`. |
| 9 | OVERALL | `0.7 · 0.81 + 0.3 · 0.76 = 0.795`. |
| 10 | Recommended action | Most severe category is `critical`; the manifest maps `critical` → `block`. |
| 11 | Policy | No override is permitted at `critical` under `child_safe` → binding action `block`. |

### 9.2 The same creative under `general`

Identical module scores. Only the bands differ.

| | `child_safe` | `general` |
|---|---|---|
| Early exit | forced off, full ladder runs | permitted |
| scam `0.81` bands to | `critical` (≥ `0.55`) | `high` (≥ `0.55`, below `0.85`) |
| gambling `0.71` bands to | `critical` (≥ `0.45`) | `medium` (≥ `0.50`) |
| Recommended action | `block` | `blur` |
| Show-once override | rejected | permitted |

Two profile behaviours do the work here. Forcing early exit off means a creative that already clears the critical band at stage 1 still runs the full ladder, so the assessment records every category rather than the first severe one. And the same fused score reaching `critical` rather than `high` is what moves the action from `blur` to `block`, without any change to detection.

> **Note.** `overallScore` is `0.795` under both profiles, which sits below `riskScoring.threshold.block` (`0.80`). The global ladder would recommend `blur` while the per-category mapping recommends `block`. The per-category path governs; see the global-ladder question in [§15](#15-open-design-questions).
---

## 10. Engine Procedure

```
SCORE(snapshot, profile) → RiskAssessment

  1. Derive SignalBundle from snapshot.
     Text, layout, context materialized eagerly; images as lazy handles (§3.1).

  2. Select modules enabled for profile.

  3. Run scheduler in cost order.
     Each module timeout-bounded.
     Module exceptions never reach the caller.

  4. Per category:  FUSE → BAND → assemble CategoryResult.

  5. OVERALL(categories) → overall level and score.

  6. Emit onScored; return assessment to the Policy Engine.

  Invariant: SCORE always resolves. Degradation shows up as reduced
  confidence or a missing category, never as a rejection.
```

---

## 11. Configuration

Plain object under the `riskScoring` namespace, alongside `detection` and `creativeExtraction`.

| Property | Type | Proposed | Description |
|----------|------|----------|-------------|
| `riskScoring.threshold.label` | `float` | `0.40` | Score ≥ this → recommend `label`. |
| `riskScoring.threshold.blur` | `float` | `0.60` | Score ≥ this → recommend `blur`. |
| `riskScoring.threshold.block` | `float` | `0.80` | Score ≥ this → recommend `block`. |
| `riskScoring.modules.enabled` | `string[]` | _all_ | Category modules to run. |
| `riskScoring.fusion.strategy` | `enum(weighted_late, max)` | `weighted_late` | Fusion strategy. |
| `riskScoring.fusion.weights` | `Record<string, number>` | `{}` | Per-module weights; unset defaults to `1.0`. |
| `riskScoring.progressiveInference.enabled` | `boolean` | `true` | Cost-ordered staging with gating. |
| `riskScoring.earlyExit.enabled` | `boolean` | `true` | Early exit on critical hit; forced off by `child_safe`. |
| `riskScoring.confidence.minForAutoAction` | `enum(low…high)` | `medium` | Below this, non-`allow` downgrades toward `escalate`. |

---

## 12. Metrics and Events

Scoring events are delivered through a `RiskEventListener` with an `onScored` callback, matching the extraction layer's listener model. No event-name strings are emitted.

```json
{
  "snapshotId": "snap_native_002",
  "riskScore": 0.795,
  "categories": ["scam", "deceptive_claim"],
  "confidence": "high",
  "source": "ai",
  "stagesExecuted": ["rules", "text", "image"],
  "contributions": [
    { "moduleId": "scam_rules_v1", "score": 0.78 },
    { "moduleId": "scam_text_onnx_v2", "score": 0.84 }
  ]
}
```

Counters: `module.degraded`, `module.quarantined`, plus per-stage latency. A rising `module.degraded` rate usually means budgets set too tight or a model failing on certain device tiers. `contributions` carries module IDs and scores, never raw creative content.

---

## 13. Privacy and Security

- **Local inference.** No raw creative, browsing history, or behavioral profile leaves the device for scoring. `privacyMode.containsRawContent` is `false` by default.
- **Signed, verified modules.** Signatures and per-artifact hashes are verified before execution; failures quarantine rather than run unverified code.
- **No network from modules.** `execute()` forbids network, DOM, and out-of-Worker shared state.
- **Opt-in diagnostics.** Per-session diagnostics stay local; aggregated telemetry requires explicit opt-in.

---

## 14. Failure Modes

| Failure | Required behavior |
|---------|-------------------|
| Module init fails / times out / throws | Mark `DEGRADED`; **continue** with remaining modules at reduced confidence. |
| Signature or hash mismatch | Quarantine; never execute; note in diagnostics. |
| Required capability absent | Use declared fallback or skip the module; log the decision. |
| Tensor materialization fails | Skip image modules, mark `DEGRADED`, continue on text signals. |
| Low-memory device | Disable image and OCR stages. |
| All modules fail | Assessment completes at reduced confidence; with no usable score the SDK applies the configured fallback action. |

**The invariant:** a module exception never reaches the caller. `SCORE` always resolves. Degradation shows up as reduced confidence or a missing category, never as a rejection.

Accuracy is a *module* concern; reliability, latency, and explainability are *engine* concerns. A module that is marginally more accurate but blows its latency budget will be timed out and degraded.

---

## 15. Open Gaps

**The latency budget doesn't close.** Stage ceilings in §5.2 sum to 315 ms before stage 6 runs at all, against a 300 ms end-to-end target. The ladder only fits if gating almost always terminates early, but the gating column is qualitative ("Stage 1 ambiguous") and no stage has a defined exit condition. Until gating is specified numerically, the budget is an aspiration and the worst case is unbounded.

**Fusion punishes coverage.** Adding a second, weaker module to a category lowers its fused score, because the mean pulls down a strong detection. So improving recall on new creative types degrades precision on types the first module already caught. The critical floor rescues only heuristics above 0.95. Multi-module categories are a stated goal and the fusion function works against them.

**Cross-module calibration is unenforced.** Averaging raw probabilities is meaningful only if every contributing module is calibrated to the same scale. Each module is required to hit ECE ≤ 0.05 individually, but nothing checks agreement between modules, and the engine cannot inspect a module to verify it. One miscalibrated module silently distorts every score in its category, and the assessment still reports high confidence.

**Memory is budgeted per module, spent per device.** Each module declares up to 80 MB and modules run concurrently in Workers. Registration checks a module against platform maximums individually, never the enabled set collectively. Three image modules on a tier-3 device is 240 MB, which the tier cannot supply.

**Early exit breaks snapshot caching.** An early-exit scan produces a different score and a shorter `stagesExecuted` than a full pass over the same creative. Assessments are cached by snapshot content hash, so a cache entry written under load is served later as though it were a complete evaluation. Either the cache key includes the stage set, or early-exit results aren't cacheable.

## 15. Open Gaps

Six problems the design does not yet solve.

| Gap | Problem |
|-----|---------|
| **Latency budget doesn't close** | As Example, Stage ceilings in §5.2 sum to 315 ms before stage 6 runs, against a 300 ms target. The ladder only fits if gating terminates early, and no stage has a defined exit condition. |
| **Fusion punishes coverage** | Adding a second, weaker module to a category lowers its fused score. Improving recall on new creative types degrades precision on types already caught. |
| **Cross-module calibration unenforced** | Averaging probabilities assumes a shared scale. Each module is checked individually; nothing checks agreement, and the engine cannot inspect a module to verify it. |
| **Memory budgeted per module, spent per device** | Registration checks one module at a time, never the enabled set. Three image modules at 80 MB exceeds what a tier-3 device can supply. |
| **Early exit breaks snapshot caching** | An early-exit scan yields a different score than a full pass, but both cache under the same content hash. |
| **Confidence aggregation undefined** | `CategoryResult.confidence` is "aggregated from contributors" with no rule, and it drives the escalation gate. |

---

## See Also
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction): produces the `CreativeSnapshot` this engine consumes
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works): the full pipeline
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine): band tables and binding-action logic
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration): `riskScoring.*` reference
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring): `onScored` events and module health
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
