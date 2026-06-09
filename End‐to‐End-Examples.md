
Seven complete, real-world scenarios. Each one walks through the **scenario**, **architecture**, **configuration**, a **code sample**, the **expected decision output**, the **metrics emitted**, and **production notes**.

These build on the rest of the wiki — the API surface from [How To Use](#), the property schema from [Configuration](#), and the event taxonomy from [Metrics and Monitoring](#). Package names and endpoints are placeholders.

---

## Table of Contents

1. [Protecting a JavaScript website from scam ads](#1-protecting-a-javascript-website-from-scam-ads)
2. [Adding child-safe ad protection to an Android app](#2-adding-child-safe-ad-protection-to-an-android-app)
3. [Labeling suspicious sponsored content in an iOS app](#3-labeling-suspicious-sponsored-content-in-an-ios-app)
4. [Using strict mode for a school browsing environment](#4-using-strict-mode-for-a-school-browsing-environment)
5. [Using monitor-only mode for an enterprise pilot](#5-using-monitor-only-mode-for-an-enterprise-pilot)
6. [Handling fallback when local AI models are unavailable](#6-handling-fallback-when-local-ai-models-are-unavailable)
7. [Sending privacy-safe metrics to a dashboard](#7-sending-privacy-safe-metrics-to-a-dashboard)

---

## 1. Protecting a JavaScript website from scam ads

**Scenario.** A news site serves third-party display and native ads. Some slots occasionally render scam, phishing, or "free prize" creatives. The publisher wants to block the harmful ones automatically while leaving legitimate advertising untouched.

**Architecture.** AEGIS runs in the page. DOM/visibility observers find candidate ad surfaces, the local engine scores them, and decisions are applied to the elements as they resolve. Everything is on-device; no content leaves the browser.

```
page DOM ──▶ AEGIS observers ──▶ extract ──▶ score (local) ──▶ policy ──▶ apply to element
```

**Configuration.**

```js
import { AegisClient } from "@aegis/core";

const aegis = AegisClient.init({
  appId: "app_news_01",
  targetProfile: "general",
  protectionLevel: "block",
  localOnly: true,
  risk: { modules: { enabled: ["scam", "phishing", "malware", "deceptive_claim"] } },
  policy: { allowedDomains: ["ads.our-own-network.com"] }   // don't second-guess our own inventory
});
```

**Code sample.**

```js
// Watch the whole page; apply decisions automatically as candidates resolve.
aegis.startAutoScan({ root: document.body, autoApply: true });

aegis.onDecision((d, ctx) => {
  if (d.action !== "allow") {
    console.log(`[aegis] ${d.action}: ${d.categories.join(",")} (${d.riskScore})`);
  }
});

window.addEventListener("beforeunload", () => aegis.stopAutoScan());
```

**Expected decision output.** A "free phone" prize creative:

```json
{ "action": "block", "riskScore": 0.82, "categories": ["scam","deceptive_claim"],
  "confidence": "high", "source": "ai", "explanation": "High-risk reward scam language.",
  "snapshotId": "snap_a1" }
```

A normal retailer ad in the same slot:

```json
{ "action": "allow", "riskScore": 0.07, "categories": [], "confidence": "high",
  "source": "rules", "snapshotId": "snap_a2" }
```

**Metrics emitted (per scam creative).**

```
aegis.creative.detected → aegis.creative.extracted → aegis.risk.scored
→ aegis.policy.evaluated (action: block) → aegis.action.blocked
+ aegis.performance.latency
```

**Production notes.**
- Ship at `protectionLevel: "monitor"` first, watch the action distribution for a week, then switch to `block`.
- Allowlist your own verified ad domains so trusted inventory bypasses classification.
- For SPAs, call `startAutoScan` once after mount; the observers handle subsequent route changes.
- If your site uses a strict Content-Security-Policy, allow the worker/wasm sources the SDK needs (see Platform Guides → Web). **TODO: document required CSP directives.**

---

## 2. Adding child-safe ad protection to an Android app

**Scenario.** A children's learning app embeds a third-party ad SDK. The publisher must keep gambling-style "reward" scams, adult content, and malware away from minors, and must not collect any data that could identify a child.

**Architecture.** Native Android. Ad views (and any `WebView` ad surfaces) hand candidate creatives to AEGIS. The `child_safe` profile runs the full pipeline on-device, fails closed, and keeps all metrics local.

**Configuration.**

```kotlin
import com.aegis.core.AegisClient
import com.aegis.core.AegisConfig

val aegis = AegisClient.init(
    context = applicationContext,
    config = AegisConfig(
        appId = "app_kids_01",
        targetProfile = "child_safe",   // implies strict thresholds, full pipeline, fail-closed
        localOnly = true,
        metrics = Metrics(enabled = true, localOnly = true, includeContent = false),
        android = AndroidConfig(foregroundOnly = true, webViewIntegration = true)
    )
)
```

**Code sample.**

```kotlin
lifecycleScope.launch {
    val decision = aegis.scanCreative(
        AdCreative(
            title = "Spin to win 10,000 coins!",
            body = "Tap now to claim your reward",
            landingUrl = "https://promo.example.test/spin",
            imageUrl = "https://cdn.example.test/spin.png",
            placement = "interstitial"
        )
    )
    aegis.applyDecision(decision, adView)   // hides the view on block
}
```

**Expected decision output.** Under `child_safe`, the strict thresholds push a reward-scam creative to `block`, and even a *low-confidence* result fails closed:

```json
{ "action": "block", "riskScore": 0.61, "categories": ["scam","gambling"],
  "confidence": "medium", "source": "ai",
  "explanation": "Reward/gambling-style solicitation; blocked under child-safe policy.",
  "snapshotId": "snap_k7" }
```

**Metrics emitted.** Local only — no remote transmission, no child-identifying fields:

```
aegis.risk.scored → aegis.policy.evaluated (action: block) → aegis.action.blocked
```

**Production notes.**
- Never set `metrics.includeContent = true` and never configure a remote `endpoint` for a minors' audience.
- `foregroundOnly = true` avoids scanning (and battery use) while backgrounded.
- `child_safe` is a safety layer, not a guarantee — pair it with platform parental controls and supervision.
- Confirm fallbacks fail **closed** here (see Example 6).

---

## 3. Labeling suspicious sponsored content in an iOS app

**Scenario.** A news-feed iOS app shows native sponsored cards. The publisher doesn't want to block them (they're paid inventory) but wants to **label** ones with deceptive or scammy claims so readers are informed.

**Architecture.** Native iOS feed. Each sponsored card is scanned before display; the protection-level ceiling is `label`, so even high-risk scores resolve to a label rather than a block.

**Configuration.**

```swift
import AegisCore

let aegis = AegisClient.init(config: AegisConfig(
    appId: "app_feed_01",
    targetProfile: .general,
    protectionLevel: .label,            // ceiling: nothing is blurred or blocked
    localOnly: true,
    enforcement: .init(labelText: "Flagged: possible misleading claim")
))
```

**Code sample.**

```swift
Task {
    let decision = try await aegis.scanCreative(AdCreative(
        title: "Doctors HATE this one weird trick",
        body: "Sponsored",
        landingUrl: "https://example.test/miracle",
        imageUrl: "https://cdn.example.test/pill.jpg",
        placement: "feed"
    ))

    if decision.action == "label" {
        card.attachSafetyBadge(text: decision.explanation)   // accessible notice
    }
    aegis.applyDecision(decision, on: card)   // also handles label rendering
}
```

**Expected decision output.** The score is high, but the `label` ceiling clamps the action:

```json
{ "action": "label", "riskScore": 0.74, "categories": ["deceptive_claim","fake_health"],
  "confidence": "medium_high", "source": "ai",
  "explanation": "Unsupported health claim language.", "snapshotId": "snap_f3",
  "downgradedFrom": "blur" }
```

**Metrics emitted.**

```
aegis.risk.scored → aegis.policy.evaluated (action: label, downgradedFrom: blur)
→ aegis.action.labeled
```

**Production notes.**
- The `downgradedFrom` field shows what the action *would* have been at a higher protection level — useful when deciding whether to graduate from `label` to `blur`.
- Make the label accessible (VoiceOver) and visually distinct from editorial chrome.
- Use `evaluateUrl()` as a pre-tap guard on the card's click-through if you also want to warn before navigation.

---

## 4. Using strict mode for a school browsing environment

**Scenario.** A school district manages student browsers/Chromebooks and wants the strictest ad protection, centrally controlled, that students can't loosen. Educational domains should always pass; gambling, adult, and malware categories should always be blocked.

**Architecture.** AEGIS embedded in the managed browser environment. A **remote enterprise policy** (district-managed) sits at the top of the precedence chain, so local overrides can't weaken it. Auto-scan applies decisions across pages.

**Configuration.**

```js
const aegis = AegisClient.init({
  appId: "app_district_01",
  targetProfile: "student",
  protectionLevel: "strict",
  remotePolicy: { enabled: true, endpoint: "https://policy.district.example/v1" }, // managed, highest precedence
  policy: {
    allowedDomains: ["*.k12.example.edu", "library.example.org"],
    blockedCategories: ["adult_content", "gambling", "malware"]
  },
  fallback: { strategy: "fail_closed" },
  metrics: { enabled: true, localOnly: true }   // aggregate later, opt-in only
});
```

**Code sample.**

```js
aegis.startAutoScan({ root: document.body, autoApply: true });

aegis.onDecision((d) => {
  if (d.action === "block") showBlockedPlaceholder(d.explanation);
});
```

**Expected decision output.** A gambling ad — always blocked via `blockedCategories`:

```json
{ "action": "block", "riskScore": 0.69, "categories": ["gambling"], "confidence": "high",
  "source": "rules", "explanation": "Category blocked by district policy.", "snapshotId": "snap_s1" }
```

An allowlisted library resource — passes without classification:

```json
{ "action": "allow", "riskScore": 0.0, "categories": [], "source": "allowlist",
  "snapshotId": "snap_s2" }
```

**Metrics emitted.** Local-first; if the district opts in, aggregated counts (no content, no student identifiers) flow to a district dashboard.

```
aegis.risk.scored → aegis.policy.evaluated (action: block) → aegis.action.blocked
```

**Production notes.**
- Remote enterprise policy takes precedence over every local setting, so a student "show once" override cannot re-enable a district-blocked category.
- AEGIS focuses on advertising safety; it complements, but doesn't replace, district web-filtering and CIPA-related controls.
- Keep student telemetry local by default; if aggregating, never include content or child-identifying fields, and follow your district's consent process.

---

## 5. Using monitor-only mode for an enterprise pilot

**Scenario.** A large enterprise wants to evaluate AEGIS before enforcing anything. The goal is to measure *what AEGIS would do* against real traffic — volumes, risk distribution, would-be blocks — with zero user-visible impact.

**Architecture.** AEGIS embedded in the company web app at `protectionLevel: "monitor"`. The full pipeline runs and emits metrics, but every action is downgraded to `allow`. Metrics stream to an internal dashboard.

**Configuration.**

```js
const aegis = AegisClient.init({
  appId: "app_pilot_01",
  targetProfile: "enterprise",
  protectionLevel: "monitor",          // observe-only: scores everything, acts on nothing
  localOnly: true,
  metrics: {
    enabled: true,
    localOnly: false,                  // pilot dashboard (opt-in, content-free)
    endpoint: "https://metrics.corp.example/v1",
    includeContent: false,
    sampleRate: 1.0                     // capture everything during the pilot
  }
});
```

**Code sample.**

```js
// No autoApply needed — monitor takes no action. Just observe.
aegis.startAutoScan({ root: document.body, autoApply: false });

aegis.onMetrics((event) => dashboard.send(event));
```

**Expected decision output.** The returned action is always `allow` under `monitor`, but `downgradedFrom` reveals what *would* have happened:

```json
{ "action": "allow", "riskScore": 0.82, "categories": ["scam"], "confidence": "high",
  "source": "ai", "downgradedFrom": "block", "snapshotId": "snap_p9" }
```

**Metrics emitted.** Full pipeline telemetry, with the would-be action captured:

```json
{ "type": "aegis.policy.evaluated", "snapshotId": "snap_p9",
  "action": "allow", "downgradedFrom": "block", "protectionLevel": "monitor" }
```

**Production notes.**
- Run the pilot for 1–2 weeks, then review the `downgradedFrom` distribution to see your would-be block/blur/label rate before enforcing.
- Watch user-override and false-positive proxies once you graduate — start at `label` or `blur` before `block`.
- `sampleRate: 1.0` is fine for a pilot; lower it for steady-state to reduce volume and exposure.

---

## 6. Handling fallback when local AI models are unavailable

**Scenario.** On some devices a model fails to load (slow network, low memory, blocked fetch) or a scan exceeds its time budget. The integration must behave predictably — and differently for a kids' app (fail closed) versus a general app (fail open).

**Architecture.** Any platform. This example shows the fallback configuration and the `onFallback` observer; the pipeline degrades gracefully and never throws to the caller.

**Configuration (child-safe → fail closed).**

```js
const kids = AegisClient.init({
  targetProfile: "child_safe",
  protectionLevel: "strict",
  fallback: {
    strategy: "fail_closed",
    onModelUnavailable: "block",
    onNetworkUnavailable: "use_cached_policy",
    onTimeout: "block"
  },
  performance: { asyncTimeoutMs: 300, maxImageAnalysisLatencyMs: 120 }
});
```

**Configuration (general → fail open).**

```js
const general = AegisClient.init({
  targetProfile: "general",
  protectionLevel: "block",
  fallback: { strategy: "fail_open", onModelUnavailable: "label", onTimeout: "label" }
});
```

**Code sample.**

```js
kids.onFallback((info) => {
  // info: { reason, action, strategy, source: "fallback", category? }
  console.warn("[aegis] fallback:", info.reason, "→", info.action);
  metrics.inc(`fallback.${info.reason}`);
});

// scanCreative still resolves — with a fallback Decision, not an exception.
const decision = await kids.scanCreative(ad);
kids.applyDecision(decision, slot);
```

**Expected decision output.** Child-safe app, model couldn't load → fails closed:

```json
{ "action": "block", "riskScore": null, "categories": [], "confidence": "low",
  "source": "fallback", "explanation": "Could not evaluate; blocked under child-safe policy.",
  "snapshotId": "snap_x4" }
```

General app, same failure → fails open to a label:

```json
{ "action": "label", "riskScore": null, "categories": [], "confidence": "low",
  "source": "fallback", "explanation": "Could not fully evaluate this content.",
  "snapshotId": "snap_x5" }
```

**Metrics emitted.**

```json
{ "type": "aegis.fallback.used", "snapshotId": "snap_x4",
  "reason": "model_unavailable", "strategy": "fail_closed", "action": "block" }
```
```json
{ "type": "aegis.error", "code": "MODEL_LOAD_FAILED", "component": "RiskScoringEngine",
  "severity": "warning" }
```

**Production notes.**
- Track **fallback rate** closely; a few percent is normal, higher usually means budgets set too tight or a model not loading on certain device tiers.
- Raise `asyncTimeoutMs`/`maxImageAnalysisLatencyMs`, or disable image/OCR on low-memory devices, to cut timeout fallbacks.
- Verify the direction: `child_safe` must fail **closed** (`block`); general contexts typically fail **open** or to `label`.
- A `source: "fallback"` on something that should have been high-risk is the first thing to check when content slips through.

---

## 7. Sending privacy-safe metrics to a dashboard

**Scenario.** An organization wants operational telemetry — decision rates, latency, fallback rate — without ever collecting browsing history, ad copy, screenshots, or personal data.

**Architecture.** AEGIS emits content-free events through the `MetricsReporter`. With remote telemetry enabled (opt-in, consent-gated), references and metadata flow to a dashboard; raw content never does.

**Configuration.**

```js
const aegis = AegisClient.init({
  appId: "app_metrics_01",
  targetProfile: "general",
  protectionLevel: "block",
  metrics: {
    enabled: true,
    localOnly: false,                 // opt in to remote
    endpoint: "https://metrics.example.com/v1",
    includeContent: false,            // never attach raw text/images
    sampleRate: 0.1,                  // 10% sampling reduces volume and exposure
    flushIntervalMs: 10000
  }
});
```

**Code sample.**

```js
aegis.onMetrics((event) => {
  // Forward verbatim — events are already content-free.
  myPipeline.enqueue(event);
});
```

**Expected output (a transmitted event).** No raw content — booleans, scores, categories, and references only:

```json
{
  "type": "aegis.risk.scored",
  "eventId": "evt_77",
  "timestampMs": 1763698800500,
  "sessionId": "sess_ephemeral_7c2",
  "targetProfile": "general",
  "snapshotId": "snap_m2",
  "riskScore": 0.82,
  "categories": ["scam"],
  "confidence": "high",
  "privacy": { "localOnly": false, "containsRawContent": false }
}
```

**Metrics emitted.** The full content-free stream: `aegis.sdk.initialized`, `aegis.risk.scored`, `aegis.policy.evaluated`, `aegis.action.*`, `aegis.fallback.used`, `aegis.performance.latency`.

**Production notes.**
- `sessionId` is ephemeral and rotates; it is not a stable user or device identifier.
- Keep `includeContent: false`. If you ever need content for debugging, gate it behind explicit, recorded consent — and never for minors.
- Use `sampleRate` to cut both cost and exposure; `1.0` only for short pilots.
- See [Metrics and Monitoring → Privacy Considerations](#) for the complete rules and the dashboard layout these events feed.

---

## See Also

> Links are placeholders — update with real wiki URLs.

- **How To Use** — the methods used above → `[[How-To-Use]]`
- **Configuration** — every property referenced here → `[[Configuration]]`
- **Metrics and Monitoring** — event taxonomy and dashboards → `[[Metrics-and-Monitoring]]`
- **How It Works** — the pipeline behind each scenario → `[[How-It-Works]]`
- **FAQ: General** → `[[FAQ-General]]`
- **Home** → `[[Home]]`
