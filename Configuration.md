# Configuration

This page is the **authoritative configuration reference** for AEGIS CORE. It defines every supported property, its type, default, and how values are resolved across layers.

Where earlier pages left the schema open, this page is canonical:

- The enforcement vocabulary is **`allow` · `label` · `blur` · `block` · `escalate` · `report`** (the field is named `action`, not `decision`).
- Detected risk categories are carried in **`categories`** (not `reasons`).
- The supported target profiles are **`general` · `child_safe` · `student` · `enterprise` · `custom`**.

> Properties are written in canonical dot-notation (`aegis.policy.profile`). The SDK constructors accept a camelCase shorthand that maps onto these keys (e.g. `policy.profile` → `targetProfile`); see [§3](#3-client-properties) and [§11](#11-example-configurations). Package names, endpoints, and a few defaults are **placeholders / TODO** pending the first release.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Configuration Precedence](#2-configuration-precedence)
3. [Client Properties](#3-client-properties)
4. [Detection Properties](#4-detection-properties)
5. [Risk Scoring Properties](#5-risk-scoring-properties)
6. [Policy Properties](#6-policy-properties)
7. [Enforcement Properties](#7-enforcement-properties)
8. [Fallback Properties](#8-fallback-properties)
9. [Metrics Properties](#9-metrics-properties)
10. [Platform-Specific Properties](#10-platform-specific-properties)
11. [Example Configurations](#11-example-configurations)

---

## 1. Introduction

AEGIS CORE is configured through a single namespaced property set under the `aegis.*` prefix. Every property has a built-in default, so a minimal integration needs almost no configuration — by default AEGIS runs **local-only**, at the `standard` protection level, with sensible thresholds and fallbacks.

Configuration can be supplied as:

- a **config object** passed to the SDK constructor (most common),
- a **JSON file** (`aegis.config.json`) loaded by the `ConfigurationProvider`,
- **environment variables** (uppercased, dot → underscore: `aegis.apiKey` → `AEGIS_API_KEY`),
- or, for managed deployments, a **remote enterprise policy**.

All of these are merged according to the precedence rules in §2.

Type conventions used in the tables:

| Type | Meaning |
|------|---------|
| `boolean` | `true` / `false` |
| `string` | free text |
| `url` | absolute URL string |
| `enum(...)` | one of a fixed set |
| `float` | decimal, risk values are normalized `0.0`–`1.0` |
| `integer` | whole number (durations in ms unless noted) |
| `string[]` | array of strings |

---

## 2. Configuration Precedence

When the same property is set in more than one place, later layers win. Resolution order, lowest to highest priority:

1. **Built-in defaults** — compiled into the SDK. Always present.
2. **Environment defaults** — derived from `aegis.environment` (`development` / `staging` / `production`). For example, `production` enables stricter fallback defaults.
3. **App-level configuration** — the config object or `aegis.config.json` you ship with your app.
4. **Target profile configuration** — values implied by the active `aegis.policy.profile` (e.g. `child_safe` lowers risk thresholds and forces full-pipeline inference).
5. **Runtime overrides** — values set programmatically after init (e.g. a user toggling sensitivity, a "show once" override).
6. **Remote enterprise policy** *(if enabled)* — centrally managed policy fetched for managed/enterprise deployments. Highest priority so org policy cannot be overridden locally.

```text
built-in  <  environment  <  app-level  <  profile  <  runtime  <  remote enterprise
 (weakest)                                                            (strongest)
```

**Worked example.** `aegis.risk.threshold.block`:

- built-in default `0.80`
- `production` environment leaves it `0.80`
- your `aegis.config.json` sets `0.85`
- the active `child_safe` profile lowers it to `0.50`
- a runtime override sets `0.45`
- remote enterprise policy pins it to `0.40` → **effective value `0.40`**

> Profiles set *many* properties at once. If you set both a profile and an individual property at the same layer, the explicit property wins within that layer; a higher layer still overrides both.

---

## 3. Client Properties

Top-level identity, environment, and processing mode. The constructor shorthand is shown in the Example column where it differs from the dotted key.

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.enabled` | `boolean` | `true` | Master switch. When `false`, `evaluate()` returns `allow` for everything and emits no events. | `true` |
| `aegis.appId` | `string` | _none_ | App identifier from the console; ties usage to a project. Optional for local-only. | `"app_8f2c91ab"` |
| `aegis.apiKey` | `string` | _none_ | Authorizes the optional cloud layer (remote reputation, monitoring). Omit for local-only. Prefer `AEGIS_API_KEY`. | `"aegis_live_…"` |
| `aegis.environment` | `enum(development, staging, production)` | `development` | Selects environment defaults (logging verbosity, fallback strictness). | `"production"` |
| `aegis.localProcessing.enabled` | `boolean` | `true` | When `true`, all analysis runs on-device and no content leaves the machine. Constructor shorthand: `localOnly`. | `true` |
| `aegis.remoteReputation.enabled` | `boolean` | `false` | Opt in to remote domain/creative reputation lookups. Requires `apiKey`. No effect if `localProcessing.enabled` is `true` unless explicitly allowed. | `false` |
| `aegis.remoteReputation.endpoint` | `url` | `https://<reputation-url>` *(TODO)* | Endpoint for reputation checks when enabled. | `"https://rep.example.com/v1/check"` |
| `aegis.timeoutMs` | `integer` | `300` | Max wall-clock time for one `evaluate()` before the fallback action applies. | `300` |

---

## 4. Detection Properties

Controls candidate detection and creative extraction (the front layer). On web, detection uses live DOM/visibility observers; on mobile, candidates are handed in by the host and only the extraction properties apply.

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.detection.enabled` | `boolean` | `true` | Enables candidate detection. Disable if you supply candidates yourself. | `true` |
| `aegis.detection.adLikelihoodThreshold` | `float` | `0.40` | Minimum ad-likelihood score for a candidate to proceed to extraction. | `0.40` |
| `aegis.detection.observers.mutation` | `boolean` | `true` | Use `MutationObserver` for incremental DOM discovery (web). | `true` |
| `aegis.detection.observers.intersection` | `boolean` | `true` | Use `IntersectionObserver` to prioritize visible candidates (web). | `true` |
| `aegis.detection.observers.resize` | `boolean` | `true` | Use `ResizeObserver` to catch lazy-loaded placements (web). | `true` |
| `aegis.detection.dedupe.enabled` | `boolean` | `true` | Group related nodes into one candidate per creative. | `true` |
| `aegis.detection.maxCandidatesPerView` | `integer` | `50` | Backpressure cap; excess low-confidence candidates are deferred. | `50` |
| `aegis.creativeExtraction.text.enabled` | `boolean` | `true` | Extract visible/accessible text from accessible creatives. | `true` |
| `aegis.creativeExtraction.image.enabled` | `boolean` | `true` | Capture a visual crop / image references where the access mode permits. | `true` |
| `aegis.creativeExtraction.ocr.enabled` | `boolean` | `false` | Run OCR on image-dominant creatives lacking DOM text (cost-gated). | `false` |
| `aegis.creativeExtraction.captureScreenshot` | `boolean` | `false` | Allow visual screenshot capture. Off by default for privacy. | `false` |
| `aegis.creativeExtraction.retentionTtlMs` | `integer` | `3600000` | TTL for locally cached snapshots before eviction (1h). | `3600000` |

---

## 5. Risk Scoring Properties

Controls the scoring engine: the global score→action thresholds, which modules run, and how their results are combined. Profile and remote layers may override thresholds per category (see §2 and the [Policy & Decisions](#) page).

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.risk.threshold.label` | `float` | `0.40` | A `riskScore` ≥ this (but < `blur`) maps to `label`. Below it → `allow`. | `0.40` |
| `aegis.risk.threshold.blur` | `float` | `0.60` | A `riskScore` ≥ this (but < `block`) maps to `blur`. | `0.60` |
| `aegis.risk.threshold.block` | `float` | `0.80` | A `riskScore` ≥ this maps to `block`. | `0.80` |
| `aegis.risk.modules.enabled` | `string[]` | _all registered_ | Harm-category modules to run. Empty means none; omit to run all enabled for the profile. | `["scam","phishing","adult_content"]` |
| `aegis.risk.fusion.strategy` | `enum(weighted_late, max)` | `weighted_late` | How multiple modules per category are combined. | `"weighted_late"` |
| `aegis.risk.progressiveInference.enabled` | `boolean` | `true` | Run inference stages in cost order, gating expensive stages. | `true` |
| `aegis.risk.earlyExit.enabled` | `boolean` | `true` | Allow early exit on a critical-level module hit. Forced `false` by `child_safe`. | `true` |
| `aegis.risk.confidence.minForAutoAction` | `enum(low, medium, medium_high, high)` | `medium` | Below this confidence, a non-`allow` result is downgraded toward `escalate`. | `"medium"` |

> Thresholds must satisfy `label ≤ blur ≤ block`. The `ConfigurationProvider` rejects configs that violate this ordering. **TODO: confirm validation error codes.**

---

## 6. Policy Properties

Maps risk to behavior under an audience profile, plus allowlists and category controls. The `PolicyEngine` owns these.

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.policy.profile` | `enum(general, child_safe, student, enterprise, custom)` | `general` | Active target profile. Selects modules and threshold sets. Constructor shorthand: `targetProfile`. | `"child_safe"` |
| `aegis.policy.protectionLevel` | `enum(off, standard, strict, custom)` | `standard` | Aggressiveness of enforcement. `off` returns `allow` for all. | `"strict"` |
| `aegis.policy.childSafeMode.enabled` | `boolean` | `false` | Convenience switch: forces strict thresholds, full-pipeline inference, no early exit, and `block` fallbacks. Implied by the `child_safe` profile. | `true` |
| `aegis.policy.allowedDomains` | `string[]` | `[]` | Trusted domains/sources; bypass classification and return `allow`. | `["blog.example.com"]` |
| `aegis.policy.blockedCategories` | `string[]` | `[]` | Categories always escalated to `block` regardless of score. | `["adult_content","malware"]` |
| `aegis.policy.overrides.showOnce.enabled` | `boolean` | `true` | Allow a user "show once" override on a `blur` interstitial. | `true` |
| `aegis.policy.sensitivity` | `float` | `0.0` | Global threshold nudge in `[-0.5, 0.5]`; negative = stricter. | `-0.1` |

---

## 7. Enforcement Properties

How the chosen action is applied and where `escalate`/`report` are routed. The `EnforcementAdapter` owns these.

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.enforcement.defaultAction` | `enum(allow, label, blur, block, escalate, report)` | `label` | Action used when policy yields no specific decision (rare). | `"label"` |
| `aegis.enforcement.blur.style` | `enum(solid, pixelate, frosted)` | `frosted` | Visual treatment for `blur` interstitials. | `"frosted"` |
| `aegis.enforcement.label.text` | `string` | `"Flagged by AEGIS"` | Default notice text for `label`. Overridable per decision via `explanation`. | `"Possible scam"` |
| `aegis.enforcement.escalate.endpoint` | `url` | _none_ | Where `escalate` routes for secondary review. Omit to handle in-app. | `"https://review.example.com/queue"` |
| `aegis.enforcement.report.sink` | `url` | _none_ | Where `report` forwards assessments (audit / threat intel / parent alert). | `"https://reports.example.com/v1"` |

---

## 8. Fallback Properties

Behavior when analysis can't complete. AEGIS never throws to the caller; it returns one of these actions and tags the result `source: "fallback"`. See [How It Works → Fallback Behavior](#).

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.fallback.onModelUnavailable` | `enum(allow, label, blur, block)` | `label` | Action when a required model can't load or initialize. | `"label"` |
| `aegis.fallback.onNetworkUnavailable` | `enum(allow, label, blur, block)` | `allow` | Action when a *required* remote check is unreachable. Local scoring still runs first; this applies only if remote was mandatory. | `"label"` |
| `aegis.fallback.onTimeout` | `enum(allow, label, blur, block)` | `label` | Action when `aegis.timeoutMs` is exceeded. | `"blur"` |
| `aegis.fallback.onModuleError` | `enum(continue, label, blur, block)` | `continue` | `continue` = drop the failed module, score with the rest at reduced confidence. | `"continue"` |

> Under `child_safe`, fallback actions default to `block`. Production environments default `onNetworkUnavailable` to `label` rather than `allow`. **TODO: confirm environment-specific overrides.**

---

## 9. Metrics Properties

Audit-event emission and (opt-in) telemetry. The `MetricsReporter` owns these.

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.metrics.enabled` | `boolean` | `true` | Emit a structured audit event per evaluation. | `true` |
| `aegis.metrics.localOnly` | `boolean` | `true` | Keep events on-device; no remote transmission. | `true` |
| `aegis.metrics.sampleRate` | `float` | `1.0` | Fraction of events emitted, `0.0`–`1.0`. `1.0` = every evaluation. | `0.25` |
| `aegis.metrics.endpoint` | `url` | _none_ | Remote sink for aggregated telemetry. Requires `localOnly=false` and `apiKey`. | `"https://metrics.example.com/v1"` |
| `aegis.metrics.includeContent` | `boolean` | `false` | Include raw creative text/images in events. Off by default for privacy. | `false` |
| `aegis.metrics.flushIntervalMs` | `integer` | `10000` | Batching interval for remote flush. | `10000` |

---

## 10. Platform-Specific Properties

Each platform exposes a small namespace for runtime and integration concerns. Cross-platform properties above apply everywhere; these refine behavior per platform.

### Web (`aegis.web.*`)

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.web.observeShadowDom` | `boolean` | `true` | Treat Shadow DOM hosts as candidates (`shadow_host_only` access mode). | `true` |
| `aegis.web.serviceWorker.prefetch` | `boolean` | `true` | Prefetch/cache model artifacts during idle via Service Worker + IndexedDB. | `true` |
| `aegis.web.runtime.webgpu.preferred` | `boolean` | `true` | Prefer WebGPU for ML modules; fall back to WASM if unavailable. | `true` |

### Android (`aegis.android.*`)

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.android.webViewIntegration` | `boolean` | `false` | Hook `WebView`-rendered ad surfaces. | `true` |
| `aegis.android.foregroundOnly` | `boolean` | `true` | Only evaluate while the app is foregrounded (battery). | `true` |
| `aegis.android.runtime.nnapi.preferred` | `boolean` | `true` | Prefer NNAPI acceleration where available. | `true` |

### iOS (`aegis.ios.*`)

| Property | Type | Default | Description | Example |
|----------|------|---------|-------------|---------|
| `aegis.ios.webKitIntegration` | `boolean` | `false` | Hook `WKWebView` content for evaluation. | `true` |
| `aegis.ios.appExtension.enabled` | `boolean` | `false` | Run inside a Content Blocker / app extension context. | `true` |
| `aegis.ios.runtime.coreml.preferred` | `boolean` | `true` | Prefer Core ML acceleration where available. | `true` |

> **TODO:** Confirm platform property names and acceleration backends against the first SDK release.

---

## 11. Example Configurations

### 11.1 JSON (`aegis.config.json`)

A balanced production config with remote features off:

```json
{
  "aegis": {
    "enabled": true,
    "appId": "app_8f2c91ab",
    "environment": "production",
    "localProcessing": { "enabled": true },
    "remoteReputation": { "enabled": false },
    "timeoutMs": 300,
    "detection": {
      "adLikelihoodThreshold": 0.40,
      "dedupe": { "enabled": true }
    },
    "creativeExtraction": {
      "text": { "enabled": true },
      "image": { "enabled": true },
      "ocr": { "enabled": false }
    },
    "risk": {
      "threshold": { "label": 0.40, "blur": 0.60, "block": 0.80 },
      "progressiveInference": { "enabled": true }
    },
    "policy": {
      "profile": "general",
      "protectionLevel": "standard",
      "allowedDomains": ["blog.example.com"],
      "blockedCategories": ["malware"]
    },
    "enforcement": { "defaultAction": "label" },
    "fallback": {
      "onModelUnavailable": "label",
      "onNetworkUnavailable": "label",
      "onTimeout": "blur"
    },
    "metrics": { "enabled": true, "localOnly": true, "sampleRate": 1.0 }
  }
}
```

### 11.2 JavaScript / Web

The constructor accepts the camelCase shorthand (mapped to `aegis.*` keys) and merges over any loaded `aegis.config.json`:

```js
import { Aegis } from "@aegis/core";

const aegis = new Aegis({
  appId: "app_8f2c91ab",
  environment: "production",
  localOnly: true,                 // aegis.localProcessing.enabled
  targetProfile: "general",        // aegis.policy.profile
  protectionLevel: "standard",     // aegis.policy.protectionLevel
  risk: { threshold: { label: 0.40, blur: 0.60, block: 0.80 } },
  policy: { allowedDomains: ["blog.example.com"], blockedCategories: ["malware"] },
  fallback: { onModelUnavailable: "label", onTimeout: "blur" },
  metrics: { enabled: true, localOnly: true }
});
```

### 11.3 Android / Kotlin

```kotlin
import com.aegis.core.Aegis
import com.aegis.core.AegisConfig

val aegis = Aegis.init(
    context = applicationContext,
    config = AegisConfig(
        appId = "app_8f2c91ab",
        environment = "production",
        localOnly = true,                 // aegis.localProcessing.enabled
        targetProfile = "general",        // aegis.policy.profile
        protectionLevel = "standard",
        riskThresholds = RiskThresholds(label = 0.40f, blur = 0.60f, block = 0.80f),
        allowedDomains = listOf("blog.example.com"),
        blockedCategories = listOf("malware"),
        fallback = Fallback(onModelUnavailable = "label", onTimeout = "blur"),
        metrics = Metrics(enabled = true, localOnly = true)
    )
)
```

### 11.4 iOS / Swift

```swift
import AegisCore

let aegis = Aegis(config: AegisConfig(
    appId: "app_8f2c91ab",
    environment: .production,
    localOnly: true,                       // aegis.localProcessing.enabled
    targetProfile: .general,               // aegis.policy.profile
    protectionLevel: .standard,
    riskThresholds: .init(label: 0.40, blur: 0.60, block: 0.80),
    allowedDomains: ["blog.example.com"],
    blockedCategories: ["malware"],
    fallback: .init(onModelUnavailable: .label, onTimeout: .blur),
    metrics: .init(enabled: true, localOnly: true)
))
```

### 11.5 Child-safe profile (env + override)

Setting the profile pulls in strict thresholds, full-pipeline inference, and `block` fallbacks automatically. Environment variables can supply secrets and environment:

```bash
export AEGIS_API_KEY="aegis_live_xxxxxxxx"
export AEGIS_ENVIRONMENT="production"
```

```js
const aegis = new Aegis({
  appId: "app_8f2c91ab",
  targetProfile: "child_safe",     // forces strict thresholds + block fallbacks
  // childSafeMode.enabled, full-pipeline inference, no early exit are implied
});
```

---

## See Also

> Links are placeholders — update with real wiki URLs.

- **Getting Started** — install and initialize → `[[Getting-Started]]`
- **How It Works** — pipeline and components these properties configure → `[[How-It-Works]]`
- **Policy & Decisions** — per-category, per-profile threshold detail → `[[Policy-and-Decisions]]`
- **Observability** — audit event schema and sinks → `[[Observability]]`
- **Home** — project overview → `[[Home]]`
