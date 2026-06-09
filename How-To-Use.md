# How To Use

A practical, code-first guide to using AEGIS CORE in real applications. If you haven't installed the SDK yet, start with [Getting Started](#); for the property reference, see [Configuration](#).

Throughout this page:

- The client is created with **`AegisClient.init(...)`** (equivalent to the `new Aegis(...)` constructor shown in Getting Started — both return an `AegisClient`).
- The enforcement vocabulary is the canonical set: **`allow` · `label` · `blur` · `block` · `escalate` · `report`**.
- Every scan entry point (`scanCreative`, `scanElement`, `evaluateUrl`) funnels into the same pipeline and returns the same **`Decision`** object.

> **Protection-level note.** This page defines a six-level protection taxonomy — `off`, `monitor`, `label`, `blur`, `block`, `strict` — which supersedes the `off/standard/strict/custom` set sketched on the Configuration page. **TODO: update `aegis.policy.protectionLevel` on the Configuration page to this set** (`standard` ≈ `block`).

---

## Table of Contents

1. [Hello World](#1-hello-world)
2. [Web / JavaScript Usage](#2-web--javascript-usage)
3. [Android Usage](#3-android-usage)
4. [iOS Usage](#4-ios-usage)
5. [Synchronous Evaluation](#5-synchronous-evaluation)
6. [Asynchronous Evaluation](#6-asynchronous-evaluation)
7. [Protection Levels](#7-protection-levels)
8. [Fallbacks](#8-fallbacks)
9. [Performance Thresholds](#9-performance-thresholds)
10. [Target Profile Setup](#10-target-profile-setup)
11. [Policy Overrides](#11-policy-overrides)
12. [Manual Creative Submission](#12-manual-creative-submission)
13. [Automatic Page/App Scanning](#13-automatic-pageapp-scanning)
14. [Handling Decisions](#14-handling-decisions)
15. [Common Patterns](#15-common-patterns)

---

## 1. Hello World

Initialize the client, scan a creative, act on the decision.

```js
import { AegisClient } from "@aegis/core";

const aegis = AegisClient.init({
  appId: "app_8f2c91ab",
  targetProfile: "general",
  protectionLevel: "block",
  localOnly: true
});

const decision = await aegis.scanCreative({
  title: "Win a free phone now",
  body: "Click here to claim your prize",
  landingUrl: "https://example.test/prize"
});

console.log(decision);
// { riskScore: 0.82, categories: ["scam","deceptive_claim"],
//   action: "block", explanation: "High-risk reward scam language." }

aegis.applyDecision(decision, adElement);
```

---

## 2. Web / JavaScript Usage

```js
import { AegisClient } from "@aegis/core";

const aegis = AegisClient.init({
  appId: "app_8f2c91ab",
  targetProfile: "general",
  protectionLevel: "block",
  localOnly: true
});

// Register lifecycle listeners once.
aegis.onDecision((decision, ctx) => {
  console.log(`[aegis] ${decision.action} (${decision.riskScore})`, ctx.snapshotId);
});
aegis.onFallback((info) => console.warn("[aegis] fallback:", info.reason, "→", info.action));
aegis.onMetrics((event) => myMetrics.push(event));

// Scan a specific element on the page (extracts, then evaluates).
const slot = document.querySelector(".ad-slot");
const decision = await aegis.scanElement(slot);
aegis.applyDecision(decision, slot);
```

`scanElement()` runs detection + extraction on that node, then the full scoring/policy pipeline. To scan the whole page automatically instead, see [§13](#13-automatic-pageapp-scanning).

---

## 3. Android Usage

```kotlin
import com.aegis.core.AegisClient
import com.aegis.core.AegisConfig
import com.aegis.core.AdCreative

val aegis = AegisClient.init(
    context = applicationContext,
    config = AegisConfig(
        appId = "app_8f2c91ab",
        targetProfile = "general",
        protectionLevel = "block",
        localOnly = true
    )
)

aegis.onDecision { decision, ctx ->
    Log.d("AEGIS", "${decision.action} (${decision.riskScore}) ${ctx.snapshotId}")
}
aegis.onFallback { info -> Log.w("AEGIS", "fallback: ${info.reason} -> ${info.action}") }
aegis.onMetrics { event -> metrics.record(event) }

lifecycleScope.launch {
    val decision = aegis.scanCreative(
        AdCreative(
            title = "Win a free phone now",
            body = "Click here to claim your prize",
            landingUrl = "https://example.test/prize"
        )
    )
    aegis.applyDecision(decision, adView)
}
```

---

## 4. iOS Usage

```swift
import AegisCore

let aegis = AegisClient.init(config: AegisConfig(
    appId: "app_8f2c91ab",
    targetProfile: .general,
    protectionLevel: .block,
    localOnly: true
))

aegis.onDecision { decision, ctx in
    print("[aegis] \(decision.action) (\(decision.riskScore)) \(ctx.snapshotId)")
}
aegis.onFallback { info in print("[aegis] fallback: \(info.reason) -> \(info.action)") }
aegis.onMetrics { event in metrics.record(event) }

Task {
    let decision = try await aegis.scanCreative(AdCreative(
        title: "Win a free phone now",
        body: "Click here to claim your prize",
        landingUrl: "https://example.test/prize"
    ))
    aegis.applyDecision(decision, on: adView)
}
```

---

## 5. Synchronous Evaluation

A **synchronous** scan runs the rules-only fast path: no model loading, no awaiting, no network. It returns immediately and is bounded by `maxBlockingTimeMs` (see [§9](#9-performance-thresholds)). Use it on the render hot path when you cannot await — for example, deciding whether to paint a slot this frame.

```js
// Rules-only, returns a Decision directly (no Promise).
const decision = aegis.scanCreativeSync({
  title: ad.title,
  body: ad.body,
  landingUrl: ad.href
});

if (decision.action !== "allow") {
  hide(slot);              // act immediately on the cheap signal
  // optionally upgrade with a full async pass in the background:
  aegis.scanCreative(ad).then(d => aegis.applyDecision(d, slot));
}
```

```kotlin
val decision = aegis.scanCreativeSync(creative)   // rules-only, blocking-bounded
if (decision.action != "allow") hide(adView)
```

Synchronous results carry `source: "rules"`. AI-driven categories may be absent; treat a sync `allow` as "no rule fired," not "fully cleared." Confirm with an async pass when accuracy matters.

---

## 6. Asynchronous Evaluation

The **asynchronous** scan runs the full pipeline (rules + AI modules + fusion + policy). It is the default and is bounded by `asyncTimeoutMs`; on timeout it returns the configured fallback action.

```js
try {
  const decision = await aegis.scanCreative(ad);     // full pipeline
  aegis.applyDecision(decision, slot);
} catch (e) {
  // scanCreative never throws for analysis errors — it returns a fallback Decision.
  // A throw here means a programming/config error.
  console.error("aegis usage error:", e);
}
```

```swift
let decision = try await aegis.scanCreative(creative)   // full pipeline
aegis.applyDecision(decision, on: adView)
```

Async decisions carry `source: "ai"`, `"rules"`, `"allowlist"`, or `"fallback"`. See [§14](#14-handling-decisions) for the full object.

---

## 7. Protection Levels

The protection level is the **enforcement ceiling**: it caps how far AEGIS will act, independent of how risky the content scores. Set it at init or at runtime with `setProtectionLevel()`.

| Level | Scanning | Visible enforcement ceiling | Notes |
|-------|----------|-----------------------------|-------|
| `off` | none | none | AEGIS disabled; every `evaluate` returns `allow`, no events. |
| `monitor` | full | none (observe-only) | Scores and emits metrics, but every action is downgraded to `allow`. Shadow mode for tuning. |
| `label` | full | `label` | Risky content is labeled; never blurred or blocked. |
| `blur` | full | `blur` | `block` decisions are downgraded to `blur`; users can still proceed. |
| `block` | full | `block` | Full enforcement up to blocking. The typical production default. |
| `strict` | full | `block` + `report` | Most aggressive: lower thresholds, full-pipeline inference, no early exit, fail-closed fallbacks. Implied by `child_safe`. |

```js
aegis.setProtectionLevel("monitor");   // ship in observe-only, watch metrics
// ...later, once thresholds look right:
aegis.setProtectionLevel("block");
```

```kotlin
aegis.setProtectionLevel("strict")
```

```swift
aegis.setProtectionLevel(.strict)
```

How it works: the `PolicyEngine` computes the natural action from the risk score, then **clamps** it to the ceiling. At `label`, a score that would `block` becomes `label`; at `monitor`, everything becomes `allow` (but is still scored and reported).

---

## 8. Fallbacks

When the pipeline can't complete — a model won't load, a required remote check is unreachable, or a budget is exceeded — AEGIS returns a **fallback decision** instead of throwing. Register `onFallback()` to observe these, and choose a strategy that matches your risk posture.

```js
aegis.onFallback((info) => {
  // info: { reason, action, source: "fallback", category? }
  console.warn("aegis fallback:", info.reason, "→", info.action);
});
```

Supported strategies (set via config or per profile):

| Strategy | Behavior | Good for |
|----------|----------|----------|
| **allow with warning** | Returns `allow`, attaches a warning `explanation`, emits a fallback event. | Availability-first surfaces where over-blocking is costly. |
| **label only** | Returns `label` regardless of why analysis failed. | Balanced default; user is informed without hard blocking. |
| **use cached policy** | Reuses the last-known-good remote/enterprise policy and cached module results. | Managed deployments that briefly lose connectivity. |
| **fail closed** | Returns `block` on any inability to evaluate. | `child_safe` mode — safety over availability. |
| **fail open** | Returns `allow` on any inability to evaluate. | Low-risk `general`/adult contexts where false blocks hurt more. |

```js
const aegis = AegisClient.init({
  targetProfile: "child_safe",
  protectionLevel: "strict",
  fallback: {
    strategy: "fail_closed",          // child-safe: fail closed
    onModelUnavailable: "block",
    onNetworkUnavailable: "use_cached_policy",
    onTimeout: "block"
  }
});
```

```kotlin
// Low-risk adult mode: fail open, label on transient errors.
val aegis = AegisClient.init(
    context = applicationContext,
    config = AegisConfig(
        targetProfile = "general",
        protectionLevel = "block",
        fallback = Fallback(strategy = "fail_open", onTimeout = "label")
    )
)
```

Rule of thumb: **`child_safe` should fail closed; `general`/adult contexts usually fail open**, with `label only` as the middle ground.

---

## 9. Performance Thresholds

AEGIS runs inside the user's experience, so every scan is budgeted. Exceeding a budget triggers the fallback path rather than jank.

| Property | Applies to | Default | Description |
|----------|-----------|---------|-------------|
| `maxScanLatencyMs` | full async scan | `300` | Total budget for one `scanCreative()` / `scanElement()`. |
| `maxImageAnalysisLatencyMs` | image + OCR stage | `120` | Budget for the image/OCR portion; exceeding it skips those stages. |
| `maxBlockingTimeMs` | sync path / main thread | `5` | Max main-thread blocking per scan (sync path serialization). |
| `asyncTimeoutMs` | full async scan | `300` | Hard timeout; on expiry the configured `onTimeout` fallback applies. |

```js
const aegis = AegisClient.init({
  performance: {
    maxScanLatencyMs: 250,
    maxImageAnalysisLatencyMs: 100,
    maxBlockingTimeMs: 4,
    asyncTimeoutMs: 250
  }
});
```

```swift
let aegis = AegisClient.init(config: AegisConfig(
  performance: .init(maxScanLatencyMs: 250, maxImageAnalysisLatencyMs: 100,
                     maxBlockingTimeMs: 4, asyncTimeoutMs: 250)
))
```

> These map to an `aegis.performance.*` namespace that refines the single `aegis.timeoutMs` on the Configuration page. **TODO: add `aegis.performance.*` to the Configuration reference.**

If you see frequent `source: "fallback"` results, raise the relevant budget or disable image/OCR on low-end devices (`aegis.creativeExtraction.image.enabled = false`).

---

## 10. Target Profile Setup

A target profile selects which harm-category modules run and which threshold set applies. Set it at init, or swap it at runtime with `configureTargetProfile()`.

```js
// At init:
const aegis = AegisClient.init({ targetProfile: "student" });

// At runtime (e.g. a parent enables child mode):
aegis.configureTargetProfile("child_safe");

// Custom profile: explicit modules + thresholds.
aegis.configureTargetProfile("custom", {
  modules: ["scam", "phishing", "adult_content", "malware"],
  thresholds: { label: 0.30, blur: 0.45, block: 0.60 },
  fallback: { strategy: "fail_closed" }
});
```

```kotlin
aegis.configureTargetProfile("child_safe")
```

```swift
aegis.configureTargetProfile(.childSafe)
```

Switching profiles takes effect on the next scan: modules disabled for the new profile are unloaded, newly required modules are lazily loaded. Profiles also pull in their own fallback and protection-level defaults (e.g. `child_safe` → `strict` + fail-closed).

---

## 11. Policy Overrides

Overrides let users and operators adjust behavior without changing the profile. They resolve at the runtime-override layer (above app config, below remote enterprise policy).

```js
// Allowlist a trusted source — bypasses classification, returns allow.
aegis.policy.allow("blog.example.com");

// Always block a category regardless of score.
aegis.policy.blockCategory("adult_content");

// User chose "show once" on a blurred interstitial.
aegis.policy.override({ snapshotId: decision.snapshotId, action: "allow", scope: "once" });

// Nudge global sensitivity stricter (negative = stricter).
aegis.policy.setSensitivity(-0.1);
```

```kotlin
aegis.policy.allow("blog.example.com")
aegis.policy.blockCategory("malware")
aegis.policy.override(Override(snapshotId = decision.snapshotId, action = "allow", scope = "once"))
```

Remote enterprise policy (if enabled) still takes precedence over local overrides — an allowlist entry can't re-enable a category the org has globally blocked.

---

## 12. Manual Creative Submission

When you already have the creative's fields (common on mobile, or when you control the ad markup), submit them directly with `scanCreative()`. You can also evaluate just a landing URL with `evaluateUrl()`.

```js
// Full creative.
const decision = await aegis.scanCreative({
  title: "Earn rewards faster with the Nova Card",
  body: "Sponsored",
  landingUrl: "https://offers.example.com/nova",
  imageUrl: "https://cdn.example.com/nova.jpg",
  placement: "feed"
});

// URL/domain only — reputation + URL heuristics, no creative needed.
const linkDecision = await aegis.evaluateUrl("https://example.test/prize");
if (linkDecision.action === "block") preventNavigation();
```

```kotlin
val decision = aegis.scanCreative(
    AdCreative(
        title = "Earn rewards faster with the Nova Card",
        body = "Sponsored",
        landingUrl = "https://offers.example.com/nova",
        imageUrl = "https://cdn.example.com/nova.jpg",
        placement = "feed"
    )
)
val link = aegis.evaluateUrl("https://example.test/prize")
```

```swift
let decision = try await aegis.scanCreative(AdCreative(
    title: "Earn rewards faster with the Nova Card",
    body: "Sponsored",
    landingUrl: "https://offers.example.com/nova",
    imageUrl: "https://cdn.example.com/nova.jpg",
    placement: "feed"
))
let link = try await aegis.evaluateUrl("https://example.test/prize")
```

`evaluateUrl()` is lightweight and ideal as a pre-navigation guard on click-through links.

---

## 13. Automatic Page/App Scanning

Instead of scanning surfaces one at a time, let AEGIS watch for candidates and scan them as they appear. On web this wires up the DOM/visibility observers; decisions arrive via `onDecision()`.

```js
// Start watching the whole document (or a subtree).
aegis.startAutoScan({
  root: document.body,
  autoApply: true            // apply decisions automatically as candidates resolve
});

// If autoApply is false, apply them yourself:
aegis.onDecision((decision, ctx) => {
  if (!decision.applied && ctx.element) aegis.applyDecision(decision, ctx.element);
});

// Stop when leaving the view.
window.addEventListener("beforeunload", () => aegis.stopAutoScan());
```

```kotlin
// Android: auto-scan WebView-rendered surfaces (requires webViewIntegration).
aegis.startAutoScan(AutoScanConfig(autoApply = true))
// ...
aegis.stopAutoScan()
```

Auto-scan respects detection backpressure (`maxCandidatesPerView`) and the performance budgets in §9. For a SPA, call `startAutoScan` once after mount rather than per route — the observers handle subsequent DOM changes.

---

## 14. Handling Decisions

Every scan returns a `Decision`. `applyDecision()` performs the platform-appropriate enforcement, but you can also branch manually.

**The `Decision` object**

| Field | Type | Description |
|-------|------|-------------|
| `action` | enum | `allow` / `label` / `blur` / `block` / `escalate` / `report`. |
| `riskScore` | float | Normalized risk `0.0`–`1.0`. |
| `categories` | string[] | Detected risk categories. |
| `confidence` | enum | `low` / `medium` / `medium_high` / `high`. |
| `explanation` | string | Human-readable rationale, safe to surface. |
| `source` | enum | `rules` / `ai` / `allowlist` / `fallback`. |
| `snapshotId` | string | Correlates with metrics/audit events. |

```js
// Let AEGIS apply enforcement (recommended).
aegis.applyDecision(decision, slot);

// Or branch yourself for custom UI.
switch (decision.action) {
  case "allow":    render(slot); break;
  case "label":    renderWithNotice(slot, decision.explanation); break;
  case "blur":     renderBlurred(slot, decision.explanation); break;
  case "block":    suppress(slot); break;
  case "escalate": queueForReview(slot, decision); break;
  case "report":   reportSink.send(decision); break;
}
```

```swift
aegis.applyDecision(decision, on: adView)
// or:
switch decision.action {
case "block": adView.isHidden = true
case "blur":  adView.applyBlur(reason: decision.explanation)
default:      break
}
```

`escalate` and `report` route to the endpoints/sinks set in [Enforcement Properties](#); if none are configured, `applyDecision` treats `escalate` like `blur` and `report` like a no-op visual (the event is still emitted).

---

## 15. Common Patterns

**Observe before enforcing.** Ship at `monitor`, watch the decision distribution via `onMetrics()`, then graduate to `block` once false positives look acceptable.

```js
const aegis = AegisClient.init({ protectionLevel: "monitor" });
aegis.onMetrics(e => dashboard.record(e));
// review for a week → aegis.setProtectionLevel("block");
```

**Cheap sync gate, full async upgrade.** Use `scanCreativeSync()` to avoid painting obvious junk this frame, then confirm asynchronously.

```js
const fast = aegis.scanCreativeSync(ad);
if (fast.action !== "allow") hide(slot);
aegis.scanCreative(ad).then(d => aegis.applyDecision(d, slot));
```

**Pre-navigation link guard.** Check destinations on click without needing the creative.

```js
link.addEventListener("click", async (e) => {
  const d = await aegis.evaluateUrl(link.href);
  if (d.action === "block") { e.preventDefault(); showBlockedNotice(d.explanation); }
});
```

**Parental toggle.** Flip the whole posture in one call.

```js
function setKidMode(on) {
  aegis.configureTargetProfile(on ? "child_safe" : "general");
  // child_safe pulls in strict + fail-closed automatically
}
```

**Graceful low-end devices.** Drop image/OCR and widen budgets when the device is constrained.

```js
if (navigator.deviceMemory && navigator.deviceMemory < 2) {
  aegis.configure({ creativeExtraction: { image: { enabled: false } },
                    performance: { asyncTimeoutMs: 500 } });
}
```

---

## See Also

> Links are placeholders — update with real wiki URLs.

- **Getting Started** — install and first scan → `[[Getting-Started]]`
- **Configuration** — full property reference → `[[Configuration]]`
- **How It Works** — pipeline and components → `[[How-It-Works]]`
- **Policy & Decisions** — threshold and category detail → `[[Policy-and-Decisions]]`
- **Home** — project overview → `[[Home]]`
