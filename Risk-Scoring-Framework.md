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

```mermaid
flowchart TD
    SNAP["CreativeSnapshot (from CreativeExtractor)"] --> IA["Input Adapter validate / normalize"]
    IA --> SE["Signal Extraction Layer → SignalBundle"]
    SE --> SCHED["Progressive Inference Scheduler"]
    SCHED --> H["Heuristic Rule Engine"]
    SCHED --> M["ML Inference Adapter"]
    SCHED --> X["Hybrid Module N"]
    H --> FU["Multimodal Fusion Layer"]
    M --> FU
    X --> FU
    FU --> TH["Context-Aware Thresholding"]
    TH --> EB["Explanation Builder"]
    EB --> RA["RiskAssessment"]
    RA --> PE["▶ Policy Engine"]
    REG["Module Registry + Integrity Manager"] -. governs .-> SCHED
    DIAG["Diagnostics + Local Telemetry (opt-in)"] -. observes .-> RA
```

| Component | Responsibility |
|-----------|----------------|
| **Input Adapter** | Validates and normalizes the incoming `CreativeSnapshot`; rejects malformed input. |
| **Signal Extraction Layer** | Derives a typed `SignalBundle` (text fields, OCR gate, lazy image handles, layout, behavioral, context). |
| **Module Registry** | Catalog of registered modules with manifests, versions, integrity hashes. |
| **Module Runtime Manager** | Loads, initializes, executes, unloads modules within declared budgets. |
| **Heuristic Rule Engine** | Executes JSON rule sets for `heuristic` modules. |
| **ML Inference Adapter** | Abstracts inference runtimes behind one `InferenceSession` interface. |
| **Progressive Inference Scheduler** | Runs stages in cost order; applies early exit; materializes tensors on demand. |
| **Multimodal Fusion Layer** | Merges `ModuleResult`s into per-category scores. |
| **Context-Aware Thresholding** | Maps fused scores to risk levels via profile band tables. |
| **Explanation Builder** | Composes rationale from triggered signals and evidence. |
| **Model Integrity & Version Manager** | Verifies signatures and hashes; manages pinning and rollback. |
| **Diagnostics & Local Telemetry** | Local per-session data; aggregated telemetry opt-in. |

**Module opacity.** The engine doesn't inspect module internals. It knows the manifest, the returned `ModuleResult`, and whether the module finished within budget. Nothing else. That's what lets a model be swapped without re-validating the pipeline.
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
  ocrText?: { lines: string[]; confidence: number };   // only when the OCR gate fires
  images: ImageHandle[];
  layout: { widthPx: number; heightPx: number; hasOverlay: boolean; zIndex: number };
  behavioral: { redirectChain?: string[]; unusualMutations?: boolean };
  context: { targetProfile: TargetProfile; jurisdiction: string; deviceTier: 1 | 2 | 3 };
}

interface ImageHandle {
  region: "primary" | "thumbnail" | "background";
  naturalWidth: number;
  naturalHeight: number;
  tensor(shape: [1, 3, number, number]): Promise<Float32Array>;   // lazy
}
```

Text, layout, and context are materialized eagerly because they're cheap. **Image tensors are lazy, and this is load-bearing:** a `[1,3,224,224]` tensor is 150k floats, and the ladder in §5.2 is built so image stages often never run. Tensors resolve inside the scheduler's Worker right before an image stage needs them, never during signal extraction and never on the main thread.

Modules don't resize or normalize. They request a shape and get it prepared.

### 3.2 `ModuleManifest`

```ts
interface ModuleManifest {
  moduleId: string;                       // globally unique
  category: HarmCategory;
  version: string;                        // semver
  moduleType: "ml" | "heuristic" | "hybrid";
  supportedModalities: Modality[];        // "text" | "image" | "ocr" | "layout"
  modelRefs?: ModelRef[];                 // URLs + integrity hashes (ML)
  ruleRefs?: RuleSetRef[];                // URLs + hashes (heuristic)
  inputRequirements: InputSpec;
  runtimeRequirements: RuntimeSpec;       // wasmRequired? webGpuPreferred?
  fusionWeights: FusionWeights;
  recommendedThresholds: Record<TargetProfile, number>;   // advisory only
  recommendedActions: Record<RiskLevel, EnforcementAction>;
  explanationTemplate: string;
  performanceBudget: { maxLatencyMs: number; maxMemoryMb: number };
  integrityHashes: { bundle: string };    // SHA-256
  lastUpdated: string;                    // ISO 8601
}
```

`recommendedThresholds` is a single advisory float per profile: the module author's opinion about where their score turns actionable. Banding uses a four-point ladder supplied per category and profile by configuration ([§6.2](#62-thresholding)). A module advises; it doesn't get to set its own bands.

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

Artifacts aren't loaded at registration. They're fetched on first use or prefetched at idle, and cached by URL + integrity hash. A hash mismatch invalidates the entry and forces a fresh download.

### 4.4 Profile gating

Each `TargetProfile` (`general`, `child_safe`, `student`, `enterprise`, `custom`) carries a module enable map. A disabled module is skipped entirely: not loaded, no Worker, nothing charged against the budget. Profile changes take effect on the next scan.

### 4.5 Signing and verification

Bundles are signed. Nothing executes before the signature checks out and every artifact matches its SHA-256 hash. A failure quarantines the module and the engine carries on with the rest. Unverified code never runs, under any configuration.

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

Canonical actions are the six on [Home](#): `allow`, `label`, `blur`, `block`, `escalate`, `report`. The registry rewrites legacy whitepaper terms on load: `mask → blur`, `warn → label`, `defer → escalate`, `alert → report`.

### 4.9 Lifecycle states

```mermaid
stateDiagram-v2
    [*] --> UNREGISTERED
    UNREGISTERED --> REGISTERED: manifest validated
    REGISTERED --> LOADING: first use / prefetch
    LOADING --> WARM: artifacts verified + warmed
    LOADING --> QUARANTINED: hash / signature fail
    WARM --> ACTIVE: scoring request
    ACTIVE --> WARM: result returned
    ACTIVE --> DEGRADED: timeout / non-fatal error
    DEGRADED --> WARM: retry next scan
    WARM --> DISABLED: profile disables module
    DISABLED --> WARM: profile re-enables
    WARM --> UNLOADED: unload / remove
    QUARANTINED --> [*]
    UNLOADED --> [*]
