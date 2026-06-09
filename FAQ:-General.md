
Straight answers about what AEGIS CORE is, what it does, and — just as importantly — what it doesn't. For implementation detail, see [How It Works](#), [Configuration](#), and [How To Use](#).

---

## Table of Contents

1. [What does AEGIS mean?](#1-what-does-aegis-mean)
2. [Is AEGIS an ad blocker?](#2-is-aegis-an-ad-blocker)
3. [What kinds of ads does AEGIS detect?](#3-what-kinds-of-ads-does-aegis-detect)
4. [Does AEGIS run locally?](#4-does-aegis-run-locally)
5. [Does AEGIS send browsing data to the cloud?](#5-does-aegis-send-browsing-data-to-the-cloud)
6. [What platforms are supported?](#6-what-platforms-are-supported)
7. [Can developers customize policies?](#7-can-developers-customize-policies)
8. [What happens when AEGIS is unsure?](#8-what-happens-when-aegis-is-unsure)
9. [What is a risk score?](#9-what-is-a-risk-score)
10. [What are protection levels?](#10-what-are-protection-levels)
11. [How does AEGIS reduce false positives?](#11-how-does-aegis-reduce-false-positives)
12. [Can users override decisions?](#12-can-users-override-decisions)
13. [How does child-safe mode work?](#13-how-does-child-safe-mode-work)
14. [What happens if the model fails to load?](#14-what-happens-if-the-model-fails-to-load)
15. [How is AEGIS different from browser extensions?](#15-how-is-aegis-different-from-browser-extensions)
16. [How is AEGIS different from traditional moderation APIs?](#16-how-is-aegis-different-from-traditional-moderation-apis)
17. [Is the core open source?](#17-is-the-core-open-source)
18. [What enterprise features are planned?](#18-what-enterprise-features-are-planned)
19. [Can AEGIS be used by schools?](#19-can-aegis-be-used-by-schools)
20. [Can AEGIS detect AI-generated scam ads?](#20-can-aegis-detect-ai-generated-scam-ads)

---

### 1. What does AEGIS mean?

AEGIS stands for **Ads Enforcement, Governance & Integrity System**. It's an open AI-safety layer for detecting and moderating harmful, deceptive, and illegal advertising across the web and mobile apps. **AEGIS CORE** specifically is the SDK and policy engine developers embed — the detection, scoring, and enforcement machinery — as opposed to the consumer-facing family-protection products built on top of it.

### 2. Is AEGIS an ad blocker?

No. An ad blocker hides ads indiscriminately, usually from a blocklist. AEGIS *evaluates* ad content and acts only on the harmful subset — scams, phishing, malware, and the like — while leaving legitimate advertising alone. For example, a normal retailer's promotion in a sidebar slot passes through as `allow`, while a "you've won a free phone" prize scam in that same slot scores high and gets blocked. The goal is safety, not ad suppression.

### 3. What kinds of ads does AEGIS detect?

AEGIS targets harmful and deceptive promotional content, including: scam investments and financial fraud, phishing, malware campaigns, adult or exploitative content, counterfeit-product promotions, fake health and "miracle cure" claims, and AI-generated deceptive ads designed to look legitimate. It does not try to flag ordinary, lawful advertising. Coverage depends on which category modules are enabled for the active profile, and it evolves as new modules are added — so treat the list as the current focus, not a fixed boundary.

### 4. Does AEGIS run locally?

Yes — AEGIS is **local-first by default**. Detection, extraction, and risk scoring run on the user's device using rule checks and on-device AI models. You don't need an account or API key to run AEGIS locally. Optional cloud features exist (see Q5), but they're off unless you turn them on.

### 5. Does AEGIS send browsing data to the cloud?

Not by default. With `localOnly` enabled (the default), no creative content or browsing data leaves the device. Cloud features — remote domain reputation and centralized monitoring — are strictly opt-in, require an API key, and even then transmit references and metadata, not raw page content or browsing history. Raw ad text, images, and screenshots are never sent unless you explicitly enable content inclusion *and* obtain user consent, which we recommend against for minors entirely. See [Metrics and Monitoring → Privacy](#) for the full rules.

### 6. What platforms are supported?

Web (JavaScript), Android, iOS, and browser environments. The same moderation engine and policy semantics apply everywhere, so a creative gets the same logical decision regardless of platform. On the web, AEGIS detects candidates from the live page; on mobile there's no DOM, so the host app hands candidate creatives to the SDK, which produces the same normalized snapshot.

### 7. Can developers customize policies?

Yes — extensively. You can set the target profile, protection level, per-category thresholds, allowlists, always-blocked categories, and even define a fully custom profile with its own module set and thresholds. For example:

```js
aegis.configureTargetProfile("custom", {
  modules: ["scam", "phishing", "malware"],
  thresholds: { label: 0.30, blur: 0.45, block: 0.60 }
});
```

Policy and scoring are deliberately separate, so you can change *what to do* about risk without retraining or touching *how risk is measured*.

### 8. What happens when AEGIS is unsure?

It says so rather than guessing. Every decision carries a confidence level (`low` → `high`). When a result is low-confidence and sits near a threshold, AEGIS can downgrade the action toward `escalate` — routing the creative to a secondary review pass or queue — instead of making a hard block/allow call it isn't confident in. You decide how uncertainty is handled via configuration; the honest default is to avoid overcommitting on weak signals.

### 9. What is a risk score?

A `riskScore` is a normalized number from `0.0` (safe) to `1.0` (high risk) for a creative. It's produced by fusing the outputs of rule-based and AI modules per harm category, then combining categories into one overall score (weighted toward the most severe category). Thresholds map the score to an action — for instance, `≥ 0.40` → `label`, `≥ 0.60` → `blur`, `≥ 0.80` → `block` by default. The score is a calibrated, relative signal to drive policy, not an absolute "this ad is X% evil" verdict.

### 10. What are protection levels?

A protection level is the **enforcement ceiling** — how far AEGIS will act, regardless of how high something scores. The levels are `off`, `monitor`, `label`, `blur`, `block`, and `strict`. `monitor` is especially useful: it scores everything and emits metrics but takes no visible action, so you can tune in production safely before enforcing. A common rollout is to ship at `monitor`, watch the decision distribution, then move to `block` once false positives look acceptable.

### 11. How does AEGIS reduce false positives?

Several ways, and none of them claim perfection. AEGIS combines multiple signal layers (rules, text and image classification, domain reputation, behavioral patterns) rather than trusting one brittle indicator; it uses continuous scores with tunable, per-category and per-profile thresholds; it supports allowlists for trusted sources; it gates aggressive actions on confidence; and `monitor` mode lets you calibrate before enforcing. Decisions come with explanations, and user overrides and false-positive reports feed back into tuning. That said, false positives can't be eliminated entirely — adversarial content and legitimate-but-aggressive ads can look similar — which is why overrides and tuning exist.

### 12. Can users override decisions?

Yes. Users can apply a "show once" override on a blurred interstitial, operators can allowlist trusted domains, and sensitivity can be nudged stricter or looser. Two caveats: a remote enterprise policy (if enabled) takes precedence, so an allowlist can't re-enable a category an organization has globally blocked; and under child-safe configurations, overrides may be intentionally restricted.

### 13. How does child-safe mode work?

The `child_safe` profile applies the strictest posture: lower risk thresholds, a broader set of harm categories, full-pipeline inference with no early exit, fail-closed fallbacks (when in doubt, block), and local-only metrics that carry no child-identifying information. It's designed so that uncertainty resolves toward protection rather than exposure. Importantly, it is a safety *layer*, not a guarantee — no content filter catches everything, and AEGIS is meant to complement, not replace, adult supervision and platform-level controls.

### 14. What happens if the model fails to load?

AEGIS degrades gracefully and never crashes the host. If a model can't load or initialize, the engine logs it, continues scoring with the remaining modules at reduced confidence, and — if it can't reach a usable decision — returns the configured fallback action and emits a `fallback.used` event. The fallback direction is yours to set: `child_safe` fails closed (`block`), while a low-risk general context might fail open (`allow`) or fall back to `label`. A scan that fell back is tagged `source: "fallback"` so you can spot it.

### 15. How is AEGIS different from browser extensions?

Browser extensions are installed by end users, run only in the browser, and typically rely on filter lists. AEGIS CORE is an SDK that *developers* embed across both web and mobile, evaluates content rather than matching blocklists, explains its decisions, and exposes configurable policy. (There is a separate consumer Family Protection browser extension in the AEGIS product family, but CORE itself is infrastructure for builders, not a user-installed add-on.)

### 16. How is AEGIS different from traditional moderation APIs?

Traditional moderation APIs are server-side: you send content to a cloud service, which means latency, a privacy cost, and coverage limited to one platform's ecosystem. AEGIS runs client-side and local-first, evaluates ads in real time at the point of rendering, works across the open web and third-party ad networks rather than a single walled garden, and is explainable and open-core. It also keeps a clean separation between scoring (measuring risk) and enforcement (acting on it), which most monolithic moderation services don't.

### 17. Is the core open source?

Yes — AEGIS follows an **open-core** model. The detection and policy engine is open source so its moderation logic can be publicly audited, trusted, and improved by the community. Commercial offerings (managed cloud, enterprise monitoring, premium family features) build on top of that open foundation rather than hiding it. *(Pre-release: repository URL and license are placeholders — `https://github.com/<org>/<aegis-core-repo>`. **TODO: confirm license and repo.**)*

### 18. What enterprise features are planned?

Planned commercial capabilities include managed cloud infrastructure, centralized monitoring dashboards and analytics, advanced threat intelligence, compliance tooling, remote/centralized policy management, and controlled hot-swapping of detection modules. These are roadmap items layered on the open core; specifics and availability may change before release.

### 19. Can AEGIS be used by schools?

Yes. The `student` and `child_safe` profiles suit educational settings, and local-first processing means student browsing data doesn't need to leave the device. It can flag or label suspicious content during research and block higher-risk material. One honest caveat: AEGIS is a safety layer focused on advertising, not a complete web-filtering or regulatory-compliance solution — schools should treat it as a complement to existing district filtering and supervision, not a replacement.

### 20. Can AEGIS detect AI-generated scam ads?

This is one of AEGIS's primary motivations, and yes — it's built to catch deceptive AI-generated creatives that look legitimate, by combining AI classification with domain-reputation and behavioral signals rather than relying on appearance alone. But this is an adversarial space: attackers adapt, and no detector identifies every AI-generated scam. AEGIS's advantage is that it evaluates content and updates faster than static blocklists, and its multi-signal approach is harder to fool than any single check — not that it's infallible. Expect strong coverage that improves over time, not a guarantee.

---

## See Also

> Links are placeholders — update with real wiki URLs.

- **Home** — product overview → `[[Home]]`
- **How It Works** — the pipeline behind these answers → `[[How-It-Works]]`
- **Configuration** — profiles, thresholds, protection levels → `[[Configuration]]`
- **How To Use** — code-first usage guide → `[[How-To-Use]]`
- **Metrics and Monitoring** — privacy and telemetry → `[[Metrics-and-Monitoring]]`
