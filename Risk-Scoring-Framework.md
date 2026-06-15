# Risk Scoring Framework

> **Component deep-dive.** This page expands [How It Works → §5](#) into a full technical reference for the `RiskScoringEngine` — the middle layer of AEGIS CORE that consumes a [`CreativeSnapshot`](#) from the extractor, runs a configurable set of harm-category modules over it, fuses their outputs, and emits a calibrated **risk assessment** to the [Policy Engine](#).

The engine occupies the middle tier of a three-layer safety architecture:

```
Upstream  ── CreativeExtractor      → produces CreativeSnapshot (detection + extraction)
Middle    ── RiskScoringEngine      → produces RiskAssessment  (scoring, this page)
Downstream── PolicyEngine           → produces the binding Decision (enforcement, overrides)
```

The most important idea on this page: **the engine is a module host, not a classifier.** It does not contain detection logic. Every harm-category decision comes from a *module* that satisfies a fixed contract. The engine orchestrates, fuses, scores, and explains; the module detects. This is what lets you improve, swap, version, or remove a detection model without ever touching the scoring pipeline.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [Core Data Contracts](#3-core-data-contracts)
4. [The Module Framework](#4-the-module-framework)
5. [Module Lifecycle](#5-module-lifecycle)
6. [Runtime Execution Model](#6-runtime-execution-model)
7. [Signal Fusion](#7-signal-fusion)
8. [Risk Levels and Overall Score](#8-risk-levels-and-overall-score)
9. [Explanation and Confidence](#9-explanation-and-confidence)
10. [The RiskAssessment Output](#10-the-riskassessment-output)
11. [Boundary with the Policy Engine](#11-boundary-with-the-policy-engine)
12. [Worked Example](#12-worked-example)
13. [Reference Implementation Sketch](#13-reference-implementation-sketch)
14. [Configuration](#14-configuration)
15. [Metrics and Events](#15-metrics-and-events)
16. [Privacy and Security](#16-privacy-and-security)
17. [Failure Modes and Key Considerations](#17-failure-modes-and-key-considerations)

---

## 1. Design Goals

Four engineering motivations shape the engine:

- **Local-first privacy.** All inference runs on-device. No raw creative data, browsing history, or behavioral profile is transmitted to a remote server for scoring.
- **Model agnosticism.** A module may use a quantized ONNX network, a TensorFlow.js model, a transformers.js encoder, a pure rule engine, or any combination. The engine does not care which framework a module uses internally only that it satisfies the module contract.
- **Extensibility over harm categories.** New categories (scam, phishing, counterfeit, health misinformation, …) are added by registering a module, without changing the core pipeline.
- **Graceful degradation.** Browser memory limits, missing hardware acceleration, model load failures, and per-module timeouts must never crash the host. The assessment always completes, possibly at reduced confidence.

Two hard constraints follow from running in the user's browser: keep end-to-end latency low (design target P90 < 300 ms), and never block the main thread for more than ~5 ms per scan.

---

## 2. Architecture

The engine is a pipeline of loosely coupled components, each with a single responsibility, communicating only through typed contracts.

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
| **Signal Extraction Layer** | Turns the snapshot into a typed `SignalBundle` (field-keyed text, OCR gate, normalized image tensors, layout, behavioral, context). |
| **Module Registry** | Catalog of registered modules with manifests, versions, and integrity hashes. |
| **Module Runtime Manager** | Loads, initializes, executes, and unloads modules within their declared budgets. |
| **Heuristic Rule Engine** | Executes JSON-configured rule sets for `heuristic` modules. |
| **ML Inference Adapter** | Abstracts ONNX Runtime Web / TensorFlow.js / transformers.js behind one `InferenceSession` interface. |
| **Progressive Inference Scheduler** | Runs stages in cost order; applies early-exit; gates expensive stages. |
| **Multimodal Fusion Layer** | Merges `ModuleResult`s into per-category scores via configured fusion strategy. |
| **Context-Aware Thresholding** | Maps fused scores to risk levels using profile-specific per-category thresholds. |
| **Explanation Builder** | Constructs human-readable rationale from triggered signals and evidence. |
| **Model Integrity & Version Manager** | Verifies bundle signatures and artifact hashes; manages pinning and rollback. |
| **Diagnostics & Local Telemetry** | Collects per-session performance/error data locally; aggregated telemetry is opt-in. |

> **Input mapping.** The whitepaper term `AdCreative` corresponds to AEGIS's `CreativeSnapshot` (the extractor's output). On mobile, the host hands an `AdCreative` to the extractor, which produces the same snapshot shape consumed here.

### Core Principle: Module Opacity

The engine never inspects a module's internals. It does not know whether a module uses a neural network, a decision tree, or a string-distance heuristic. It knows only: the module's **manifest** (capabilities, budgets, required inputs), the **`ModuleResult`** it returns, and **whether it completed within budget**. This opacity is a feature it means a model can be improved or replaced without re-validating the pipeline, and the pipeline can be validated independently of any model.

---

## 3. Core Data Contracts

All inter-component communication is typed. Serialization (JSON, binary) is an implementation detail.

### 3.1 `SignalBundle`

What the engine derives from a `CreativeSnapshot` and passes to modules. Each module receives a view **pre-filtered to the modalities it declared**.

```ts
interface SignalBundle {
  text: {                       // field-keyed + concatenated
    headline?: string; bodyText?: string; ctaText?: string;
    disclaimer?: string; sponsorLabel?: string; all: string;
  };
  ocrText?: { lines: string[]; confidence: number };   // only when the OCR gate fires
  images: Array<{
    tensor: Float32Array;       // CHW, already resized + normalized by the engine
    shape: [1, 3, number, number];
    region: "primary" | "thumbnail" | "background";
  }>;
  layout: { widthPx: number; heightPx: number; hasOverlay: boolean; zIndex: number };
  behavioral: { redirectChain?: string[]; unusualMutations?: boolean };
  context: { targetProfile: TargetProfile; jurisdiction: string; deviceTier: 1 | 2 | 3 };
}
```

The engine normalizes images to each module's declared input shape **before** calling it a module consuming a `[1,3,224,224]` tensor receives a 150,528-element, ImageNet-normalized, channel-first `Float32Array`. Modules never resize or normalize internally.

### 3.2 `ModuleManifest`

The single source of truth the engine uses to register, load, capability-check, and execute a module.

```ts
interface ModuleManifest {
  moduleId: string;                       // globally unique, e.g. "scam_text_onnx_v2"
  category: HarmCategory;                 // "scam" | "phishing" | "adult_content" | ...
  version: string;                        // semver
  moduleType: "ml" | "heuristic" | "hybrid";
  supportedModalities: Modality[];        // "text" | "image" | "ocr" | "layout"
  modelRefs?: ModelRef[];                 // URLs + integrity hashes (ML)
  ruleRefs?: RuleSetRef[];                // URLs + hashes (heuristic)
  inputRequirements: InputSpec;           // min image size, required text fields
  runtimeRequirements: RuntimeSpec;       // wasmRequired? webGpuPreferred?
  fusionWeights: FusionWeights;           // per-modality weights for this module
  thresholds: Record<TargetProfile, number>;          // per-profile
  recommendedActions: Record<RiskLevel, EnforcementAction>;
  explanationTemplate: string;            // "{signals}" placeholder
  performanceBudget: { maxLatencyMs: number; maxMemoryMb: number };
  integrityHashes: { bundle: string };    // SHA-256
  lastUpdated: string;                    // ISO 8601
}
```

### 3.3 `ModuleResult`

What `execute()` returns. Every field is read by the engine.

```ts
interface ModuleResult {
  category: HarmCategory;       // must match the manifest exactly
  score: number;               // [0.0, 1.0] calibrated probability
  confidence: "low" | "medium" | "medium_high" | "high";
  signals: string[];           // triggered signal identifiers
  evidence?: ModuleEvidence;   // matched terms, bounding boxes for UI/audit
  latencyMs: number;           // measured wall time inside execute()
  moduleId: string;
  moduleType: "ml" | "heuristic" | "hybrid";
  uncertainty?: number;        // optional epistemic uncertainty [0,1]
  errors?: ModuleError[];      // non-fatal; engine logs and continues
}
```

### 3.4 `RiskAssessment`

The engine's output, consumed by the `PolicyEngine`. See [§10](#10-the-riskassessment-output) for a full instance.

```ts
interface RiskAssessment {
  overallRisk: "none" | "low" | "medium" | "high" | "critical";
  overallScore: number;                   // 0.0–1.0
  categories: CategoryResult[];           // per-category score, level, confidence, signals
  recommendedAction: EnforcementAction;   // advisory Policy Engine decides the binding action
  explanation: string;
  confidence: "low" | "medium" | "medium_high" | "high";
  targetProfile: TargetProfile;
  stagesExecuted: string[];               // ["rules","text","image",...]
  inferenceLatencyMs: number;
  privacyMode: { localOnly: boolean; containsRawContent: boolean };
}
```

---

## 4. The Module Framework

### 4.1 Module types

- **`heuristic`** — JSON rule sets (term lists, pattern matches, layout rules). Cheap, fast (1–5 ms), brittle, fully explainable.
- **`ml`** — quantized on-device models (ONNX / TF.js / transformers.js on web; native runtimes on mobile).
- **`hybrid`** — a combination.

Multiple modules may target the *same* category; their results are fused (see [§7](#7-signal-fusion)).

### 4.2 Registration and validation

A module is registered by supplying a `ModuleManifest`. The registry validates schema and types, checks the semver, requires at least one modality, verifies performance-budget fields are within platform maximums, confirms artifact URLs are well-formed (download is lazy), and requires integrity hashes for every artifact. It then assigns the module to its category slot.

### 4.3 Lazy loading and caching

Artifacts (ONNX files, rule-set JSON) are **not** loaded at registration. They are fetched on first use or prefetched during browser idle time via a Service Worker and cached in IndexedDB keyed by URL + integrity hash. A cache hit bypasses the network; a hash mismatch invalidates the entry and triggers a fresh download.

### 4.4 Enable/disable by profile

Each `TargetProfile` (`general`, `child_safe`, `student`, `enterprise`, `custom`) has a module enable map. A module disabled for the active profile is **skipped entirely** not loaded, no Worker spawned, not charged against the performance budget. Changing profile at runtime triggers an enable/disable cycle effective on the next scan.

### 4.5 Signing and hash verification

Module bundles are cryptographically signed. The runtime manager verifies the **bundle signature** against a locally stored / update-delivered public key before any module code executes, and verifies each artifact against its **SHA-256 hash** from the manifest. A failure sends the module to `QUARANTINED`; the engine proceeds with the remaining modules and notes the event in diagnostics.

### 4.6 Runtime capability checks

Before init, the manager checks the browser against the module's `runtimeRequirements`. A module requiring `SharedArrayBuffer` + COOP/COEP will not activate without those headers; a module that *prefers* WebGPU but doesn't require it initializes in WASM fallback. All checks and fallbacks are logged.

### 4.7 Hot-swapping versions

Between scans (never mid-inference) the engine can swap a module to a newer version: download new artifacts → verify hashes → initialize the new instance in parallel → drain the old instance → atomically swap the registry entry → unload the old one. Any failure rolls back to the pinned version.

### 4.8 Sample manifests

```json
{
  "moduleId": "scam_text_onnx_v2",
  "category": "scam",
  "version": "2.1.0",
  "moduleType": "ml",
  "supportedModalities": ["text", "image"],
  "runtimeRequirements": { "wasmRequired": true, "webGpuPreferred": true },
  "performanceBudget": { "maxLatencyMs": 120, "maxMemoryMb": 80 },
  "thresholds": { "child_safe": 0.15, "general": 0.55, "student": 0.10 },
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
  "thresholds": { "child_safe": 0.30, "general": 0.65, "student": 0.25 },
  "recommendedActions": { "medium": "label", "high": "blur", "critical": "block" },
  "integrityHashes": { "bundle": "sha256:..." }
}
```

> **Action mapping.** Manifests authored against the whitepaper may use `mask`/`warn`/`defer`/`alert`; AEGIS canonical actions are `blur`/`label`/`escalate`/`report`. The registry normalizes manifest actions to the canonical set on load. **TODO: confirm normalization table.**

---

## 5. Module Lifecycle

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
| `LOADING` | Artifacts being fetched + verified. |
| `WARM` | Loaded; session ready; warmed with a dummy input. |
| `ACTIVE` | Executing on the current request. |
| `DEGRADED` | Non-fatal error; retried next scan; contributes reduced confidence. |
| `DISABLED` | Disabled for the active profile; skipped without loading. |
| `QUARANTINED` | Signature/hash verification failed; will not execute. |
| `UNLOADED` | Artifacts released; removed from registry. |

### The `execute()` contract

`execute(signals)` is the **only** method the engine calls on a module. It receives a `SignalBundle` (pre-filtered to declared modalities) and must resolve a `ModuleResult` within `maxLatencyMs`. A module **must never**: make network requests, access the DOM, modify shared state outside its Worker, or return a score outside `[0.0, 1.0]`.

```ts
async function scoreWithModule(mod: ModuleHandle, signals: SignalBundle, timeoutMs: number): Promise<ModuleResult> {
  if (mod.state !== "WARM") await mod.warmUp();
  return Promise.race([
    mod.execute(signals),
    timeout(timeoutMs).then(() => makeTimeoutResult(mod)),   // → DEGRADED fallback result
  ]);
}
```

---

## 6. Runtime Execution Model

### 6.1 Web Worker architecture

All module inference runs in dedicated **Web Workers**, spawned at warm-up and kept alive across scans to avoid per-event spawn cost. Non-transferable data uses structured-clone messaging; image tensors use `Transferable` `ArrayBuffer`s to minimize copy cost. The main thread does only two things per scan submit the snapshot and receive the assessment and is blocked for no more than ~5 ms.

### 6.2 Progressive inference ladder

The scheduler runs stages in **cost order**, gating expensive stages so they execute only when earlier results are inconclusive or the profile mandates a full pass.

> *Latency figures are design targets requiring validation on representative hardware not guaranteed production values.*

| Stage | Operation | Target | Gating |
|-------|-----------|--------|--------|
| 1 | Heuristic rules + text pattern matching | 1–5 ms | Always runs. |
| 2 | Text classifier on extracted text | 10–30 ms | If Stage 1 is ambiguous, or per profile. |
| 3 | Image classifier on primary crop | 30–80 ms | If an image is present and budget allows. |
| 4 | OCR + OCR-text classification | 50–150 ms | Image-dominant creative with no DOM text. |
| 5 | Embedding similarity | 20–50 ms | Borderline / uncertain cases only. |
| 6 | Full multimodal fusion | full budget | Conflicting signals or score near threshold. |

### 6.3 Early exit, category gating, memory, caching

- **Early exit.** If any module returns a critical-level score, the scheduler may fuse available results and emit immediately with a reduced `stagesExecuted` set unless the profile (e.g. `child_safe`) mandates full-pipeline execution.
- **Category gating.** Only modules enabled for the active profile run; disabled categories cost nothing.
- **Memory management.** Each module declares `maxMemoryMb`. On low-memory devices (deviceTier 3 / < 2 GB RAM) the scheduler may disable image/OCR stages to stay within a conservative envelope; quantized (INT8) models keep footprint down.
- **Caching.** An LRU cache keyed by `CreativeSnapshot` content hash returns a cached assessment within a TTL window. Entries are invalidated when module versions or the profile change.

---

## 7. Signal Fusion

Multiple modules per category are combined with **weighted late fusion**, plus a rule-based **critical floor** so a high-confidence heuristic hit can't be diluted by a softer model.

```ts
function fuseCategory(results: ModuleResult[], cfg: CategoryFusionConfig): number {
  let weightedSum = 0, totalWeight = 0;
  for (const r of results) {
    const w = cfg.fusionWeights[r.moduleId] ?? 1.0;
    weightedSum += r.score * w;
    totalWeight += w;
  }
  const fused = totalWeight > 0 ? weightedSum / totalWeight : 0;

  // Any very high-confidence heuristic hit sets a floor.
  const floor = results
    .filter(r => r.moduleType === "heuristic" && r.score > 0.95)
    .reduce((max, r) => Math.max(max, r.score), 0);

  return Math.max(fused, floor);
}
```

The default strategy is `weighted_late`; `max` (take the strongest module) is available via `aegis.risk.fusion.strategy` for conservative deployments.

---

## 8. Risk Levels and Overall Score

### 8.1 Context-aware thresholding

Thresholds are **per-category and per-profile**, never global. A gambling score of `0.50` may be `high` under `child_safe` and `medium` under `general`.

```ts
function applyThreshold(fusedScore: number, category: HarmCategory, profile: TargetProfile): CategoryResult {
  const t = config.getThresholds(category, profile);   // { low, medium, high, critical }
  let level: RiskLevel = "none";
  if      (fusedScore >= t.critical) level = "critical";
  else if (fusedScore >= t.high)     level = "high";
  else if (fusedScore >= t.medium)   level = "medium";
  else if (fusedScore >= t.low)      level = "low";
  return { category, score: fusedScore, level, threshold: t[level] ?? 0, profile };
}
```

### 8.2 Overall score

Across triggered categories, the overall score is **max-anchored** so one severe category dominates rather than being averaged away:

```ts
function computeOverall(categories: CategoryResult[]): { level: RiskLevel; score: number } {
  const triggered = categories.filter(c => c.level !== "none");
  if (triggered.length === 0) return { level: "none", score: 0 };
  const max = Math.max(...triggered.map(c => c.score));
  const avg = triggered.reduce((s, c) => s + c.score, 0) / triggered.length;
  const score = 0.7 * max + 0.3 * avg;
  return { level: levelFor(score), score };
}
```

> **Where thresholding lives.** Per [How It Works](#), AEGIS keeps the *binding* score→action decision in the `PolicyEngine`. The engine computes per-category risk *levels* and a *recommended* action (advisory) using these profile thresholds; the `PolicyEngine` then applies overrides, allowlists, blocked-category rules, and the protection-level ceiling to produce the final action. The threshold tables themselves are documented on the [Policy & Decisions](#) page.

---

## 9. Explanation and Confidence

Every assessment is explainable. The **Explanation Builder** composes a human-readable rationale from each triggering module's `explanationTemplate` and `signals` e.g. *"Reward/gambling-style solicitation; betting terms and bonus-offer language detected."* This string is safe to surface to users (it's what a `label`/`blur` interstitial can show).

**Confidence** is reported separately from score. A high score with `low` confidence is treated differently from a high score with `high` confidence: under `aegis.risk.confidence.minForAutoAction`, low-confidence non-`allow` results are downgraded toward `escalate` rather than acted on automatically. Optional per-module `uncertainty` estimates feed an overall `uncertaintyLevel`.

---

## 10. The RiskAssessment Output

A representative instance for a scam native card:

```json
{
  "overallRisk": "high",
  "overallScore": 0.82,
  "categories": [
    {
      "name": "scam",
      "score": 0.84,
      "level": "high",
      "confidence": "high",
      "signals": ["reward_scam_language", "urgency_cue"],
      "moduleId": "scam_text_onnx_v2",
      "moduleType": "ml",
      "appliedThreshold": 0.55
    },
    {
      "name": "deceptive_claim",
      "score": 0.71,
      "level": "medium",
      "confidence": "medium_high",
      "signals": ["unverifiable_offer"],
      "moduleId": "claims_rules_v1",
      "moduleType": "heuristic",
      "appliedThreshold": 0.45
    }
  ],
  "recommendedAction": "block",
  "explanation": "Promotional content contains high-risk reward scam language.",
  "confidence": "high",
  "targetProfile": "general",
  "stagesExecuted": ["rules", "text", "image"],
  "inferenceLatencyMs": 145,
  "privacyMode": { "localOnly": true, "containsRawContent": false }
}
```

`recommendedAction` is **advisory**. The binding action returned to the host comes from the `PolicyEngine` (§11).

---

## 11. Boundary with the Policy Engine

The separation of scoring from policy is deliberate:

| Concern | Owner |
|---------|-------|
| Per-category calibrated scores | **RiskScoringEngine** |
| Risk levels via profile thresholds | **RiskScoringEngine** (advisory) |
| Recommended action | **RiskScoringEngine** (advisory) |
| Allowlists / blocked categories | **PolicyEngine** |
| User "show once" overrides | **PolicyEngine** |
| Protection-level ceiling (`monitor`/`label`/`blur`/…) | **PolicyEngine** |
| Remote enterprise policy precedence | **PolicyEngine** |
| **Final binding action** | **PolicyEngine** |

This means you can retune scoring without changing enforcement, and change enforcement (e.g. drop from `block` to `monitor` during a pilot) without re-validating the scorer.

---

## 12. Worked Example

A sponsored native card  *"Earn 10,000 coins now  tap to claim your reward"*  under the `general` profile:

1. **Signal extraction.** The snapshot yields headline + body text, a `sponsored` label, one image tensor, and `placement: feed`.
2. **Stage 1 (rules).** `scam_rules_v1` matches `reward_scam_language` + `urgency_cue` → score `0.78`, confidence `medium`. Ambiguous enough to continue.
3. **Stage 2 (text ML).** `scam_text_onnx_v2` → score `0.84`, confidence `high`.
4. **Fusion (scam).** Weighted late fusion of `0.78` and `0.84` → `0.82`.
5. **Thresholding.** `general` scam thresholds put `0.82` at `high` (≥ `0.55`).
6. **Overall.** With a secondary `deceptive_claim` at `0.71`, overall = `0.7·0.84 + 0.3·0.775 ≈ 0.82`, level `high`.
7. **Assessment.** `recommendedAction: block`, confidence `high`, `stagesExecuted: [rules, text, image]`.
8. **Policy.** The `PolicyEngine` confirms no allowlist/override applies, the `block` protection ceiling permits it → **binding action `block`**.

---

## 13. Reference Implementation Sketch

```ts
class RiskScoringEngine {
  constructor(
    private registry: ModuleRegistry,
    private scheduler: ProgressiveScheduler,
    private metrics: MetricsReporter,
  ) {}

  async score(snapshot: CreativeSnapshot, profile: TargetProfile): Promise<RiskAssessment> {
    const signals = this.signalExtraction.derive(snapshot, profile);
    const modules = this.registry.enabledFor(profile);

    // Run enabled modules in cost order; each is timeout-bounded and never throws to us.
    const results: ModuleResult[] = await this.scheduler.run(modules, signals);

    // Fuse per category, threshold per profile.
    const categories = groupByCategory(results).map(group => {
      const fused = fuseCategory(group, this.registry.fusionConfig(group[0].category));
      return applyThreshold(fused, group[0].category, profile);
    });

    const { level, score } = computeOverall(categories);
    const assessment = this.assemble(categories, level, score, profile, results);

    this.metrics.emit("aegis.risk.scored", assessmentSummary(assessment));
    return assessment;   // → PolicyEngine
  }
}
```

The scheduler contains the only place an exception could surface, and it converts module timeouts/errors into `DEGRADED` fallback results — so `score()` always resolves.

---

## 14. Configuration

Controlled by the `aegis.risk.*` namespace (full reference on [Configuration](#)):

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `aegis.risk.threshold.label` | `float` | `0.40` | Global score ≥ this → `label` (below → `allow`). |
| `aegis.risk.threshold.blur` | `float` | `0.60` | Global score ≥ this → `blur`. |
| `aegis.risk.threshold.block` | `float` | `0.80` | Global score ≥ this → `block`. |
| `aegis.risk.modules.enabled` | `string[]` | _all_ | Category modules to run for the profile. |
| `aegis.risk.fusion.strategy` | `enum(weighted_late, max)` | `weighted_late` | Per-category fusion strategy. |
| `aegis.risk.progressiveInference.enabled` | `boolean` | `true` | Run stages in cost order with gating. |
| `aegis.risk.earlyExit.enabled` | `boolean` | `true` | Allow early exit on a critical hit (forced off by `child_safe`). |
| `aegis.risk.confidence.minForAutoAction` | `enum(low…high)` | `medium` | Below this confidence, non-`allow` results downgrade toward `escalate`. |

The global `threshold.*` values give a simple score→action mapping; per-category, per-profile thresholds (set by the profile or remote policy) override them and are documented on [Policy & Decisions](#).

---

## 15. Metrics and Events

The engine emits one `aegis.risk.scored` event per scan, plus error and latency events (see [Metrics and Monitoring](#)):

```json
{
  "type": "aegis.risk.scored",
  "snapshotId": "snap_native_002",
  "riskScore": 0.82,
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

Counters worth tracking: `module.degraded`, `module.quarantined`, and the per-stage breakdown on `aegis.performance.latency` (`text`, `image`, `policy`). A rising `module.degraded` rate points to budgets set too tight or a model failing on certain device tiers; a `module.quarantined` spike may indicate a bad update or tampering. Per privacy rules, `contributions` carry module IDs and scores never raw creative content.

---

## 16. Privacy and Security

- **Local inference.** No raw creative, browsing history, or behavioral profile leaves the device for scoring. `privacyMode.containsRawContent` is `false` on every assessment by default.
- **Signed, verified modules.** Bundle signatures and per-artifact SHA-256 hashes are verified before execution; failures `QUARANTINE` the module rather than running unverified code.
- **No network from modules.** The `execute()` contract forbids network access, DOM access, and out-of-Worker shared state modules are sandboxed compute.
- **Opt-in diagnostics.** Per-session diagnostics stay local; aggregated telemetry requires explicit opt-in (see [Metrics and Monitoring → Privacy](#)).

---

## 17. Failure Modes and Key Considerations

| Failure | Engine behavior |
|---------|-----------------|
| Module init fails / times out / throws | Log it, mark `DEGRADED`, **continue** with remaining modules at reduced confidence for that category. |
| Bundle signature or hash mismatch | `QUARANTINE` the module; never execute it; note in diagnostics. |
| Required runtime capability absent | Use the module's declared fallback (e.g. WASM) or skip the module; log the decision. |
| Low-memory device | Disable image/OCR stages to stay within the memory envelope. |
| **All** modules fail / no contribution | Assessment completes with reduced confidence; if no usable score, the SDK applies the configured **fallback action** (see [How It Works → Fallback](#)). |

**The invariant:** the engine **never propagates a module exception to the caller**. A `RiskAssessment` always completes it may carry reduced confidence or a missing category, but the host always gets a well-formed result.

The corollary for tuning: improving accuracy is a *module* concern, while reliability, latency, and explainability are *engine* concerns. Keep them separate — a module that is marginally more accurate but blows its latency budget will be timed out and degraded, helping no one.

---

## See Also
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction) — produces the `CreativeSnapshot` this engine consumes
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — the full pipeline
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine) — threshold tables and binding-action logic
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — `aegis.risk.*` reference
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring) — `risk.scored` events and module health
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/<aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
