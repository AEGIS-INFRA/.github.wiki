# Metrics and Monitoring

AEGIS CORE emits structured events for every meaningful step of the pipeline so operators can answer three questions: *Is protection working? Is it fast enough? Is it over- or under-blocking?* This page defines the event taxonomy, the metrics derived from it, the privacy rules that govern all of it, and how to build a dashboard.

By default, **everything here is local-first**: events stay on-device unless you explicitly enable remote telemetry and the user has consented. See [§9](#9-privacy-considerations) — it is not optional reading.

Relevant configuration: `aegis.metrics.enabled`, `aegis.metrics.localOnly`, `aegis.metrics.sampleRate`, `aegis.metrics.endpoint`, `aegis.metrics.includeContent` (see [Configuration](#)). Events are observed in-app via `onMetrics()` (see [How To Use](#)).

---

## Table of Contents

1. [Overview](#1-overview)
2. [Event Types](#2-event-types)
3. [Decision Metrics](#3-decision-metrics)
4. [Device Usage Metrics](#4-device-usage-metrics)
5. [Latency Metrics](#5-latency-metrics)
6. [Risk Category Metrics](#6-risk-category-metrics)
7. [Enforcement Metrics](#7-enforcement-metrics)
8. [Fallback Metrics](#8-fallback-metrics)
9. [Privacy Considerations](#9-privacy-considerations)
10. [Example Event Payloads](#10-example-event-payloads)
11. [Dashboard Recommendations](#11-dashboard-recommendations)

---

## 1. Overview

Every event shares a common **envelope** and carries only references and metadata — never raw creative content by default.

```json
{
  "type": "aegis.risk.scored",
  "eventId": "evt_01j3v9",
  "timestampMs": 1763698800500,
  "sessionId": "sess_ephemeral_7c2",
  "sdkVersion": "x.y.z",
  "environment": "production",
  "targetProfile": "general",
  "snapshotId": "snap_native_002",
  "privacy": { "localOnly": true, "containsRawContent": false }
}
```

| Envelope field | Description |
|----------------|-------------|
| `type` | One of the event types in §2. |
| `eventId` | Unique per event. |
| `timestampMs` | Epoch milliseconds. |
| `sessionId` | **Ephemeral**, rotates per session; not a stable user/device identifier. |
| `sdkVersion` / `environment` / `targetProfile` | Context for slicing dashboards. |
| `snapshotId` | Correlates events for the same creative across the pipeline. |
| `privacy` | Confirms local-only handling and that no raw content was attached. |

Events stream through the `MetricsReporter`. You consume them with `onMetrics()`; aggregation (counts, rates, percentiles) happens in your dashboard layer, not in the SDK.

```js
aegis.onMetrics((event) => {
  counters.inc(event.type);
  if (event.type === "aegis.risk.scored") riskScores.observe(event.riskScore);
});
```

---

## 2. Event Types

| Event type | Emitted when | Key fields |
|------------|--------------|------------|
| `aegis.sdk.initialized` | The client finishes init. | `targetProfile`, `protectionLevel`, `localOnly`, `modulesEnabled` |
| `aegis.creative.detected` | A candidate clears the ad-likelihood threshold. | `adLikelihood`, `accessMode`, `placement` |
| `aegis.creative.extracted` | A `CreativeSnapshot` is produced. | `snapshotType`, `hasText`, `hasImage`, `extractionNotes` |
| `aegis.risk.scored` | Scoring completes. | `riskScore`, `categories`, `confidence`, `stagesExecuted` |
| `aegis.policy.evaluated` | Policy maps score → action. | `action`, `appliedThreshold`, `protectionLevel`, `downgradedFrom` |
| `aegis.action.allowed` | Final action is `allow`. | `category?`, `source` |
| `aegis.action.labeled` | Final action is `label`. | `categories`, `riskScore` |
| `aegis.action.blurred` | Final action is `blur`. | `categories`, `riskScore` |
| `aegis.action.blocked` | Final action is `block`. | `categories`, `riskScore` |
| `aegis.fallback.used` | A fallback decision was returned. | `reason`, `strategy`, `action` |
| `aegis.error` | A non-fatal error occurred. | `code`, `component`, `severity` |
| `aegis.performance.latency` | Per-scan timing breakdown. | `total`, `extraction`, `image`, `policy`, `modelLoad` |

> `escalate` and `report` outcomes are reported under `aegis.policy.evaluated` (with `action: "escalate"` / `"report"`) plus routing-success fields; there is no separate `aegis.action.escalated` event in v1. **TODO: confirm whether dedicated escalate/report events are needed.**

---

## 3. Decision Metrics

These answer "what is AEGIS deciding, and how risky is the traffic?" They are derived primarily from `aegis.risk.scored` and the `aegis.action.*` events.

| Metric | Source | Description |
|--------|--------|-------------|
| **Total creatives scanned** | count of `aegis.risk.scored` | Denominator for most rates. |
| **Allowed count** | count of `aegis.action.allowed` | — |
| **Labeled count** | count of `aegis.action.labeled` | — |
| **Blurred count** | count of `aegis.action.blurred` | — |
| **Blocked count** | count of `aegis.action.blocked` | — |
| **Action distribution** | derived | Share of each action; the headline health signal. |
| **Average risk score** | mean of `riskScore` | Tracks overall traffic risk over time. |
| **Risk score distribution** | histogram of `riskScore` | Reveals clustering near thresholds (tuning signal). |
| **Confidence distribution** | `confidence` field | Share of `low`/`medium`/`medium_high`/`high`. High `low`-confidence share suggests model gaps. |

A useful invariant for sanity checks: `allowed + labeled + blurred + blocked + escalated + reported == total scanned` (per scan, the final action is single-valued).

---

## 4. Device Usage Metrics

AEGIS runs on the user's device, so resource impact is a first-class metric. These come from `aegis.performance.latency` and periodic device samples.

| Metric | Description |
|--------|-------------|
| **CPU impact** | Estimated main-thread + worker CPU time attributable to AEGIS per scan and per minute. |
| **Memory impact** | WASM heap + tensor buffer footprint; peak and steady-state. |
| **Model cache hit rate** | Share of scans served from cached model artifacts (IndexedDB / disk) vs cold load. |
| **Device tier distribution** | Share of `tier 1/2/3` devices, to interpret latency and degradation. |
| **Stages disabled under load** | How often image/OCR stages were skipped to stay within the memory envelope. |
| **Foreground-only skips** (mobile) | Scans deferred because the app was backgrounded. |

Keep AEGIS's CPU and memory impact bounded: the main thread should be blocked no more than `maxBlockingTimeMs` per scan (default `5 ms`). A rising main-thread figure is an early warning of jank.

---

## 5. Latency Metrics

Timing is reported per scan via `aegis.performance.latency`, plus `modelLoad` on first use.

| Metric | Description |
|--------|-------------|
| **Scan latency p50 / p95 / p99** | End-to-end `scanCreative()` time. Track percentiles, not just the mean. |
| **Model load time** | One-time (per session) cost to fetch + initialize a model; excluded from steady-state scan latency. |
| **Image analysis latency** | Time in the image + OCR stage; gated by `maxImageAnalysisLatencyMs`. |
| **Text extraction latency** | Time to produce text from the snapshot. |
| **Policy evaluation latency** | Time in the `PolicyEngine` (threshold + override resolution). |
| **Stage breakdown** | Per-stage timing to locate the bottleneck. |

Target reference (validate on real hardware): full-pipeline P90 under `300 ms`, main-thread blocking under `5 ms`. Alert when p95 scan latency approaches `asyncTimeoutMs`, since scans near the timeout convert into fallbacks.

```js
aegis.onMetrics((e) => {
  if (e.type === "aegis.performance.latency") {
    scanHist.observe(e.total);
    stageHist.observe("image", e.image);
    stageHist.observe("policy", e.policy);
  }
});
```

---

## 6. Risk Category Metrics

Derived from the `categories` array on `aegis.risk.scored` and `aegis.action.*` events.

| Metric | Description |
|--------|-------------|
| **Per-category volume** | Count of scans triggering each category (`scam`, `phishing`, `adult_content`, `malware`, `counterfeit`, `deceptive_claim`, …). |
| **Per-category average score** | Mean `riskScore` when a category is present; spots categories drifting toward thresholds. |
| **Category co-occurrence** | Which categories fire together (e.g. `scam` + `deceptive_claim`). |
| **Blocked-category hits** | How often `aegis.policy.blockedCategories` forced a `block`. |
| **Category action mix** | For each category, the share of allow/label/blur/block — reveals which categories drive enforcement. |

This is where tuning lives: if one category dominates blocks but draws many override/false-positive reports (§7), its thresholds or module likely need adjustment.

---

## 7. Enforcement Metrics

These measure what actually happened to the user-visible surface, and how users responded. Sourced from `aegis.policy.evaluated`, `aegis.action.*`, and user-override signals.

| Metric | Description |
|--------|-------------|
| **Actions applied vs downgraded** | How often the protection-level ceiling downgraded an action (e.g. `block` → `blur` under the `blur` level, or → `allow` under `monitor`). Uses `downgradedFrom`. |
| **User overrides** | Count of "show once" / allowlist overrides users applied to a `blur`/`block`. A high rate signals over-blocking. |
| **False-positive reports** | User- or reviewer-submitted reports that a decision was wrong. The key precision signal. |
| **Escalation volume** | Count of `escalate` outcomes and their routing-success rate. |
| **Report routing** | Count of `report` outcomes and delivery success to the configured sink. |
| **Override-to-block ratio** | Overrides ÷ blocks; a proxy for user-perceived precision. |

False-positive reports and user overrides are the two metrics most worth alerting on — they are your real-world precision signal, and they should be reviewed alongside the per-category metrics in §6.

---

## 8. Fallback Metrics

When the pipeline can't complete, AEGIS returns a fallback decision and emits `aegis.fallback.used`. Tracking these protects against silent quality loss.

| Metric | Description |
|--------|-------------|
| **Fallback rate** | `aegis.fallback.used` ÷ total scanned. The single most important reliability metric. |
| **Fallback by reason** | Breakdown by `reason`: `model_unavailable`, `network_unavailable`, `timeout`, `module_error`. |
| **Fallback by strategy** | Which strategy resolved it: `allow_with_warning`, `label_only`, `use_cached_policy`, `fail_closed`, `fail_open`. |
| **Degraded module count** | Modules in the `DEGRADED` state this session. |
| **Quarantined module count** | Modules failing signature/hash verification (`QUARANTINED`). A spike may indicate a bad update or tampering. |
| **Cached-policy usage** | How often `use_cached_policy` served a decision during connectivity loss. |

A fallback rate above a few percent usually points to a budget set too tight (raise `asyncTimeoutMs` / `maxImageAnalysisLatencyMs`) or a model that isn't loading on certain device tiers. Under `child_safe`, confirm fallbacks are failing **closed** (`block`), not open.

---

## 9. Privacy Considerations

Metrics must never turn AEGIS into a surveillance layer. The default posture is strict, and these rules apply to all events:

- **No raw browsing history.** Events record that *a* creative was scanned, not the page, URL path, or navigation trail. Domains appear only as coarse reputation references where policy requires, never a full history.
- **No raw ad text.** Events carry `hasText`/`hasImage` booleans, `categories`, and scores — not the headline, body, or CTA copy.
- **No screenshots or raw images.** Visual captures stay local; they are never attached to telemetry.
- **No personal data.** No names, emails, account IDs, device fingerprints, or stable cross-site identifiers. `sessionId` is ephemeral and rotates.
- **No child-identifying information.** Under `child_safe`, AEGIS must not emit anything that could identify a minor, and should default to `localOnly` with no remote endpoint.

These defaults are enforced by configuration: `aegis.metrics.localOnly = true` and `aegis.metrics.includeContent = false`. Transmitting anything off-device requires **all** of: `localOnly=false`, a configured `endpoint`, an `apiKey`, and — for any content-bearing fields — explicit, informed user/guardian **consent**.

```js
// Remote telemetry is opt-in AND consent-gated. Content is never included by default.
const aegis = AegisClient.init({
  metrics: {
    enabled: true,
    localOnly: false,            // requires endpoint + apiKey
    endpoint: "https://metrics.example.com/v1",
    includeContent: false,       // keep false unless separately consented
    sampleRate: 0.1
  }
});
```

> **Consent gate.** If you ever set `includeContent: true`, you are responsible for obtaining and recording consent and for honoring withdrawal. For minors, prefer never enabling it. **TODO: link the consent/DPA guidance page once published.**

`sampleRate` reduces volume (and exposure) by emitting only a fraction of events; lower it in privacy-sensitive deployments.

---

## 10. Example Event Payloads

All payloads include the common envelope from §1 (omitted below for brevity except where relevant). None contain raw content.

**`aegis.sdk.initialized`**

```json
{
  "type": "aegis.sdk.initialized",
  "timestampMs": 1763698800000,
  "targetProfile": "general",
  "protectionLevel": "block",
  "localOnly": true,
  "modulesEnabled": ["scam", "phishing", "adult_content", "malware"]
}
```

**`aegis.creative.detected`**

```json
{
  "type": "aegis.creative.detected",
  "snapshotId": "snap_native_002",
  "adLikelihood": 0.91,
  "accessMode": "dom_subtree_accessible",
  "placement": "feed"
}
```

**`aegis.creative.extracted`**

```json
{
  "type": "aegis.creative.extracted",
  "snapshotId": "snap_native_002",
  "snapshotType": "dom_text_and_image",
  "hasText": true,
  "hasImage": true,
  "extractionNotes": ["sponsored_label_detected", "cta_detected", "visual_crop_captured"],
  "privacy": { "localOnly": true, "containsRawContent": false }
}
```

**`aegis.risk.scored`**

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

**`aegis.policy.evaluated`**

```json
{
  "type": "aegis.policy.evaluated",
  "snapshotId": "snap_native_002",
  "action": "block",
  "appliedThreshold": 0.80,
  "protectionLevel": "block",
  "downgradedFrom": null
}
```

**`aegis.action.blocked`**

```json
{
  "type": "aegis.action.blocked",
  "snapshotId": "snap_native_002",
  "categories": ["scam", "deceptive_claim"],
  "riskScore": 0.82
}
```

**`aegis.fallback.used`**

```json
{
  "type": "aegis.fallback.used",
  "snapshotId": "snap_sidebar_001",
  "reason": "timeout",
  "strategy": "label_only",
  "action": "label"
}
```

**`aegis.error`**

```json
{
  "type": "aegis.error",
  "code": "MODULE_HASH_MISMATCH",
  "component": "RiskScoringEngine",
  "severity": "warning",
  "detail": "module quarantined; continued with remaining modules"
}
```

**`aegis.performance.latency`** (all values in ms)

```json
{
  "type": "aegis.performance.latency",
  "snapshotId": "snap_native_002",
  "total": 145,
  "extraction": 22,
  "text": 18,
  "image": 71,
  "policy": 6,
  "modelLoad": 0
}
```

---

## 11. Dashboard Recommendations

A practical AEGIS dashboard has five rows. Slice each by `targetProfile`, `environment`, and `sdkVersion`.

**Row 1 — Health (at a glance)**
- Action distribution over time (stacked: allow/label/blur/block/escalate/report).
- Total creatives scanned (volume).
- Fallback rate (single big number + sparkline). **Alert** if it exceeds your reliability target.

**Row 2 — Risk**
- Risk score histogram (spot clustering near thresholds).
- Average risk score trend.
- Confidence distribution.

**Row 3 — Performance**
- Scan latency p50/p95/p99. **Alert** when p95 nears `asyncTimeoutMs`.
- Stage breakdown (extraction / text / image / policy).
- Model load time and cache hit rate.

**Row 4 — Categories & Precision**
- Per-category volume and action mix (bar chart).
- User overrides and false-positive reports per category. **Alert** on override-to-block ratio spikes.

**Row 5 — Reliability & Device**
- Fallback reason breakdown (model/network/timeout/module_error).
- Degraded / quarantined module counts. **Alert** on any quarantine spike.
- Device tier distribution; CPU/memory impact.

Suggested starting alerts:

| Condition | Why it matters |
|-----------|----------------|
| Fallback rate above target | Reliability or budget regression. |
| p95 scan latency near `asyncTimeoutMs` | Scans about to convert to fallbacks. |
| Override-to-block ratio rising | Likely over-blocking (precision drop). |
| Quarantined-module spike | Bad model update or tampering. |
| `low`-confidence share rising | Model coverage gap for current traffic. |

> **TODO:** Finalize the metric key namespace, the remote sink schema, and the alert default thresholds in coordination with the SDK release.

---

## See Also

> Links are placeholders — update with real wiki URLs.

- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — where these events originate
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — `aegis.metrics.*` and performance properties
- [**How To Use**](https://github.com/AEGIS-INFRA/.github/wiki/How-To-Use) — `onMetrics()` and protection levels
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home) — project overview