```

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

**The sandbox is a hard boundary.** A module never makes a network request, never touches the DOM, never mutates state outside its Worker, and never returns a score outside `[0,1]`. The privacy guarantee in §13 rests entirely on the first of those. A module that violates it is a security bug, not a misconfiguration.

The runtime manager bounds every call. On expiry it synthesizes a degraded result and moves the module to `DEGRADED`; the rejection never reaches the scheduler.

---

## 5. Runtime Execution Model

### 5.1 Worker isolation

Module inference runs in dedicated Workers, spawned at warm-up and kept alive across scans so no scan pays spawn cost. Transfer materialized tensors rather than cloning them. The main thread does two things per scan: submit the snapshot, receive the assessment.

### 5.2 Progressive inference ladder

Stages run in cost order; expensive stages are gated.

*Budgets are targets to tune against, not measurements. They need validation on representative hardware.*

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
FUSE(results, weights) → fused score

    mean  ← weighted mean of result.score over results,
            weight = weights[result.moduleId], default 1.0
    floor ← highest score among heuristic results exceeding
            CRITICAL_FLOOR (proposed: 0.95), else 0
    return  max(mean, floor)
```

The floor prevents a high-confidence heuristic hit from being diluted by a softer model. Default strategy is `weighted_late`; `max` is available via `riskScoring.fusion.strategy`.

### 6.2 Thresholding

Bands are per-category and per-profile, never global. A gambling score of `0.50` lands at `high` under `child_safe` and `medium` under `general`.

```
BAND(score, category, profile) → level, appliedThreshold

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

A sponsored native card reading *"Earn 10,000 coins now, tap to claim your reward"*, under `general`, with no fusion weights configured.

| Step | Operation | Result |
|------|-----------|--------|
| 1 | Signal extraction | Text fields, `sponsored` label, one `ImageHandle`. No tensor materialized. |
| 2 | Stage 1: `scam_rules_v1` | `0.78`, confidence `medium`. Ambiguous; continue. |
| 3 | Stage 2: `scam_text_onnx_v2` | `0.84`, confidence `high`. |
| 4 | FUSE (scam) | `(0.78 + 0.84) / 2 = 0.81`. No floor applies. |
| 5 | BAND (scam) | `general` bands `{ 0.30, 0.45, 0.55, 0.85 }` → `high`, threshold `0.55`. |
| 6 | Second category | `claims_rules_v1` → `0.71` → `medium`, threshold `0.45`. |
| 7 | OVERALL | `0.7 · 0.81 + 0.3 · 0.76 = 0.795` → `high`. |
| 8 | Recommended action | `blur`, above `threshold.blur` and below `threshold.block`. |
| 9 | Policy | No override applies; ceiling permits → binding action `blur`. |

---

## 10. Engine Procedure

```
SCORE(snapshot, profile) → RiskAssessment

  1. Derive SignalBundle from snapshot.
     Text, layout, context materialized eagerly; images as lazy handles (§3.1).

  2. Select modules enabled for profile.

  3. Run scheduler in cost order (§5.2).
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

Plain object under the `riskScoring` namespace, alongside `detection` and `creativeExtraction`. No `aegis.` prefix.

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

`threshold.*` produces the advisory `recommendedAction` only. Per-category, per-profile band tables drive `CategoryResult.level`. The binding action is always the Policy Engine's.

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

## 15. Open Design Questions

| Question | Context | Decision needed |
|----------|---------|-----------------|
| **Module thresholds: advise or own?** | A module could publish a single trigger point, or own its full band structure. | Currently specified as advisory, with bands config-owned. Confirm before the manifest schema is published. |
| **Should ML outrank heuristics by default?** | `FUSE` defaults unset weights to `1.0`, so a brittle rule set weighs the same as a calibrated model. | Either accept the plain mean as the default, or set a type-based default in the engine rather than in every integrator's config. |
| **Is a global threshold ladder coherent?** | `riskScoring.threshold.*` and per-category bands both map score to severity. | Keep the global ladder as advisory-only, or drop it and let profiles supply everything. |
| **Listener and namespace names** | The extraction layer uses `CreativeEventListener` with `onDetected` / `onExtracted`, and a root config of `{ detection, creativeExtraction }`. `RiskEventListener.onScored` and `riskScoring` follow that pattern by inference. | Fix the names once, across both pages. |
| **Canonical `HarmCategory` enum** | §3.2 uses `adult_content`; [Home](#) uses `adult`. `deceptive_claim` appears here but not in Home's roadmap. | Publish one enum; make Home, this page, and the registry agree. |
| **Latency budgets** | P90 < 300 ms, the ~5 ms main-thread budget, and every §5.2 figure are proposals. | Benchmark on tier-1/2/3 hardware, then replace proposals with measurements. |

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
