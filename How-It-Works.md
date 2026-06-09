# How It Works

This page describes the AEGIS CORE runtime: how a piece of advertising content travels from the moment it appears on screen to a final enforcement decision, and which components are responsible for each step.

AEGIS CORE is organized as a **three-layer pipeline** with a deliberate separation of concerns:

1. **Detection & Extraction** — find likely ad surfaces and normalize them into a stable artifact.
2. **Risk Scoring** — run category modules over that artifact and fuse their outputs into a calibrated risk score.
3. **Policy & Enforcement** — map the score to an action under the active profile, then apply it.

Scoring never enforces, and enforcement never scores. This boundary makes each layer independently testable and lets you swap detection models or tighten policy without touching the rest of the system.

---

## Table of Contents

1. [Flow Diagram](#1-flow-diagram)
2. [Sequence Diagram](#2-sequence-diagram)
3. [Core Components](#3-core-components)
4. [Ad Creative Extraction](#4-ad-creative-extraction)
5. [Risk Scoring Framework](#5-risk-scoring-framework)
6. [Policy-Aware Engine](#6-policy-aware-engine)
7. [Enforcement Actions](#7-enforcement-actions)
8. [Fallback Behavior](#8-fallback-behavior)
9. [Metrics and Event Emission](#9-metrics-and-event-emission)

---

## 1. Flow Diagram

The end-to-end lifecycle of a single evaluation:

```mermaid
flowchart TD
    S1["1 · App renders content"] --> S2["2 · AEGIS SDK detects candidate ad / sponsored content"]
    S2 --> S3["3 · Creative Extractor collects text, image, link, metadata, placement signals"]
    S3 --> S4["4 · Local rules + AI models evaluate content"]
    S4 --> S5{"5 · Remote check enabled?"}
    S5 -- "No (local-only)" --> S6["6 · Risk score is computed"]
    S5 -- "Yes (opt-in)" --> S5a["Optional remote reputation / enterprise policy check"]
    S5a --> S6
    S6 --> S7["7 · Policy Engine maps risk to action"]
    S7 --> S8["8 · allow · label · blur · block · escalate · report"]
    S8 --> S9["9 · Metrics + audit events are emitted"]
```

**Step-by-step**

1. **App renders content.** Your application begins to render a page or screen that contains advertising or promotional surfaces.
2. **Candidate detection.** The SDK identifies likely ad or sponsored surfaces. On the web this uses live DOM/visibility observers (see §4); on mobile, host hooks pass candidate creatives directly.
3. **Creative extraction.** The Creative Extractor normalizes each candidate into a structured snapshot — text, image references, link/landing URLs, selected metadata, placement geometry — honoring browser access boundaries.
4. **Local evaluation.** Rule-based checks and on-device AI models score the snapshot per harm category. All inference is local by default.
5. **Optional remote check.** If (and only if) the integrator opts in, AEGIS may consult a remote domain-reputation or enterprise-policy service. In `localOnly` mode this step is skipped entirely.
6. **Risk score computed.** Module results are fused into per-category scores and a single normalized `riskScore` (`0.0`–`1.0`).
7. **Policy mapping.** The Policy Engine maps score + categories to an action under the active `TargetProfile` and protection level.
8. **Enforcement.** The SDK returns one of `allow`, `label`, `blur`, `block`, `escalate`, or `report`, which the host applies.
9. **Metrics & audit.** A structured audit event is emitted to local diagnostics and any configured sink.

---

## 2. Sequence Diagram

The same lifecycle as a participant interaction, showing where each component is invoked:

```mermaid
sequenceDiagram
    actor User
    participant App as Application
    participant SDK as AEGIS SDK (AegisClient)
    participant EX as Creative Extractor
    participant RSE as Risk Scoring Engine
    participant PE as Policy Engine
    participant MS as Metrics Sink

    User->>App: Opens page / screen with ad slot
    App->>SDK: evaluate(content | candidate)
    SDK->>EX: extract(candidate)
    EX-->>SDK: CreativeSnapshot (text, image, links, metadata, bounds, accessMode)
    SDK->>RSE: score(snapshot, targetProfile)
    Note over RSE: rules + AI modules run in cost order;<br/>weighted fusion; optional remote reputation
    RSE-->>SDK: riskScore + categories + confidence
    SDK->>PE: evaluate(riskScore, categories, targetProfile)
    PE-->>SDK: decision (action + explanation)
    SDK->>MS: emit(auditEvent)
    SDK-->>App: decision
    App->>User: Render per action (allow / label / blur / block / …)
```

The `AegisClient` is the only object the host application talks to. Everything downstream of `evaluate()` — extraction, scoring, fusion, thresholding, policy mapping, and metric emission — is orchestrated internally and runs off the main thread where the platform allows it.

---

## 3. Core Components

AEGIS CORE is composed of eight cooperating components. Each has a single responsibility and communicates through typed contracts.

| Component | Responsibility |
|-----------|----------------|
| **AegisClient** | Public façade and orchestrator. The host constructs it once (`new Aegis({...})` returns an `AegisClient`) and calls `evaluate()`. It coordinates the pipeline and returns the decision. |
| **CreativeExtractor** | Turns a detected candidate into a normalized `CreativeSnapshot`. Resolves browser access mode, captures the best available representation, and is explicit about partial extraction. |
| **RiskScoringEngine** | Runs the enabled category modules (rule-based and AI) over the snapshot, fuses their results, and produces a `riskScore`, `categories`, and a confidence level. It scores; it does not enforce. |
| **PolicyEngine** | Maps a score + categories to an action using profile- and category-specific thresholds. Owns allowlists, overrides, and protection-level semantics. |
| **EnforcementAdapter** | Platform-specific layer that applies the chosen action to the rendered surface (suppress, blur overlay, label badge, etc.). Web, Android, and iOS each provide an implementation. |
| **TargetProfile** | The active audience/safety configuration (`general`, `child_safe`, `student`, `enterprise`). Selects which modules run and which thresholds apply. |
| **MetricsReporter** | Emits a structured audit event per evaluation to local diagnostics and any configured sink. Opt-in for aggregated/remote telemetry. |
| **ConfigurationProvider** | Supplies validated configuration to every component: profiles, protection levels, policies, allowlists, module enable maps, timeouts, and fallback behavior. |

> **Naming note.** `AegisClient` is the class behind the `Aegis` entry point shown in [Getting Started](#); `RiskScoringEngine` corresponds to the CRSE (Client-Side Risk Scoring Engine) design. The canonical class names live in the [Configuration Reference](#). **TODO: finalize one set of public class names across the wiki.**

---

## 4. Ad Creative Extraction

Nothing downstream can reason about an ad until the creative has been isolated and captured cleanly. Extraction is the foundation, and its quality bounds everything after it: a missed surface can't be scored, an over-selected region adds noise, and an unstable capture breaks reproducibility.

### 4.1 Detection (web)

Modern pages don't present ads in one predictable shape — a creative may be a cross-origin iframe, a sponsored feed card, a native commerce module, a sticky overlay, a recommendation widget, a video unit, a canvas-rendered surface, or something behind Shadow DOM. There is rarely a single selector that says "this is the ad," so detection reasons from many weak signals.

AEGIS observes the live page using standard browser primitives:

- **MutationObserver** — new nodes and attribute changes (incremental discovery).
- **IntersectionObserver** — viewport visibility and proximity (prioritize what the user can see).
- **ResizeObserver** — layout and size changes (catch lazy-loaded placements).

Candidates are queued, batched, and scored rather than acted on one-by-one.

### 4.2 Ad-likelihood scoring

Each candidate gets a continuous **ad-likelihood** score in `[0, 1]` rather than a hard yes/no, so the extraction threshold can be tuned per use case. Positive signals raise it; page-structure signals lower it:

| Signal | Example | Strength |
|--------|---------|----------|
| Explicit disclosure label | "Sponsored", "Advertisement" | High |
| Accessibility label | `aria-label="Sponsored"` | High |
| Nearby disclosure | small "Ad" label beside a card | High |
| Ad-like DOM attributes | `class="ad-slot"`, `data-sponsored` | Medium |
| Cross-origin iframe | third-party frame | Medium |
| CTA density | "Buy now", "Install", "Shop" | Medium |
| Recommendation-widget language | "Recommended for you" grid | Medium |
| Sticky placement | fixed bottom banner | Medium |
| Standard ad dimensions | 300×250, 728×90, 970×250 | Low |
| Editorial / nav / header / footer | article body, menus | Negative |

The score is clamped to `[0, 1]`; near `0` means "probably not an ad," near `1` means "very likely a creative." Below the extraction threshold (default `< 0.40`), the candidate is skipped or retained only for debug metrics.

### 4.3 Grouping and deduplication

A single ad often spans an outer slot, an iframe, a container, an image, a CTA button, and a disclosure label. Emitting all of them separately makes extraction noisy and expensive, so AEGIS groups related nodes and deduplicates to one normalized candidate per creative.

### 4.4 Access-mode resolution

Detection and extraction must respect browser boundaries. Before capturing, AEGIS assigns an **access mode** to each candidate and extracts only what that mode permits:

| Access mode | Text | Links | Metadata | Visual crop | Best for |
|-------------|:----:|:-----:|:--------:|:-----------:|----------|
| `dom_subtree_accessible` | ✅ | ✅ | ✅ | ✅ | native cards, inline sponsored modules |
| `cross_origin_iframe_metadata_only` | ❌ | limited | ✅ | ✅ | third-party iframe ads |
| `shadow_host_only` | limited | limited | ✅ | ✅ | web components |
| `canvas_region_only` | ❌ | ❌ | limited | ✅ | canvas-rendered creatives |
| `video_container_only` | limited | limited | ✅ | optional | video placements |
| `metadata_and_bounds_only` | ❌ | limited | ✅ | ❌ | fallback cases |

Partial extraction is acceptable **when it is explicit**. A snapshot that records "cross-origin iframe, DOM inaccessible, visual crop captured" is far better than a silent failure or an overbroad full-page capture.

### 4.5 The CreativeSnapshot

Extraction emits a normalized, privacy-aware artifact. Example (cross-origin iframe ad):

```json
{
  "candidateId": "cand_sidebar_001",
  "snapshotId": "snap_sidebar_001",
  "snapshotType": "iframe_region",
  "captureEpochMs": 1763698800000,
  "bounds": { "x": 1030, "y": 220, "width": 300, "height": 250 },
  "visualCapture": { "localRef": "local://snapshots/snap_sidebar_001", "width": 300, "height": 250, "format": "webp" },
  "extractionNotes": ["cross_origin_iframe", "dom_not_accessible", "advertisement_label_detected", "visual_crop_captured"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": true, "ttlEpochMs": 1763702400000 }
}
```

### 4.6 Privacy and runtime discipline

Extraction runs inside the user's browsing experience, so it is built to be minimal and cheap:

- **Privacy by design** — capture candidate regions, not full pages; prefer selected text and metadata over raw HTML; use ephemeral IDs; short retention windows (TTL); screenshot/raw-DOM/upload disabled by default.
- **Runtime discipline** — cheap work first: batch mutations, prefilter, prioritize visible candidates, score before visual capture, debounce repeated captures, and apply backpressure under load.

> **Mobile note.** On Android and iOS there is no DOM. The host integration supplies candidate creatives (text, image crops, landing URL, layout metadata) directly to the `CreativeExtractor`, which produces the same `CreativeSnapshot` shape. **TODO: document the native candidate-handoff API.**

---

## 5. Risk Scoring Framework

The `RiskScoringEngine` is a **module host**, not a monolithic classifier. It accepts a snapshot, runs a configurable set of category-specific scoring modules, fuses their outputs, and emits a calibrated assessment. The engine is category-agnostic and model-agnostic: modules can be installed, versioned, enabled, disabled, swapped, or removed without changing the core pipeline.

### 5.1 Modules

A module targets one harm category (e.g. `scam`, `adult_content`, `gambling`, `phishing`, `counterfeit`, `deceptive_claim`) and declares itself in a manifest. Module types:

- **`heuristic`** — JSON-configured rule sets (term lists, pattern matches). Cheap, fast, brittle.
- **`ml`** — quantized on-device models (ONNX Runtime Web / TensorFlow.js / transformers.js for web; native runtimes on mobile).
- **`hybrid`** — a combination of both.

The engine interacts with every module through one contract — `execute(signals) → ModuleResult` — and never inspects its internals. This **module opacity** means improving a detection model never requires touching the scoring pipeline.

A `ModuleResult` carries a `score` in `[0.0, 1.0]`, a `confidence` level (`low` / `medium` / `medium_high` / `high`), triggered `signals`, optional `evidence` (matched terms, bounding boxes), and `latencyMs`.

### 5.2 Progressive inference ladder

To stay within latency and battery budgets, the scheduler runs stages in cost order and gates expensive ones. Cheap rules always run; image and OCR stages run only when justified.

> *Latency figures are design targets requiring validation on representative hardware — not guaranteed production values.*

| Stage | Operation | Target | Gating |
|-------|-----------|--------|--------|
| 1 | Heuristic rules + text pattern matching | 1–5 ms | Always |
| 2 | Text classifier on extracted text | 10–30 ms | If Stage 1 is ambiguous, or per profile |
| 3 | Image classifier on primary crop | 30–80 ms | If image present and budget allows |
| 4 | OCR + OCR-text classification | 50–150 ms | Image-dominant creative with no DOM text |
| 5 | Embedding similarity | 20–50 ms | Borderline / uncertain cases |
| 6 | Full multimodal fusion | full budget | Conflicting signals or score near threshold |

**Early exit:** if any module returns a critical-level score, the scheduler may fuse available results immediately and emit a result with a reduced `stagesExecuted` set — unless the active profile (e.g. `child_safe`) mandates full-pipeline execution.

### 5.3 Fusion

Multiple modules may target the same category; their results are combined with **weighted late fusion**, with a rule-based critical floor so a high-confidence heuristic hit can't be diluted by a softer model score.

```js
function fuse(moduleResults, categoryConfig) {
  let weightedSum = 0, totalWeight = 0;
  for (const r of moduleResults) {
    const w = categoryConfig.fusionWeights[r.moduleId] ?? 1.0;
    weightedSum += r.score * w;
    totalWeight += w;
  }
  const fused = totalWeight > 0 ? weightedSum / totalWeight : 0;

  // Critical floor: a very high-confidence heuristic sets a minimum.
  const floor = moduleResults
    .filter(r => r.moduleType === "heuristic" && r.score > 0.95)
    .reduce((max, r) => Math.max(max, r.score), 0);

  return Math.max(fused, floor);
}
```

The overall `riskScore` across triggered categories is **max-anchored** so a single severe category dominates: `overall = 0.7 * max(categoryScores) + 0.3 * mean(triggeredCategoryScores)`.

---

## 6. Policy-Aware Engine

The `RiskScoringEngine` produces calibrated risk; the `PolicyEngine` decides what to *do* about it. Keeping policy out of scoring is intentional — overrides, allowlists, appeals, and jurisdiction rules all live here, so policy can change without re-validating the scorer.

### 6.1 Context-aware thresholding

Thresholds are **per-category and per-profile**, not global. The same gambling score can be `high` under `child_safe` and `medium` under `general`.

```js
function applyThreshold(fusedScore, category, targetProfile) {
  const t = config.getThresholds(category, targetProfile); // { low, medium, high, critical }
  let level = "none";
  if      (fusedScore >= t.critical) level = "critical";
  else if (fusedScore >= t.high)     level = "high";
  else if (fusedScore >= t.medium)   level = "medium";
  else if (fusedScore >= t.low)      level = "low";
  return { category, score: fusedScore, level, threshold: t[level], profile: targetProfile };
}
```

Example thresholds (lower = stricter) for an adult-content module:

| Profile | low | medium | high | critical |
|---------|----:|-------:|-----:|---------:|
| `child_safe` | 0.05 | 0.10 | 0.15 | 0.40 |
| `student` | 0.10 | 0.20 | 0.35 | 0.60 |
| `general` | 0.25 | 0.45 | 0.55 | 0.80 |

*Illustrative values — see the [Configuration Reference](#) for authoritative defaults.*

### 6.2 Risk level → action

The protection level and profile map each risk level to an enforcement action:

| Risk level | `standard` profile | `strict` profile |
|------------|--------------------|------------------|
| `none` / `low` | `allow` | `allow` |
| `medium` | `label` | `blur` |
| `high` | `blur` | `block` |
| `critical` | `block` | `block` (+ `report`) |

Before any of this runs, the `PolicyEngine` checks the **allowlist**: a trusted domain/source bypasses classification and returns `allow` immediately. User-level **overrides** (e.g. a "show once" choice) are also resolved here.

---

## 7. Enforcement Actions

The `EnforcementAdapter` applies the `PolicyEngine`'s decision to the rendered surface. AEGIS defines six actions:

| Action | Effect | Typical trigger |
|--------|--------|-----------------|
| `allow` | Render normally. | Safe content, or allowlisted source. |
| `label` | Render with a visible safety notice/explanation. | Borderline or low-risk deceptive content. |
| `blur` | Obscure behind an interstitial until the user opts in. | Medium/high risk; user may still proceed. |
| `block` | Prevent the creative from rendering. | High/critical risk. |
| `escalate` | Route to a secondary reviewer, stricter pass, or human queue. | Uncertain result; low confidence near a threshold. |
| `report` | Forward the assessment to a reporting/threat-intel sink. | Audit, parental alert, or enterprise monitoring. |

Actions are not mutually exclusive in effect — `block` is commonly paired with `report` at `critical`. The host wires each action into its render path:

```js
switch (result.action) {
  case "allow":    render(ad); break;
  case "label":    renderWithNotice(ad, result.explanation); break;
  case "blur":     renderBlurred(ad, result.explanation); break;
  case "block":    suppress(ad); break;
  case "escalate": queueForReview(ad, result); break;
  case "report":   reportSink.send(result); break;
}
```

> **Vocabulary mapping.** The scoring design refers to some actions as `mask` (→ `blur`), `warn` (→ `label`), `defer` (→ `escalate`), and `alert` (→ `report`). The six names above are AEGIS's canonical set. **TODO: confirm the canonical action names in Configuration.**

---

## 8. Fallback Behavior

AEGIS is built to degrade gracefully. A failed model, an unavailable runtime capability, a timeout, or an unparseable input must never crash the host or silently fail open.

### 8.1 The engine never throws to the caller

`evaluate()` always resolves with a decision. If a module fails, the engine logs it, marks the category at reduced confidence, and continues with the remaining modules. A module exception is contained, not propagated.

### 8.2 Module states

| State | Meaning |
|-------|---------|
| `WARM` | Loaded and ready. |
| `ACTIVE` | Currently executing. |
| `DEGRADED` | Non-fatal error or timeout; retried next event, contributes reduced confidence. |
| `DISABLED` | Not enabled for the active profile; never loaded. |
| `QUARANTINED` | Signature or integrity-hash verification failed; will not execute. |

Integrity matters: module bundles are signed and each artifact is verified against a SHA-256 hash. A mismatch quarantines the module, and the event is noted in the assessment diagnostics.

### 8.3 Configurable fallback action

When analysis can't complete in time (`timeoutMs` exceeded) or no module could contribute, AEGIS returns the integrator's configured `fallback` action and tags the result `source: "fallback"`:

| `fallback` | When to use |
|------------|-------------|
| `allow` | Maximize availability; lowest safety. |
| `label` | Balanced default. |
| `blur` | Safer; user can still opt in. |
| `block` | Strictest; appropriate for `child_safe`. |

A `source: "fallback"` on a result that should have been high-risk is the first thing to check when high-risk content slips through (see Getting Started → *Verify Protection Is Working*).

### 8.4 Capability degradation

If a preferred accelerator (e.g. WebGPU) is unavailable, modules fall back to a WASM path. On low-memory devices, the scheduler may disable image/OCR stages to stay within budget. Every capability check and fallback decision is recorded in diagnostics.

---

## 9. Metrics and Event Emission

The `MetricsReporter` emits one structured **audit event** per evaluation, giving operators visibility without compromising privacy.

### 9.1 Audit event shape

```json
{
  "eventId": "evt_01j3v9",
  "snapshotId": "snap_native_002",
  "timestampMs": 1763698800500,
  "riskScore": 0.82,
  "categories": ["scam", "deceptive_claim"],
  "action": "block",
  "confidence": "high",
  "source": "ai",
  "targetProfile": "general",
  "stagesExecuted": ["rules", "text", "image"],
  "latencyMs": 145,
  "privacy": { "localOnly": true, "containsRawContent": false }
}
```

### 9.2 What is and isn't emitted

- **Emitted:** decision, score, categories, confidence, which stages ran, latency, profile, and integrity/degradation flags.
- **Not emitted by default:** raw creative text, images, screenshots, or browsing history. Audit events carry references and metadata, not content.

### 9.3 Local-first, opt-in aggregation

By default, diagnostics stay on-device (counters and per-session performance/error data). Aggregated or remote telemetry — and the optional enterprise monitoring dashboard — are **opt-in** and gated behind the same `localOnly` / API-key configuration as the optional remote reputation check.

Useful counters to track in any integration: `candidate.emitted`, `candidate.below_threshold`, `snapshot.extraction_success`, `snapshot.extraction_failed`, `module.degraded`, `module.quarantined`, and the decision distribution (`action.allow`, `action.block`, …).

> **TODO:** Finalize the audit event schema, sink interface, and the metric key namespace in the [Observability](#) page.

---

## See Also

> Links are placeholders — update with real wiki URLs.

- **Getting Started** — install and run your first evaluation → `[[Getting-Started]]`
- **Configuration Reference** — profiles, protection levels, policies, module manifests, canonical schema → `[[Configuration]]`
- **Policy & Decisions** — score-to-action mapping in depth → `[[Policy-and-Decisions]]`
- **Observability** — audit event schema, sinks, dashboards → `[[Observability]]`
- **Privacy & Local-First Design** — what stays on device → `[[Privacy]]`
- **Home** — project overview → `[[Home]]`
