<img width="306" height="98" alt="image" src="https://github.com/user-attachments/assets/7d1e28ff-c2a7-4861-a7b1-ef28423af068" />


**Ads Enforcement, Governance & Integrity System** | ***Open AI Safety Infrastructure for the Internet***

AEGIS CORE is a privacy-first AI safety SDK and policy engine. It helps developers **detect, score, and moderate** harmful, deceptive, or illegal advertising content across websites, Android apps, iOS apps, and browser environments in real time, with explainable decisions, and with as much processing as possible kept on the user's device.

Launch coverage targets scam and phishing, adult and age-inappropriate content, and gambling-style promotions, with counterfeit goods, fake health claims, and AI-generated deceptive creatives following in Phase 2. See the [threat model](#4-threat-model-and-roadmap) for the full roadmap and what is not yet covered.

> AEGIS evaluates Ads and acts only on the ones that are actually harmful, leaving legitimate content untouched.

---

## Table of Contents

1. [Overview](#1-overview)
2. [The Problem](#2-the-problem)
3. [Who It's For](#3-who-its-for)
4. [Threat Model and Roadmap](#4-threat-model-and-roadmap)
5. [Design Principles](#5-design-principles)
6. [Pipeline and Integration](#6-pipeline-and-integration)
7. [Motivation](#7-motivation)
8. [Targets](#8-targets)
9. [Learn More](#9-learn-more)

---

## 1. Overview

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

## 2. The Problem

Illegal, deceptive, and harmful online advertising is growing quickly across the web and the mobile ecosystem. The categories are familiar: exploitative or pornographic content, scam investments and financial fraud, phishing and malware campaigns, fake health and "miracle cure" products, counterfeit goods, gambling-style reward loops, and a rising tide of AI-generated ads engineered to look completely legitimate.

> This paragraph describes the threat landscape, not AEGIS coverage. For what AEGIS actually detects today and what is scheduled, see [§4](#4-threat-model-and-roadmap).

### The open-web safety gap

The most sophisticated ad-safety systems in the world are owned by the platforms that profit from advertising, and they protect only their own surfaces. Meta moderates content on Meta. YouTube moderates content on YouTube. The moment a user steps outside those gardens, that protection disappears. Harmful ads reach people through:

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

## 3. Who It's For

Use AEGIS when you want to:

- **Protect your users in-app** from scam, phishing, adult, gambling, counterfeit, or AI-generated deceptive ads served through third-party ad networks you don't fully control.
- **Apply consistent moderation policy** across web, Android, and iOS surfaces from a single configuration.
- **Give end users and parents control** over what is filtered and how aggressively, through protection levels and allowlists.
- **Maintain privacy** by keeping content analysis on-device wherever feasible, so sensitive browsing data does not leave the user's machine.
- **Stay auditable** by emitting structured metrics and audit events for every decision, suitable for compliance, debugging, and threat analysis.

Typical adopters include developer platforms and app companies that embed third-party ads, schools and educational tools that need safe browsing for students, family-protection products, and (over time) browser, telecom, and platform partners integrating AEGIS as a built-in safety layer.

AEGIS is **not** for: replacing your CMP/consent flow, performing general content moderation of user-generated posts, or acting as a complete parental-control suite on its own. It is a focused safety layer for *advertising and promotional content*.

### 3.1 Audience roadmap

Coverage is sequenced by who is least able to defend themselves, not by audience size.

| | Audience | Profiles |
|---|----------|----------|
| **First** | **Minors** | `child_safe`, `student` |
| Then | Everyone else, including older adults and workplace users | `general`, `enterprise` |

---

## 4. Threat Model and Roadmap

AEGIS focuses on the *harmful subset* of advertising, not all ads. Coverage is delivered in **phases**, and each category is implemented as one or more registered detection modules (see [§5](#5-design-principles)), so new categories can be added without changing the pipeline.

**This section is the authoritative statement of coverage.** Where other pages describe the threat landscape in general terms, the phase table below is what AEGIS actually detects.

### Category roadmap

**Phase 1 — launch categories**

- **Scam & phishing**  reward/prize scams, fake giveaways, investment and financial fraud, and credential-harvesting phishing lures.
- **Adult & age-inappropriate content**  sexual, suggestive, or otherwise age-inappropriate creatives, especially under child-safe and student profiles.
- **Gambling & gambling-style promotions**  betting, casino, and "spin to win" reward-loop creatives.

**Phase 2 — expanded categories**

- **Counterfeit & fake products**  counterfeit goods and deceptive product promotions.
- **Fake health & "miracle cure" products**  unproven cures, miracle supplements, and unsupported health claims.
- **AI-generated & misleading creatives**  synthetic or deepfake-style ads engineered to look legitimate, plus other deliberately deceptive claims.

**Not currently scheduled**

- **Malware & malvertising**  drive-by payloads, malicious redirect chains, and exploit-serving creatives. Detection of these requires signals AEGIS does not currently extract (script behavior, redirect-chain analysis), so it is not in Phase 1 or Phase 2. Integrators who need malvertising protection should pair AEGIS with a network-layer or endpoint solution.

<!-- Malware appeared in the page header and in §5's module examples in the previous revision, but was never scheduled in this roadmap. It has been moved here and stated as out of scope. If malware IS planned, move it back into a phase and restore the header mention  but the two must agree. -->

> The phase split reflects rollout order, not a fixed boundary. Because detection is modular, further categories can be added as registered modules over time, and the active set is governed per target profile.

### Modality roadmap

AEGIS analyzes creatives across modalities, rolled out in stages:

| Stage | Modalities | Status |
|-------|------------|--------|
| Initial | **Text** (headline, body, CTA, and OCR'd text) and **image / creative** analysis | Phase 1 |
| Later | **Video** placements (frame- and audio-derived signals) | Planned |

Landing-URL / domain reputation and behavioral signals (placement, timing, interaction patterns) complement text and image analysis across all phases. **Video moderation is planned once the text-and-image pipeline is established.**

---

## 5. Design Principles

These principles are intended to be load-bearing  they shape the API surface, the defaults, and what AEGIS will and won't do.

- **Privacy-first and local-first by default.** Content analysis runs on the client device whenever possible. Sensitive browsing data does not leave the device unless the integrator explicitly opts into a remote service.
- **Developer-controlled integration.** AEGIS does nothing on its own. The host application decides where it runs, what it inspects, which policies apply, and how decisions are enforced.
- **Explainable moderation decisions.** Every decision carries a score, reason codes, and an optional plain-language explanation. No silent blocking.
- **Policy-aware enforcement.** Detection and enforcement are separate concerns. AEGIS detects risk; configurable policy maps that risk to an action (`allow` / `label` / `blur` / `block` / `escalate` / `report`).
- **Modular, extensible detection.** Detection is not a single fixed model. The scoring engine is a module host: each harm category (scam, phishing, adult, gambling, …) is covered by one or more registered **modules**  rule-based, AI-based, or hybrid  that can be added, versioned, swapped, or removed without changing the pipeline. Multiple modules can target the same category, and their results are fused into one score.
- **Cross-platform consistency.** The same moderation engine and the same policy semantics apply across Web, Android, and iOS, so behavior is predictable everywhere.
- **Graceful degradation and fallbacks.** If a model is unavailable, a timeout is hit, or an input can't be parsed, AEGIS falls back to a configurable safe-default behavior instead of failing open or hard-crashing the host.
- **Transparent open-core trust model.** The detection and policy engine is open source so that anyone can audit the moderation logic, contribute, and trust what it does.
- **Observability and operational control.** AEGIS emits metrics and audit events for every evaluation, giving operators visibility into volumes, decision distributions, latency, and error rates.
- **User and parent control.** Protection levels, allowlists, "show once" overrides, sensitivity settings, and child-safe modes put the final say in the hands of the people affected.

---

## 6. Pipeline and Integration

At a high level, AEGIS turns a piece of ad content into a decision through a fixed pipeline. Each stage is independently configurable, and any stage can short-circuit the rest (for example, an allowlisted domain skips classification entirely).

### 6.1 The evaluation flow

1. **SDK integration**  The host app initializes AEGIS with a `targetProfile` (audience), a `protectionLevel`, and a policy configuration, then hands candidate ad content to the engine.
2. **Ad Creative Extraction**  AEGIS isolates the creative and gathers what it can: text, image/creative data, and the landing URL. Domain reputation and behavioral context (placement, timing, interaction patterns) are gathered alongside extraction rather than inside it. See the [Ad Creative Extraction](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction) deep-dive for the `CreativeSnapshot` contract.
3. **Risk Scoring**  Extracted signals are evaluated by a configurable set of registered **detection modules**  one or more per harm category (e.g. `phishing`, `adult`, `gambling`, `scam_investment`, `counterfeit`, `ai_generated_deceptive`), each rule-based, AI-based, or hybrid. The engine runs the modules enabled for the active profile and **fuses** their results into a single normalized **risk score** (`0.0`–`1.0`) plus the category reason codes that triggered. New categories are added simply by registering a module  the scoring pipeline itself doesn't change.
4. **Policy-Aware Engine**  The score and reason codes are evaluated against the active policy and protection level to select and apply a decision: `allow`, `label`, `blur`, `block`, `escalate`, or `report`.
5. **Metrics and audit**  The evaluation emits a structured event (score, decision, reason codes, latency  inputs hashed/redacted as configured) to local logs and any configured sinks.
6. **Optional monitoring**  If enabled, audit events flow to a centralized dashboard for cross-fleet analytics, alerting, and threat intelligence.

<img  height="700" alt="image" src="https://github.com/user-attachments/assets/86e118f1-7f66-482e-9784-c858f2c63a60" />


### 6.2 A minimal integration (Web / JavaScript)

Install, key, start : AEGIS attaches to the page and evaluates ad surfaces as they render.

```js
import Aegis from '@aegis/sdk';

const aegis = new Aegis({
  apiKey: 'aegis_dev_1234567890abcdef'
});

aegis.start();
```

### 6.3 Core configuration

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `targetProfile` | enum | `general` | Audience context. One of `general`, `child_safe`, `student`, `enterprise`, `custom`. Influences which categories are treated as high-risk. |
| `protectionLevel` | enum | `block` | Aggressiveness of enforcement: `off`, `monitor`, `label`, `blur`, `block`, `strict`. Acts as a **ceiling** on the decision the policy may apply. **TODO: define `strict`  it is the only level whose behavior is not described by its name.** |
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
| `source` | enum | Which layer drove the decision: `rules`, `ai`, `allowlist`, `fallback`. **TODO: §5 says modules may be hybrid; `source` has no `hybrid` value. Add one, or document how a hybrid module reports.** |
| `latencyMs` | number | Wall-clock time spent in evaluation. |

> **TODO:** Exact field names, enum values, and the scoring-to-decision thresholds are subject to the published policy schema. See the Configuration Reference page (linked below) for authoritative definitions.

---

## 7. Motivation

<!-- This section previously restated the open-web safety gap already argued in §2. That argument now lives in §2 only. What remains here is the part §2 doesn't cover: why now, and why open-core. -->

The gap described in [§2](#2-the-problem) has existed for years. Three things changed recently enough to make an open, embeddable safety layer both necessary and practical.

**The attack side got cheaper.** Generative models made deceptive creative fast and convincing to produce, so the volume of novel scam and deepfake-style advertising outpaced what blocklists  which are reactive by construction  can enumerate. A list-based defense loses to a generator.

**The defense side got local.** On-device AI inference in modern browsers and mobile runtimes is only recently good enough to classify text and images at ad-render latency without a server round trip. This is the technical precondition for the whole design: without it, a privacy-first safety layer would have to ship user browsing data to a backend, which is the thing it exists to avoid.

**The requirements side got formal.** Rising regulatory attention to online safety and AI accountability, along with sustained concern about children's safety from parents and schools, rewards systems that can explain and audit their decisions rather than silently filtering.

The response was an **open-core** design. The detection and policy engine AEGIS CORE is open source, so that its moderation logic can be publicly audited and improved, and so that developers can trust what they embed. Commercial enterprise services (managed monitoring, analytics, compliance tooling) and consumer family-protection features build on top of that open foundation rather than hiding it.

The long-term vision is for AEGIS to become the trusted safety infrastructure layer for the open internet  the piece developers, platforms, schools, and families can rely on to protect users from harmful, deceptive, and illegal content, with transparency, privacy, and user control.

<!-- TODO: this section has no project history in it, only rationale. If AEGIS has a real origin  a date, a first prototype, a specific incident or dataset that started it  add a short paragraph. That is the one thing a reader can't get from any other page. -->

---

## 8. Targets

- **Catch 90% of harmful ads** reaching the user, measured end to end against an independently labelled test set.
- **Leave legitimate advertising alone.** Under 0.5% of safe creatives affected by any enforcement action.
- **Stay invisible.** Under 300 ms added to first render, no user-perceptible jank.
- **Fit consumer hardware.** Under 30 MB of on-device models.
- **Never phone home by default.** Zero creative content or browsing history leaving the device under default configuration, verifiable by network inspection.
- **Explain every action.** 100% of non-`allow` decisions carry a human-readable reason.

## 9. Learn More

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

<!-- Uncomment once these exist:
- API documentation: `https://<docs-url>`
- Community / discussion: `<community-channel>`
-->

---

*AEGIS CORE is open-source safety infrastructure. Contributions, audits, and issue reports are welcome.*
