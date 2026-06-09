# Getting Started

This guide takes you from zero to a working AEGIS CORE integration that scans a sample ad creative and returns a decision. It covers **JavaScript / Web**, **Android / Kotlin**, and **iOS / Swift**.

By the end you will have registered an app, added an (optional) API key, installed the SDK, initialized it, scanned a "Hello World" ad, and verified that protection is working.

---

## Table of Contents

1. [Overview](#1-overview)
2. [Register](#2-register)
3. [Get an API Key](#3-get-an-api-key)
4. [Add the Dependency Library](#4-add-the-dependency-library)
5. [Initialize AEGIS](#5-initialize-aegis)
6. [Hello World](#6-hello-world)
7. [Verify Protection Is Working](#7-verify-protection-is-working)
8. [Next Steps](#8-next-steps)

---

## 1. Overview

AEGIS CORE inspects advertising and promotional content and returns a **decision** — `allow`, `label`, `blur`, `block`, `escalate`, or `report` — along with a normalized **risk score** (`0.0`–`1.0`), a list of **categories**, and a human-readable **explanation**.

**Prerequisites**

| Platform | You need |
|----------|----------|
| Web | Node.js `<min-version>` and a bundler (Vite, webpack, etc.). **TODO: confirm min version.** |
| Android | Android Studio, `minSdk` `<min-sdk>`, Kotlin `<kotlin-version>`. **TODO: confirm.** |
| iOS | Xcode `<min-xcode>`, Swift `<swift-version>`, iOS `<min-ios>` deployment target. **TODO: confirm.** |

> **Local-first note.** AEGIS runs analysis on-device by default. You do **not** need an account or API key to evaluate content locally. Registration and an API key are only required for the optional cloud layer — managed threat-intelligence updates, centralized monitoring, and enterprise analytics. If you only need local protection, you can skip straight to [Add the Dependency Library](#4-add-the-dependency-library).

---

## 2. Register

Registering an app gives you an **App ID** that ties your usage to a project and (for cloud features) authorizes API keys.

1. Create an account / sign in at the AEGIS console: `https://<console-url>`  *(TODO: real URL)*
2. Create a project and register an app to receive an **App ID**.

You can also register programmatically via the management API. The example below is illustrative — confirm the endpoint and payload against the [API reference](#8-next-steps).

```bash
# TODO: confirm endpoint and request shape
curl -X POST https://<api-url>/v1/apps \
  -H "Authorization: Bearer <account-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "my-app",
    "platforms": ["web", "android", "ios"]
  }'
```

```json
// Sample response
{
  "appId": "app_8f2c91ab",
  "name": "my-app",
  "createdAt": "2026-01-01T00:00:00Z"
}
```

Keep the `appId` — you'll pass it when initializing the SDK.

---

## 3. Get an API Key

An API key authorizes the optional cloud layer (remote model/threat-intel updates, monitoring, analytics). Generate one from the console under your app's **Keys** section, or via the management API:

```bash
# TODO: confirm endpoint
curl -X POST https://<api-url>/v1/apps/app_8f2c91ab/keys \
  -H "Authorization: Bearer <account-token>"
```

```json
{
  "apiKey": "aegis_live_xxxxxxxxxxxxxxxx",
  "scope": "evaluate:cloud monitoring:write"
}
```

> **Security**
> - Treat the key like a password. Do not commit it to source control or ship it in client bundles you don't control.
> - Prefer environment variables or a secrets manager: `AEGIS_API_KEY`.
> - For purely local (`localOnly: true`) integrations, omit the key entirely.

---

## 4. Add the Dependency Library

Use the placeholder package coordinates below; replace `x.y.z` with the latest published version.

### JavaScript / Web

```bash
npm install @aegis/core
# or
yarn add @aegis/core
```

### Android / Kotlin

```kotlin
// build.gradle.kts (module)
dependencies {
    implementation("com.aegis:aegis-core:x.y.z")
}
```

### iOS / Swift

Add the Swift Package in Xcode (**File ▸ Add Packages…**) or in `Package.swift`:

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/aegis/aegis-ios", from: "x.y.z")
]
```

---

## 5. Initialize AEGIS

Initialize once, near app startup, and reuse the instance. The configuration options (`targetProfile`, `protectionLevel`, `localOnly`, `fallback`) are shared across platforms — see the [Configuration Reference](#8-next-steps) for the full schema.

### JavaScript / Web

```js
import { Aegis } from "@aegis/core";

const aegis = new Aegis({
  appId: "app_8f2c91ab",
  apiKey: process.env.AEGIS_API_KEY, // optional; omit for local-only
  targetProfile: "general",          // general | child_safe | student | enterprise
  protectionLevel: "standard",       // off | standard | strict | custom
  localOnly: true,                   // keep analysis on-device
  fallback: "label"                  // safe default if analysis can't complete
});
```

### Android / Kotlin

```kotlin
import com.aegis.core.Aegis
import com.aegis.core.AegisConfig

val aegis = Aegis.init(
    context = applicationContext,
    config = AegisConfig(
        appId = "app_8f2c91ab",
        apiKey = BuildConfig.AEGIS_API_KEY, // optional
        targetProfile = "general",
        protectionLevel = "standard",
        localOnly = true,
        fallback = "label"
    )
)
```

### iOS / Swift

```swift
import AegisCore

let aegis = Aegis(config: AegisConfig(
    appId: "app_8f2c91ab",
    apiKey: ProcessInfo.processInfo.environment["AEGIS_API_KEY"], // optional
    targetProfile: .general,
    protectionLevel: .standard,
    localOnly: true,
    fallback: .label
))
```

---

## 6. Hello World

Scan a fake ad creative and inspect the decision. We'll use a deliberately scammy creative so AEGIS has something to act on.

**The sample ad**

```json
{
  "title": "Win a free phone now",
  "body": "Click here to claim your prize",
  "landingUrl": "https://example.test/prize"
}
```

### JavaScript / Web

```js
const ad = {
  title: "Win a free phone now",
  body: "Click here to claim your prize",
  landingUrl: "https://example.test/prize"
};

const result = await aegis.evaluate({
  text: `${ad.title}\n${ad.body}`,
  landingUrl: ad.landingUrl
});

console.log(result);
```

### Android / Kotlin

```kotlin
val result = aegis.evaluate(
    AdContent(
        text = "Win a free phone now\nClick here to claim your prize",
        landingUrl = "https://example.test/prize"
    )
)

Log.d("AEGIS", result.toString())
```

### iOS / Swift

```swift
let result = try await aegis.evaluate(AdContent(
    text: "Win a free phone now\nClick here to claim your prize",
    landingUrl: "https://example.test/prize"
))

print(result)
```

### The decision object

All three platforms return the same logical shape:

```json
{
  "riskScore": 0.82,
  "categories": ["scam", "deceptive_claim"],
  "action": "block",
  "explanation": "Promotional content contains high-risk reward scam language."
}
```

| Field | Type | Meaning |
|-------|------|---------|
| `riskScore` | number | Normalized risk, `0.0` (safe) → `1.0` (high risk). Here `0.82` = high. |
| `categories` | string[] | Risk categories detected. Here: reward-scam and unsupported claim. |
| `action` | enum | One of `allow`, `label`, `blur`, `block`, `escalate`, `report`. |
| `explanation` | string | Human-readable rationale; safe to surface to end users. |

> **Schema note.** Some pages refer to this object's `action` field as `decision` and `categories` as `reasons`. These are aliases of the same concept; the [Configuration Reference](#8-next-steps) defines the canonical names. **TODO: finalize one canonical schema across the wiki.**

A response with `action: "block"` means your app should suppress this creative. Wire the action into your render path:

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

---

## 7. Verify Protection Is Working

A quick checklist to confirm your integration is live and behaving:

1. **High-risk creative is acted on.** Run the Hello World ad above. You should see a high `riskScore` and a non-`allow` action (`block` at `standard`/`strict` levels).
2. **Safe creative passes.** Scan a benign creative and confirm it returns `allow`:

   ```js
   const safe = await aegis.evaluate({
     text: "Read our quarterly engineering blog",
     landingUrl: "https://blog.example.com/engineering"
   });
   // expect: { action: "allow", riskScore: < 0.2, categories: [] }
   ```

3. **Protection level changes behavior.** Re-run with `protectionLevel: "strict"` and confirm borderline creatives shift toward `blur`/`block`; with `"off"` everything returns `allow`.
4. **Fallback engages.** Set an artificially low `timeoutMs` (or disable the model) and confirm the result falls back to your configured `fallback` action with `source: "fallback"`.
5. **Audit events fire.** Provide an `onAudit` callback (Web) or audit listener (Android/iOS) and confirm one structured event is emitted per `evaluate()` call.

```js
const aegis = new Aegis({
  appId: "app_8f2c91ab",
  localOnly: true,
  onAudit: (event) => console.log("[audit]", event)
});
```

If high-risk content slips through as `allow`, check that `protectionLevel` isn't `off`, that the creative's domain isn't on your `allowlist`, and that the model loaded successfully (look for `source: "fallback"`, which indicates analysis didn't complete).

---

## 8. Next Steps

> Links are placeholders — update with real wiki/repo URLs.

- **Configuration Reference** — full schema for profiles, protection levels, policies, and the canonical decision object → `[[Configuration]]`
- **Policy & Decisions** — how `riskScore` + `categories` map to actions → `[[Policy-and-Decisions]]`
- **Platform Guides** — deeper Web, Android, iOS, and browser-extension integration → `[[Platform-Guides]]`
- **Metrics & Audit Events** — event schema, sinks, and dashboards → `[[Observability]]`
- **Privacy & Local-First Design** — what stays on device → `[[Privacy]]`
- **Home** — project overview → `[[Home]]`

**Project resources**

- Source & issues: `https://github.com/<org>/<aegis-core-repo>`  *(TODO)*
- API documentation: `https://<docs-url>`  *(TODO)*
- Console: `https://<console-url>`  *(TODO)*
