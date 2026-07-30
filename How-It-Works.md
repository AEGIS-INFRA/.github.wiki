This page describes the AEGIS CORE runtime: how a piece of advertising content travels from the moment it appears on screen to a final enforcement decision, and which components are responsible for each step.

AEGIS CORE is organized as a **three-layer pipeline** with a deliberate separation of concerns:

1. **Detection & Extraction.** Find likely ad surfaces and normalize them into a stable artifact.
2. **Risk Scoring.** Run category modules over that artifact and fuse their outputs into a calibrated risk score.
3. **Policy & Enforcement.** Map the score to an action under the active profile, then apply it.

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
10. [Evaluation Goals](#10-evaluation-goals)

---

## 1. Flow Diagram

<img height="800" alt="image" src="https://github.com/user-attachments/assets/6688ec17-e6b0-44a6-993c-ec605b901edb" />

**Step by step**

1. **App renders content.** Your application begins to render a page or screen that contains advertising or promotional surfaces.
2. **Candidate detection.** The SDK identifies likely ad or sponsored surfaces. On the web this uses a live DOM observer (see §4); on mobile, host hooks pass candidate creatives directly.
3. **Creative extraction.** The Creative Extractor normalizes each candidate into a structured snapshot: text, image references, link and landing URLs, selected metadata, and placement geometry, honouring browser access boundaries.
4. **Local evaluation.** Rule-based checks and on-device AI models score the snapshot per harm category. All inference is local by default.
5. **Optional remote check.** If, and only if, the integrator opts in, AEGIS may consult a remote domain-reputation or enterprise-policy service. In `localOnly` mode this step is skipped entirely.
6. **Risk score computed.** Module results are fused into per-category scores and a single normalized `riskScore` in `[0.0, 1.0]`.
7. **Policy mapping.** The Policy Engine maps score and categories to an action under the active `TargetProfile` and protection level.
8. **Enforcement.** The SDK produces one of `allow`, `label`, `blur`, `block`, `escalate`, or `report`, which the host applies.
9. **Metrics and audit.** A structured audit event is emitted to local diagnostics and any configured sink.

---

## 2. Sequence Diagram

The same lifecycle as a participant interaction, showing where each component is invoked:

<img width="1300" alt="image" src="https://github.com/user-attachments/assets/ba967387-ae9d-4335-9402-e72035f0f41a" />

The `Aegis Cleint` is the only object the host application talks to. Everything downstream of it (extraction, scoring, fusion, thresholding, policy mapping, and metric emission) is orchestrated internally and runs off the main thread where the platform allows it.

---

## 3. Core Components

AEGIS CORE is composed of eight cooperating components. Each has a single responsibility and communicates through typed contracts.

| Component | Responsibility |
|-----------|----------------|
| **AegisClient** | Public façade and orchestrator. The host constructs it once (`new Aegis({...})`) and starts it. It coordinates the pipeline and surfaces decisions. |
| **CreativeExtractor** | Turns a detected candidate into a normalized `CreativeSnapshot`. Resolves the access mode, captures the best available representation, and is explicit about partial extraction. |
| **RiskScoringEngine** | Runs the enabled category modules over the snapshot, fuses their results, and produces per-category scores, an overall `riskScore`, and a confidence level. It scores; it does not enforce. |
| **PolicyEngine** | Maps score and categories to a binding action using profile- and category-specific thresholds. Owns allowlists, blocked categories, overrides, and protection-level semantics. |
| **EnforcementAdapter** | Platform-specific layer that applies the chosen action to the rendered surface (suppress, blur overlay, label badge). Web, Android, and iOS each provide an implementation. |
| **TargetProfile** | The active audience and safety configuration ( `child_safe`, `student`, `enterprise`, `general`, `custom`). Selects which modules run and which thresholds apply. |
| **MetricsReporter** | Emits a structured audit event per evaluation to local diagnostics and any configured sink. Aggregated and remote telemetry are opt-in. |
| **ConfigurationProvider** | Supplies validated configuration to every component: profiles, protection levels, policies, allowlists, module enable maps, timeouts, and fallback behavior. |

---

## 4. Ad Creative Extraction

Nothing downstream can reason about an ad until the creative has been isolated and captured cleanly. Extraction is the foundation, and its quality bounds everything after it: a missed surface cannot be scored, an over-selected region adds noise, and an unstable capture breaks reproducibility.

**Curent Status** Measured on the current evaluation corpus: **93.96% recall and 92.71% precision across 300 pages**, with zero false positives on declared distractor surfaces.

### 4.1 Detection (web)

Modern pages do not present ads in one predictable shape. A creative may be a cross-origin iframe, a sponsored feed card, a native commerce module, a sticky overlay, a recommendation widget, a video unit, a canvas-rendered surface, or something behind Shadow DOM. There is rarely a single selector that says "this is the ad," so detection reasons from many weak signals.

Detection currently observes the page through a single browser primitive:

| Observer | Watches | Status |
|---|---|---|
| `MutationObserver` | DOM tree and attribute changes | **Implemented** |
| `IntersectionObserver` | viewport visibility and proximity | Not implemented |
| `ResizeObserver` | element size changes | Not implemented |

Candidates are queued, batched, and scored rather than acted on one by one. Because only mutation is observed, load shedding is score-based rather than visibility-based, and a placement that appears purely through resize or scroll without a DOM mutation is not re-evaluated.

### 4.2 Ad-likelihood scoring

Each candidate gets a continuous **ad-likelihood** score in `[0, 1]` rather than a hard yes or no, so the extraction threshold can be tuned per use case. Positive signals raise it; page-structure signals lower it.

| Signal | Example | Strength |
|--------|---------|----------|
| Legal-grade disclosure | "Paid partnership", "Presented by", FTC affiliate wording | High |
| Weak disclosure label | "Sponsored", "Promoted", "Advertisement" | Medium-high |
| Accessibility label | `aria-label="Sponsored"` | High |
| Nearby disclosure | small "Ad" label beside a card | High |
| Promotional language | offer, urgency, and benefit copy | Medium-high |
| Ad-like DOM attributes | `class="ad-slot"`, `data-sponsored` | Medium |
| Cross-origin iframe | third-party frame | Medium |
| CTA density | "Buy now", "Install", "Shop" | Medium |
| Recommendation-widget language | "Recommended for you" grid | Medium |
| Sticky placement | fixed bottom banner | Medium |
| Standard ad dimensions | 300×250, 728×90, 970×250 | Low |
| Editorial, nav, header, footer | article body, menus | Negative |

### 4.3 Grouping and deduplication

A single ad often spans an outer slot, an iframe, a container, an image, a CTA button, and a disclosure label. Emitting all of them separately makes extraction noisy and expensive, so AEGIS groups related nodes that cleared the threshold and deduplicates to one normalized candidate per creative.

### 4.4 Access-mode resolution

Detection and extraction must respect browser boundaries. Before capturing, AEGIS assigns an **access mode** to each candidate and extracts only what that mode permits.

| Access mode | Text | Links | Metadata | Visual crop | Best for |
|-------------|:----:|:-----:|:--------:|:-----------:|----------|
| `dom_subtree_accessible` | ✅ | ✅ | ✅ | when enabled | native cards, inline sponsored modules |
| `cross_origin_iframe_metadata_only` | ❌ | limited | ✅ | ❌ | third-party iframe ads |
| `shadow_host_only` | limited | limited | ✅ | when enabled | web components |
| `canvas_region_only` | ❌ | ❌ | limited | when enabled | canvas-rendered creatives |
| `video_container_only` | limited | limited | ✅ | when enabled | video placements |
| `metadata_and_bounds_only` | ❌ | limited | ✅ | ❌ | fallback cases |

### 4.5 The CreativeSnapshot

Extraction emits a normalized, privacy-aware artifact. Example under default configuration (cross-origin iframe ad, DOM inaccessible, no capture library):

```json
{
  "candidateId": "cand_sidebar_001",
  "snapshotId": "snap_sidebar_001",
  "snapshotType": "iframe_region",
  "captureEpochMs": 1763698800000,
  "bounds": { "x": 1030, "y": 220, "width": 300, "height": 250 },
  "extractionNotes": ["<cross-origin limitation note>", "<dom-inaccessible note>"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": false }
}
```

### 4.6 Privacy and runtime discipline

Extraction runs inside the user's browsing experience, so it is built to be minimal and cheap.

- **Privacy by design.** Capture candidate regions, not full pages; prefer selected text and metadata over raw HTML; use ephemeral IDs; keep screenshot, raw-DOM, and upload disabled by default.
- **Runtime discipline.** Cheap work first: batch mutations, prefilter, score before any visual capture, debounce repeated captures, and apply backpressure under load.

Retention is designed but not yet active: the snapshot TTL field is part of the contract and read by the store, but no extractor writes it, so eviction is currently externally managed.

**Read more:** [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction) covers the signal registry and weights, the full access-mode matrix, the `CreativeSnapshot` schema, and worked examples.

---

## 5. Risk Scoring Framework

The `RiskScoringEngine` is a **module host**, not a monolithic classifier. It accepts a snapshot, runs a configurable set of category-specific scoring modules, fuses their outputs, and emits a calibrated assessment. The engine is category-agnostic and model-agnostic: modules can be installed, versioned, enabled, disabled, swapped, or removed without changing the core pipeline.

### 5.1 Modules

A module targets one harm category (`scam`, `phishing`, `adult_content`, `gambling`, `counterfeit`) and declares itself in a manifest. Module types:

- **`heuristic`.** JSON-configured rule sets: term lists, pattern matches. Cheap, fast, brittle.
- **`ml`.** Quantized on-device models. ONNX Runtime Web is the documented path; TensorFlow.js and transformers.js are supported by the inference adapter. Mobile uses native runtimes.
- **`hybrid`.** A combination of both.

The engine interacts with every module through one contract, `execute(signals) → ModuleResult`, and never inspects its internals. This **module opacity** means improving a detection model never requires touching the scoring pipeline.

A `ModuleResult` carries a `score` in `[0.0, 1.0]`, a `confidence` level (`low`, `medium`, `medium_high`, `high`), triggered `signals`, optional `evidence`, and `latencyMs`.

### 5.2 Progressive inference ladder

To stay within latency and battery budgets, the scheduler runs stages in cost order and gates expensive ones. Cheap rules always run; image and OCR stages run only when justified.

> *Latency figures are design targets requiring validation on representative hardware, not guaranteed production values.*

| Stage | Operation | Target | Gating |
|-------|-----------|--------|--------|
| 1 | Heuristic rules and text pattern matching | 1–5 ms | Always |
| 2 | Text classifier on extracted text | 10–30 ms | If Stage 1 is ambiguous, or per profile |
| 3 | Image classifier on primary crop | 30–80 ms | If image present and budget allows |
| 4 | OCR and OCR-text classification | 50–150 ms | Image-dominant creative with no DOM text |
| 5 | Embedding similarity | 20–50 ms | Borderline or uncertain cases |
| 6 | Full multimodal fusion | full budget | Conflicting signals or score near threshold |

**Early exit.** If any module returns a critical-level score, the scheduler may fuse available results immediately and emit a result with a reduced `stagesExecuted` set, unless the active profile such as `child_safe` mandates full-pipeline execution.

### 5.3 Fusion

Multiple modules may target the same category. Their results are combined with **weighted late fusion**, plus a rule-based critical floor so a high-confidence heuristic hit cannot be diluted by a softer model score.

```
FUSE(results, weights) → fused score

    mean  ← weighted mean of result.score over results,
            weight defaults to 1.0 when unset
    floor ← highest score among heuristic results above 0.95, else 0
    return  max(mean, floor)
```

Because unset weights default to `1.0`, an unconfigured deployment weights a rule set and a calibrated model equally.

The overall `riskScore` across triggered categories is **max-anchored** so a single severe category dominates.

**Read more:** [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework) covers the module manifest, lifecycle states, integrity verification, stage budgets, and worked examples. To build a module against it, see [**Preparing and Registering a Module**](https://github.com/AEGIS-INFRA/.github/wiki/Preparing-and-Registering-a-Module).

---

## 6. Policy-Aware Engine

The `RiskScoringEngine` produces calibrated risk; the `PolicyEngine` decides what to *do* about it. Keeping policy out of scoring is intentional: overrides, allowlists, appeals, and jurisdiction rules all live here, so policy can change without re-validating the scorer.

### 6.1 Context-aware thresholding

Thresholds are **per-category and per-profile**, not global. The same scam score can be `critical` under `child_safe` and `high` under `general`.

```
RESOLVE_LEVEL(score, category, profile) → level, appliedThreshold

    t ← effective threshold table for (category, profile)
        = { low, medium, high, critical }

    level ← critical  if score ≥ t.critical
            high      if score ≥ t.high
            medium    if score ≥ t.medium
            low       if score ≥ t.low
            none      otherwise
```

Example thresholds for a scam module, lower being stricter:

| Profile | low | medium | high | critical |
|---------|----:|-------:|-----:|---------:|
| `child_safe` | 0.15 | 0.25 | 0.35 | 0.55 |
| `student` | 0.10 | 0.20 | 0.30 | 0.50 |
| `general` | 0.30 | 0.45 | 0.60 | 0.80 |

*Illustrative values. See [Policy & Decisions](#) for authoritative tables.*

Thresholding runs in both engines by design. The scoring engine bands its own output so the assessment is interpretable on its own; the policy engine re-bands using **effective** configuration, which includes runtime sensitivity nudges and enterprise pins that arrive after scoring. Where they differ, the policy engine's value binds.

### 6.2 Risk level to action

The profile maps each risk level to a recommended action, which the protection level then caps:

| Risk level | `general` profile | `child_safe` profile |
|------------|-------------------|----------------------|
| `none` / `low` | `allow` | `allow` |
| `medium` | `label` | `blur` |
| `high` | `blur` | `block` |
| `critical` | `block` | `block` plus `report` |

Resolution order matters. **Blocked categories are checked first**, so an organization-mandated block cannot be bypassed by a local allowlist. The **allowlist** is checked second: a trusted source resolves to `allow` without further evaluation. User-level **overrides**, such as a show-once choice, are bounded and cannot lift a `critical` or enterprise-blocked decision.

**Read more:** [**Policy-Aware Engine**](https://github.com/AEGIS-INFRA/.github/wiki/Policy‐Aware-Engine) covers threshold tables, the `Decision` contract, configuration precedence, remote enterprise policy, and worked examples.

---

## 7. Enforcement Actions

The `EnforcementAdapter` applies the `PolicyEngine`'s decision to the rendered surface. AEGIS defines six actions:

| Action | Effect | Typical trigger |
|--------|--------|-----------------|
| `allow` | Render normally. | Safe content, or allowlisted source. |
| `label` | Render with a visible safety notice or explanation. | Borderline or low-risk deceptive content. |
| `blur` | Obscure behind an interstitial until the user opts in. | Medium or high risk; the user may still proceed. |
| `block` | Prevent the creative from rendering. | High or critical risk. |
| `escalate` | Route to a secondary reviewer, a stricter pass, or a human queue. | Uncertain result; low confidence near a threshold. |
| `report` | Forward the assessment to a reporting or threat-intelligence sink. | Audit, parental alert, or enterprise monitoring. |

Actions are not mutually exclusive in effect: `block` is commonly paired with `report` at `critical`, and under the `strict` protection level the pairing is automatic.

```js
switch (decision.action) {
  case "allow":    render(ad); break;
  case "label":    renderWithNotice(ad, decision.explanation); break;
  case "blur":     renderBlurred(ad, decision.explanation); break;
  case "block":    suppress(ad); break;
  case "escalate": queueForReview(ad, decision); break;
  case "report":   reportSink.send(decision); break;
}
```

> The six names above are AEGIS's canonical set. Module manifests may use `mask`, `warn`, `defer`, or `alert`; the registry rewrites them to `blur`, `label`, `escalate`, and `report` on load. **TODO: confirm the normalization table.**

---

## 8. Fallback Behavior

AEGIS is built to degrade gracefully. A failed model, an unavailable runtime capability, a timeout, or an unparseable input must never crash the host or silently fail open.

### 8.1 The engine never throws to the caller

Evaluation always resolves with a decision. If a module fails, the engine logs it, marks the category at reduced confidence, and continues with the remaining modules. A module exception is contained, not propagated.

### 8.2 Module states

| State | Meaning |
|-------|---------|
| `REGISTERED` | Manifest validated; artifacts not loaded. |
| `LOADING` | Artifacts being fetched and verified. |
| `WARM` | Loaded, session ready, warmed. |
| `ACTIVE` | Currently executing. |
| `DEGRADED` | Non-fatal error or timeout; retried next event, contributes reduced confidence. |
| `DISABLED` | Not enabled for the active profile; never loaded. |
| `QUARANTINED` | Signature or integrity-hash verification failed; will not execute. |
| `UNLOADED` | Artifacts released. |

Integrity matters. Module bundles are signed and each artifact is verified against a SHA-256 hash. A mismatch quarantines the module, and the event is noted in diagnostics.

### 8.3 Configurable fallback action

When analysis cannot complete in time or no module could contribute, AEGIS returns the integrator's configured `fallback` action and tags the result `source: "fallback"`:

| `fallback` | When to use |
|------------|-------------|
| `allow` | Maximize availability; lowest safety. |
| `label` | Balanced default. |
| `blur` | Safer; the user can still opt in. |
| `block` | Strictest; appropriate for `child_safe`. |

A `source: "fallback"` on a result that should have been high-risk is the first thing to check when high-risk content slips through.

### 8.4 Capability degradation

If a preferred accelerator such as WebGPU is unavailable, modules fall back to a WASM path. On low-memory devices the scheduler may disable image and OCR stages to stay within budget. Every capability check and fallback decision is recorded in diagnostics.

Note that memory budgets are declared and checked per module, not across the enabled set, so several image modules can collectively exceed what a low-tier device supplies.

---

## 9. Metrics and Event Emission

Events are delivered through typed listener callbacks rather than emitted event-name strings: `onDetected` and `onExtracted` from the extraction layer, `onScored` from the scoring engine, and `onEvaluated` from the policy engine.

### 9.1 Audit event shape

```json
{
  "eventId": "evt_01j3v9",
  "snapshotId": "snap_native_002",
  "timestampMs": 1763698800500,
  "riskScore": 0.82,
  "categories": ["scam", "phishing"],
  "action": "block",
  "appliedThreshold": 0.55,
  "downgradedFrom": null,
  "confidence": "high",
  "targetProfile": "general",
  "stagesExecuted": ["rules", "text", "image"],
  "latencyMs": 145,
  "privacy": { "localOnly": true, "containsRawContent": false }
}
```

### 9.2 What is and is not emitted

- **Emitted:** decision, score, categories, confidence, which stages ran, latency, profile, applied threshold, and integrity or degradation flags.
- **Not emitted by default:** raw creative text, images, screenshots, or browsing history. Audit events carry references and metadata, not content.

### 9.3 Local-first, opt-in aggregation

By default, diagnostics stay on-device: counters plus per-session performance and error data. Aggregated or remote telemetry and the optional enterprise monitoring dashboard are **opt-in**, gated behind the same `localOnly` and API-key configuration as the optional remote reputation check.

Useful counters to track in any integration: `candidate.emitted`, `candidate.below_threshold`, `snapshot.extraction_success`, `snapshot.extraction_failed`, `module.degraded`, `module.quarantined`, and the decision distribution. A rising override-to-block ratio is the earliest sign of over-blocking.

---
## 10. Evaluation Goals

Each layer is measured on what it controls, and the targets compound.

| Layer | Primary goals |
|---|---|
| Extraction | ≥ 95% detection recall, ≥ 0.90 boundary IoU, ≤ 5 ms main-thread block |
| Scoring | ≥ 95% precision and ≥ 96% recall on high-risk categories, ECE ≤ 0.05, ≤ 30 MB footprint |
| Policy | 100% determinism and precedence correctness, ≤ 1 ms decisions |

---

## See Also
- [**Getting Started**](https://github.com/AEGIS-INFRA/.github/wiki/Getting-Started): install and run your first evaluation
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction): detection, access modes, and the `CreativeSnapshot`
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework): module host, fusion, and thresholding
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine): score-to-action mapping in depth
- [**Configuration Reference**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration): profiles, protection levels, policies, module manifests
- [**Metrics & Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring): audit event schema, sinks, dashboards
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home): project overview
