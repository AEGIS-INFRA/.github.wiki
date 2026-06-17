
<img width="306" height="98" alt="image" src="https://github.com/user-attachments/assets/7d1e28ff-c2a7-4861-a7b1-ef28423af068" />


**Ads Enforcement, Governance & Integrity System** | ***Open AI Safety Infrastructure for the Internet***

AEGIS CORE is a privacy-first AI safety SDK and policy engine. It helps developers **detect, score, and moderate** harmful, deceptive, or illegal advertising content across websites, Android apps, iOS apps, and browser environments in real time, with explainable decisions, and with as much processing as possible kept on the user's device.

> AEGIS is **not** a traditional ad blocker. A blocker hides ads. AEGIS evaluates them, and acts only on the ones that are actually harmful, deceptive, illegal, scam, adult, malware, phishing, counterfeit, or misleading while leaving legitimate content untouched.

---

## Table of Contents

1. [What Is AEGIS?](#1-what-is-aegis)
2. [What Is AEGIS For?](#2-what-is-aegis-for)
3. [What Problem Does AEGIS Solve?](#3-what-problem-does-aegis-solve)
4. [What Harmful Ads Does AEGIS Target?](#4-what-harmful-ads-does-aegis-target)
5. [What Design Principles Underlie AEGIS?](#4-what-design-principles-underlie-aegis)
6. [How Does AEGIS Accomplish Its Goals?](#5-how-does-aegis-accomplish-its-goals)
7. [History / Motivation of AEGIS](#6-history--motivation-of-aegis)
8. [Learn More](#7-learn-more)

---

## 1. What Is AEGIS?

AEGIS CORE is the open-source detection and policy engine at the center of the AEGIS platform. You embed it directly into your application, and it inspects advertising and promotional content as that content is rendered or about to be rendered.

For each piece of content, AEGIS produces a **decision** drawn from a fixed, well defined set:

| Decision | Meaning |
|----------|---------|
| `allow` | Content is safe; render normally. |
| `label` | Content is rendered but annotated with a safety notice or explanation. |
| `blur` | Content is obscured behind an interstitial until the user opts in. |
| `block` | Content is prevented from rendering. |
| `escalate` | Content is uncertain; route to a secondary reviewer, queue, or stricter pass. |
| `report` | Content is logged/forwarded to a reporting sink for audit or threat intelligence. |

Every decision is accompanied by a **risk score**, a set of **reason codes**, and an optional **human-readable explanation**. Nothing is a black box: the host application and, ultimately, the user can always see *why* AEGIS acted.

AEGIS is designed to be **embedded, not hosted**. The default path runs analysis locally on the client device. Network calls to external services are optional and explicit, never silent.

---

## 2. What Is AEGIS For?

AEGIS exists so that the developers and operators of the open web not just the walled gardens can offer their users protection from harmful advertising.

Use AEGIS when you want to:

- **Protect your users in-app** from scam, phishing, malware, adult, counterfeit, or AI-generated deceptive ads served through third-party ad networks you don't fully control.
- **Apply consistent moderation policy** across web, Android, and iOS surfaces from a single configuration.
- **Give end users and parents control** over what is filtered and how aggressively, through protection levels and allowlists.
- **Maintain privacy** by keeping content analysis on-device wherever feasible, so sensitive browsing data does not leave the user's machine.
- **Stay auditable** by emitting structured metrics and audit events for every decision, suitable for compliance, debugging, and threat analysis.

Typical adopters include developer platforms and app companies that embed third-party ads, schools and educational tools that need safe browsing for students, family-protection products, and (over time) browser, telecom, and platform partners integrating AEGIS as a built-in safety layer.

AEGIS is **not** for: replacing your CMP/consent flow, performing general content moderation of user-generated posts, or acting as a complete parental-control suite on its own. It is a focused safety layer for *advertising and promotional content*.

---

## 3. What Problem Does AEGIS Solve?

Illegal, deceptive, and harmful online advertising is growing quickly across the web and the mobile ecosystem. The categories are familiar: exploitative or pornographic content, scam investments and financial fraud, phishing and malware campaigns, fake health and "miracle cure" products, counterfeit goods, and a rising tide of AI-generated ads engineered to look completely legitimate.

### The open-web safety gap

Large platforms moderate aggressively *inside their own ecosystems*. Meta moderates content on Meta. YouTube moderates content on YouTube. But the moment a user steps outside those gardens, that protection disappears. Harmful ads reach people through:

- Independent **websites**
- **Mobile apps** with embedded SDKs
- **Gaming apps** and reward/offer walls
- Third-party **embedded ad networks**
- **Sponsored search results** and native placements
- Other **third-party content systems** stitched into pages and screens at runtime

The result is a structural gap:

> **There is no universal, user-controlled AI safety layer for the open internet** that developers, platforms, and families can directly integrate and manage.

The groups most exposed to this gap are also the ones least able to defend themselves: children and young users, students and researchers, and everyday consumers along with the schools, families, and enterprises responsible for them.

Traditional ad blockers don't close this gap. They operate on coarse blocklists, hide content indiscriminately, offer little explanation, and adapt slowly to new threats. AEGIS targets the *harmful subset* of advertising with AI-powered risk analysis, explains its decisions, and updates faster than static lists can.

---

## 4. What Harmful Ads Does AEGIS Target?
 
AEGIS focuses on the *harmful subset* of advertising, not all ads. Coverage is delivered in **phases**, and each category is implemented as one or more registered detection modules (see Design Principles below), so new categories can be added without changing the pipeline.
 
### Category roadmap
 
**Phase 1 - launch categories**
 
- **Scam & phishing** reward/prize scams, fake giveaways, investment and financial fraud, and credential-harvesting phishing lures.
- **Adult & age-inappropriate content** sexual, suggestive, or otherwise age-inappropriate creatives, especially under child-safe and student profiles.
- **Gambling & gambling-style promotions** betting, casino, and "spin to win" reward-loop creatives.

**Phase 2 - expanded categories**
 
- **Counterfeit & fake products** counterfeit goods and deceptive product promotions.
- **Fake health & "miracle cure" products** unproven cures, miracle supplements, and unsupported health claims.
- **AI-generated & misleading creatives** synthetic or deepfake-style ads engineered to look legitimate, plus other deliberately deceptive claims.
> The phase split reflects rollout order, not a fixed boundary. Because detection is modular, further categories (e.g. malware / malvertising) can be added as registered modules over time, and the active set is governed per target profile.
 
### Modality roadmap
 
AEGIS analyzes creatives across modalities, rolled out in stages:
 
| Stage | Modalities | Status |
|-------|------------|--------|
| Initial | **Text** (headline, body, CTA, and OCR'd text) and **image / creative** analysis | Phase 1 |
| Later | **Video** placements (frame- and audio-derived signals) | Planned |
 
Landing-URL / domain reputation and behavioral signals (placement, timing, interaction patterns) complement text and image analysis across all phases. **Video moderation is planned once the text-and-image pipeline is established.**
 
---

## 5. What Design Principles Underlie AEGIS?

These principles are intended to be load-bearing they shape the API surface, the defaults, and what AEGIS will and won't do.

- **Privacy-first and local-first by default.** Content analysis runs on the client device whenever possible. Sensitive browsing data does not leave the device unless the integrator explicitly opts into a remote service.
- **Developer-controlled integration.** AEGIS does nothing on its own. The host application decides where it runs, what it inspects, which policies apply, and how decisions are enforced.
- **Explainable moderation decisions.** Every decision carries a score, reason codes, and an optional plain-language explanation. No silent blocking.
- **Policy-aware enforcement.** Detection and enforcement are separate concerns. AEGIS detects risk; configurable policy maps that risk to an action (`allow` / `label` / `blur` / `block` / `escalate` / `report`).
- **Modular, extensible detection.** Detection is not a single fixed model. The scoring engine is a module host: each harm category (scam, phishing, adult, malware, …) is covered by one or more registered **modules** rule-based, AI-based, or hybrid that can be added, versioned, swapped, or removed without changing the pipeline. Multiple modules can target the same category, and their results are fused into one score.
- **Cross-platform consistency.** The same moderation engine and the same policy semantics apply across Web, Android, and iOS, so behavior is predictable everywhere.
- **Graceful degradation and fallbacks.** If a model is unavailable, a timeout is hit, or an input can't be parsed, AEGIS falls back to a configurable safe-default behavior instead of failing open or hard-crashing the host.
- **Transparent open-core trust model.** The detection and policy engine is open source so that anyone can audit the moderation logic, contribute, and trust what it does.
- **Observability and operational control.** AEGIS emits metrics and audit events for every evaluation, giving operators visibility into volumes, decision distributions, latency, and error rates.
- **User and parent control.** Protection levels, allowlists, "show once" overrides, sensitivity settings, and child-safe modes put the final say in the hands of the people affected.

---

## 6. How Does AEGIS Accomplish Its Goals?

At a high level, AEGIS turns a piece of ad content into a decision through a fixed pipeline. Each stage is independently configurable, and any stage can short-circuit the rest (for example, an allowlisted domain skips classification entirely).

### 6.1 The evaluation flow

1. **SDK integration** The host app initializes AEGIS with a `targetProfile` (audience), a `protectionLevel`, and a policy configuration, then hands candidate ad content to the engine.
2. **Ad Creative Extraction** AEGIS gathers the signals it can from the content: text, image/creative data, the landing URL and its domain, and surrounding behavioral context (placement, timing, interaction patterns).
3. **Risk Scoring** Extracted signals are evaluated by a configurable set of registered **detection modules** one or more per harm category (e.g. `phishing`, `adult`, `scam_investment`, `counterfeit`, `ai_generated_deceptive`), each rule-based, AI-based, or hybrid. The engine runs the modules enabled for the active profile and **fuses** their results into a single normalized **risk score** (`0.0`–`1.0`) plus the category reason codes that triggered. New categories are added simply by registering a module the scoring pipeline itself doesn't change.
4. **Policy-Aware Engine** The score and reason codes are evaluated against the active policy and protection level to select and apply a decision: `allow`, `label`, `blur`, `block`, `escalate`, or `report`.
5. **Metrics and audit** The evaluation emits a structured event (score, decision, reason codes, latency inputs hashed/redacted as configured) to local logs and any configured sinks.
6. **Optional monitoring** If enabled, audit events flow to a centralized dashboard for cross-fleet analytics, alerting, and threat intelligence.

<img  height="700" alt="image" src="https://github.com/user-attachments/assets/86e118f1-7f66-482e-9784-c858f2c63a60" />


### 6.2 A minimal integration (Web / JavaScript)

> Package and method names below are **placeholders**. Replace them with the published names from the [API reference](#7-learn-more).

```js
// TODO: replace with the published package name, e.g. "@aegis/core"
import { Aegis } from "@aegis/core";

const aegis = new Aegis({
  targetProfile: "child_safe",      // see config table below
  protectionLevel: "strict",        // off | monitor | label | blur | block | strict
  localOnly: true,                  // keep analysis on-device
  fallback: "blur",                 // safe default if analysis can't complete
  onAudit: (event) => myLogger(event)
});

const result = await aegis.evaluate({
  text: ad.text,
  imageUrl: ad.imageUrl,
  landingUrl: ad.href,
  placement: "feed"
});

switch (result.action) {
  case "allow":  render(ad); break;
  case "label":  renderWithNotice(ad, result.explanation); break;
  case "blur":   renderBlurred(ad, result.explanation); break;
  case "block":  suppress(ad); break;
  case "escalate": queueForReview(ad, result); break;
  case "report": reportSink.send(result); break;
}

// result also includes: result.riskScore (0.0–1.0) and result.categories[]
```

### 6.3 Core configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `targetProfile` | enum | `general` | Audience context. One of `general`, `child_safe`, `student`, `enterprise`, `custom`. Influences which categories are treated as high-risk. |
| `protectionLevel` | enum | `block` | Aggressiveness of enforcement: `off`, `monitor`, `label`, `blur`, `block`, `strict`. |
| `localOnly` | boolean | `true` | When `true`, no content leaves the device; remote services are disabled. |
| `fallback` | enum | `label` | Action taken when analysis cannot complete (timeout, model error, unparseable input): `allow`, `label`, `blur`, `block`. |
| `policy` | object \| ref | built-in | Maps `riskScore` ranges and `reason_codes` to decisions. Inline object or a named policy reference. |
| `allowedDomains` | string[] | `[]` | Domains/sources always allowed; bypasses classification. |
| `timeoutMs` | number | `<default-ms>` | Max time for a single `evaluate()` before `fallback` applies. **TODO: confirm default.** |
| `onAudit` | function | none | Callback invoked with the structured audit event for each evaluation. |

### 6.4 Decision result shape

| Field | Type | Description |
|-------|------|-------------|
| `action` | enum | `allow` \| `label` \| `blur` \| `block` \| `escalate` \| `report`. |
| `riskScore` | number | Normalized risk, `0.0` (safe) to `1.0` (high risk). |
| `categories` | string[] | Category reason codes contributing to the score. |
| `explanation` | string | Human-readable rationale, suitable for showing to users. |
| `source` | enum | Which layer drove the decision: `rules`, `ai`, `allowlist`, `fallback`. |
| `latencyMs` | number | Wall-clock time spent in evaluation. |

> **TODO:** Exact field names, enum values, and the scoring-to-decision thresholds are subject to the published policy schema. See the Configuration Reference page (linked below) for authoritative definitions.

---

## 7. History / Motivation of AEGIS

AEGIS began from a simple observation: the most sophisticated ad-safety systems in the world are owned by the platforms that profit from advertising, and they protect only their own surfaces. Everyone else independent sites, small app developers, schools, and families was left to choose between heavy-handed ad blockers that hide everything, or no protection at all.

Several trends made a dedicated, open safety layer feel both necessary and finally possible:

- **AI-generated ads and deepfakes** have made deceptive creative cheap, fast, and convincing.
- **Scams and fraud** have grown more sophisticated and better targeted.
- **Concern for children's online safety** has risen sharply among parents, schools, and regulators.
- **The open web still lacks moderation** outside the walled gardens.
- **On-device AI inference** in modern browsers and mobile runtimes finally makes privacy-first, local-first classification practical.
- **Demand for transparent AI** and **regulatory focus on online safety and AI accountability** reward systems that can explain and audit their decisions.

The response was an **open-core** design. The detection and policy engine AEGIS CORE is open source, so that its moderation logic can be publicly audited and improved, and so that developers can trust what they embed. Commercial enterprise services (managed monitoring, analytics, compliance tooling) and consumer family-protection features build on top of that open foundation rather than hiding it.

The long-term vision is for AEGIS to become **the trusted safety infrastructure layer for the open internet**  the piece developers, platforms, schools, and families can rely on to protect users from harmful, deceptive, and illegal content, with transparency, privacy, and user control.

---

## 8. Learn More

- [**Getting Started**](https://github.com/AEGIS-INFRA/.github/wiki/Getting-Started) — install, initialize, and run your first evaluation
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — pipeline stages, components, and data flow
- [**Configuration Reference**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — full schema for profiles, protection levels, and policies
- [**How To Use**](https://github.com/AEGIS-INFRA/.github/wiki/How-To-Use) — code-first usage and platform examples (Web, Android, iOS)
- [**End-to-End Examples**](https://github.com/AEGIS-INFRA/.github/wiki/End-to-End-Examples) — complete real-world integration scenarios
- [**Policy & Decisions**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine) — how scores map to `allow`/`label`/`blur`/`block`/`escalate`/`report`
- [**Metrics & Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring) — event schema, sinks, dashboards, and privacy rules
- [**FAQ: General**](https://github.com/AEGIS-INFRA/.github/wiki/FAQ-General) — common questions and limitations

**Component deep-dives**

- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction) — detection, access modes, and the `CreativeSnapshot`
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework) — the module-host engine, fusion, and thresholding
- [**Policy-Aware Engine**](https://github.com/AEGIS-INFRA/.github/wiki/Policy-Aware-Engine) — binding decisions, thresholds, ceilings, and overrides
- [**Preparing and Registering a Module**](https://github.com/AEGIS-INFRA/.github/wiki/Preparing-and-Registering-a-Module) — build, package, and register a detection module

<!-- Not yet written — create these pages or remove the links:
- Privacy & Local-First Design → [[Privacy]]   (privacy is currently covered in Metrics-and-Monitoring §9)
- Contributing → [[Contributing]]
- Platform Guides (standalone) → [[Platform-Guides]]   (currently folded into How-To-Use)
-->

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- API documentation: `https://<docs-url>`  *(TODO)*
- Community / discussion: `<community-channel>`  *(TODO)*

---

*AEGIS CORE is open-source safety infrastructure. Contributions, audits, and issue reports are welcome.*
