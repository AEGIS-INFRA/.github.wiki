
> **Component deep-dive.** This page expands [How It Works](#) into a full technical reference for the `PolicyEngine`: the downstream layer of AEGIS CORE that consumes a [`RiskAssessment`](#) from the scoring engine and produces the **binding `Decision`** the host enforces.
>
> It is also the canonical **Policy & Decisions** reference. The threshold tables, action mappings, and override rules that other pages link to live here.

The `PolicyEngine` sits at the end of the pipeline:

```
RiskScoringEngine → RiskAssessment (scores · levels · recommendedAction · confidence)
        │
        ▼
PolicyEngine      → Decision (binding action + explanation)
        │
        ▼
EnforcementAdapter → applies the action to the rendered surface
```

The defining principle: **scoring measures risk; policy decides what to do about it.** The scoring engine's `recommendedAction` is advisory. The `PolicyEngine` turns it into a binding action after applying thresholds, allowlists, blocked categories, confidence gating, user and operator overrides, the protection-level ceiling, and remote enterprise policy. This separation means you can retune scoring without changing enforcement, and change enforcement (drop to `monitor` for a pilot, say) without re-validating the scorer.

---

## Table of Contents

Sections follow the resolution order in §4, so the page reads in the same sequence the engine executes.

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [The Decision Object](#3-the-decision-object)
4. [Decision Resolution Pipeline](#4-decision-resolution-pipeline)
5. [Hard Rules: Blocked Categories and Allowlists](#5-hard-rules-blocked-categories-and-allowlists)
6. [Thresholding and Action Mapping](#6-thresholding-and-action-mapping)
7. [Confidence Gating and Escalation](#7-confidence-gating-and-escalation)
8. [Bounded Overrides](#8-bounded-overrides)
9. [Protection-Level Ceiling](#9-protection-level-ceiling)
10. [Configuration Precedence and Remote Policy](#10-configuration-precedence-and-remote-policy)
11. [Explanation Composition](#11-explanation-composition)
12. [Worked Examples](#12-worked-examples)
13. [Engine Procedure](#13-engine-procedure)
14. [Configuration](#14-configuration)
15. [Metrics and Events](#15-metrics-and-events)
16. [Failure Modes](#16-failure-modes)
17. [Open Questions](#17-open-questions)

---

## 1. Design Goals

- **Deterministic.** Given the same assessment and effective configuration, the engine always produces the same decision. No hidden state.
- **Explainable.** Every decision carries a human-readable reason and the fields needed to audit *why*: `appliedThreshold`, `downgradedFrom`, `source`.
- **Policy-aware, not model-aware.** The engine reasons over scores, categories, levels, and confidence, never over model internals.
- **Precedence-driven.** Configuration resolves through a fixed layer order, so local choices never silently override organizational policy.
- **User and operator control.** Allowlists, sensitivity, and bounded overrides put the final say with the people affected, within safety limits.
- **Profile-aware.** The active [target profile](#) selects threshold sets and default behaviors; `child_safe` resolves uncertainty toward protection.

---

## 2. Architecture

A short, ordered pipeline of pure resolvers fed by the `ConfigurationProvider`.

```mermaid
flowchart TD
    RA["RiskAssessment (from RiskScoringEngine)"] --> EC["Effective Config Resolver<br/>(applies precedence)"]
    EC --> BC["Blocked-Category Check"]
    BC --> AL["Allowlist Check"]
    AL --> TR["Threshold Resolver → risk level"]
    TR --> AM["Action Mapper → recommended action"]
    AM --> CG["Confidence Gate"]
    CG --> OV["Override Resolver"]
    OV --> PC["Protection-Level Clamp"]
    PC --> EB["Explanation Composer"]
    EB --> D["Decision (binding)"]
    D --> EA["▶ EnforcementAdapter"]
    CP["ConfigurationProvider"] -. supplies .-> EC
```

| Sub-component | Responsibility |
|---------------|----------------|
| **Effective Config Resolver** | Merges configuration layers (built-in through remote enterprise) into the values used for this decision. |
| **Blocked-Category Check** | Forces `block` when a triggered category is in `blockedCategories`. |
| **Allowlist Check** | Short-circuits to `allow` for trusted sources, subject to enterprise rules. |
| **Threshold Resolver** | Maps score to a risk level using profile- and category-specific thresholds. |
| **Action Mapper** | Maps risk level to a recommended action (manifest map or profile default). |
| **Confidence Gate** | Downgrades low-confidence non-`allow` actions toward `escalate`. |
| **Override Resolver** | Applies bounded user and operator overrides. |
| **Protection-Level Clamp** | Caps the action at the ceiling; records `downgradedFrom`. |
| **Explanation Composer** | Builds the binding explanation from the scoring rationale plus the policy reason. |

---

## 3. The Decision Object

The binding output consumed by the `EnforcementAdapter` and returned from `evaluate()`.

```ts
interface Decision {
  action: "allow" | "label" | "blur" | "block" | "escalate" | "report";
  riskScore: number | null;          // null when no score was used: fallback, or allowlist short-circuit
  categories: string[];
  confidence: "low" | "medium" | "medium_high" | "high";
  explanation: string;               // safe to surface to users
  source: "rules" | "ai" | "allowlist" | "policy" | "fallback";
  appliedThreshold?: number;         // the threshold that decided the level, resolved by THIS engine
  downgradedFrom?: Action | null;    // action before the protection-level clamp
  alsoReport?: boolean;              // strict adds report alongside the visible action
  overrideApplied?: { type: "show_once" | "allowlist" | "sensitivity"; scope: string } | null;
  protectionLevel: ProtectionLevel;  // ceiling in effect
  targetProfile: TargetProfile;
  snapshotId: string;                // correlates with metrics/audit events
}
```

`downgradedFrom` is the key auditability field. It records what the action *would* have been before the protection-level clamp, which is the backbone of `monitor`-mode pilots and of decisions about graduating from `label` to `blur`.

`appliedThreshold` here is the threshold **this engine** resolved. It can legitimately differ from the `appliedThreshold` on the incoming `CategoryResult`; see §6.

---

## 4. Decision Resolution Pipeline

Resolution is a fixed, deterministic order. The first rule that produces a terminal action short-circuits the rest.

1. **Resolve effective config.** Merge the six configuration layers (§10). Remote enterprise policy wins.
2. **Blocked-category check.** If any category with `level ≠ none` is in the effective `blockedCategories`, the action is `block`. This runs **before** the allowlist so an org-blocked category cannot be allowlisted away.
3. **Allowlist check.** Otherwise, if the source domain is in the effective `allowedDomains`, the action is `allow` with `source: "allowlist"`, and resolution stops.
4. **Threshold resolution.** Map the per-category scores to risk levels using profile and category thresholds (§6).
5. **Action mapping.** Map the most severe risk level to a recommended action (§6.3).
6. **Confidence gate.** If confidence is below `minForAutoAction` and the action is non-`allow`, downgrade toward `escalate` (§7).
7. **Override resolution.** Apply bounded user and operator overrides (§8). Overrides cannot lift an enterprise-blocked or `critical` decision.
8. **Protection-level clamp.** Cap the action at the ceiling; set `downgradedFrom` if it changed (§9).
9. **Assemble and explain.** Compose the binding `Decision` and its explanation (§11).

> Step 2 gates on `level ≠ none`. A category that appears in the assessment at a score below its own `low` threshold has not triggered, and does not fire a hard block just by being present in the array.

> A `monitor` protection level still runs steps 1 through 8 in full. The clamp at step 8 forces the visible action to `allow` while preserving the computed action in `downgradedFrom`. Scoring and metrics are unaffected; only the visible action changes.

---

## 5. Hard Rules: Blocked Categories and Allowlists

Two hard rules, and their order matters.

- **`blockedCategories`**: categories always escalated to `block` regardless of score, for example `gambling` in a kids' app. Checked **first**, so an org-mandated block cannot be bypassed.
- **`allowedDomains`**: trusted sources that return `allow` without further evaluation. Checked **after** blocked categories.

Blocked-category before allowlist is what makes "an allowlist can't re-enable a category the organization has globally blocked" true. When an enterprise policy defines `blockedCategories`, the engine evaluates even allowlisted sources for those categories rather than short-circuiting.

```js
aegis.policy.allow("blog.example.com");     // trusted source → allow
aegis.policy.blockCategory("gambling");     // always block, any score
```

**What the allowlist actually skips.** At this layer the allowlist short-circuits *enforcement*, not classification: a `RiskAssessment` has already been produced by the time the PolicyEngine runs. An allowlist that avoids scoring work entirely would have to be checked before the scoring engine. See §17.

---

## 6. Thresholding and Action Mapping

### 6.1 Where thresholding happens

Thresholding runs **twice, deliberately**, and the two passes answer different questions.

| Pass | Owner | Config used | Result |
|------|-------|-------------|--------|
| First | `RiskScoringEngine` | Scoring-time configuration | `CategoryResult.level`, advisory |
| Second | `PolicyEngine` | **Effective** config after precedence merge, including runtime sensitivity and enterprise pins | The level the binding decision uses |

The scoring engine bands a score so its output is interpretable on its own. The policy engine re-bands because runtime sensitivity nudges and remote enterprise pins (§10) arrive *after* scoring and can move the boundaries. When they do, `Decision.appliedThreshold` differs from `CategoryResult.appliedThreshold`, and the `Decision` value is the binding one. That divergence is expected, not a defect, and is exactly what `appliedThreshold` exists to make auditable.

```
RESOLVE_LEVEL(score, category, profile) → level, appliedThreshold

    t ← effective threshold table for (category, profile) = { low, medium, high, critical }

    level ← critical  if score ≥ t.critical
            high      if score ≥ t.high
            medium    if score ≥ t.medium
            low       if score ≥ t.low
            none      otherwise

    return level, (t[level] if level ≠ none else 0)
```

### 6.2 Example threshold matrix

Per-category, per-profile thresholds; lower is stricter. Illustrative starting values, to be replaced with calibrated numbers.

| Category | Profile | low | medium | high | critical |
|----------|---------|----:|-------:|-----:|---------:|
| `adult_content` | `child_safe` | 0.05 | 0.10 | 0.15 | 0.40 |
| `adult_content` | `student` | 0.05 | 0.08 | 0.10 | 0.35 |
| `adult_content` | `general` | 0.25 | 0.45 | 0.55 | 0.80 |
| `scam` | `child_safe` | 0.15 | 0.25 | 0.35 | 0.55 |
| `scam` | `general` | 0.30 | 0.45 | 0.60 | 0.80 |
| `phishing` | _all_ | 0.20 | 0.35 | 0.50 | 0.70 |
| `gambling` | `child_safe` | 0.10 | 0.15 | 0.20 | 0.45 |
| `gambling` | `general` | 0.35 | 0.50 | 0.65 | 0.85 |

Categories in this table must exist in the [Home](#) roadmap. Malware is not currently scheduled and has no row.

### 6.3 Risk level to action

The mapping comes from the module's manifest `recommendedActions` where present, otherwise the profile default map:

| Risk level | `general` default | `child_safe` default |
|------------|-------------------|----------------------|
| `none` / `low` | `allow` | `allow` |
| `medium` | `label` | `blur` |
| `high` | `blur` | `block` |
| `critical` | `block` | `block` (plus `report`) |

When multiple categories trigger, the engine takes the **most severe** category's action, consistent with the max-anchored overall score. That recommended action then passes through the confidence gate, overrides, and the clamp before becoming binding.

### 6.4 Global fallback thresholds

`riskScoring.threshold.{label,blur,block}` (defaults `0.40 / 0.60 / 0.80`) is a baseline used only when no per-category threshold is configured for a triggered category. Per-category, per-profile thresholds override it. Whichever applied is recorded in `Decision.appliedThreshold`.

---

## 7. Confidence Gating and Escalation

A high score with `low` confidence is not the same as a high score with `high` confidence. The gate prevents the engine committing to a hard action on weak evidence.

```
CONFIDENCE_GATE(action, confidence, minForAutoAction) → action

    if action = allow                          → allow
    if rank(confidence) < rank(minForAutoAction) → escalate
    otherwise                                   → action unchanged
```

`escalate` routes the creative to a secondary review pass, a stricter re-scan, or a human queue. If no escalation route is configured, the `EnforcementAdapter` treats `escalate` like `blur`, so the user is still protected while review is pending. The scoring engine's optional `uncertainty` estimate feeds the same gate.

**This gate runs in both engines.** The scoring engine applies it to its advisory `recommendedAction`; the policy engine applies it to the binding action using effective config. Applying it twice is idempotent, since the second pass sees an action that is already `escalate` or already passed the bar. If the two engines are configured with different `minForAutoAction` values, the policy engine's value governs the binding outcome.

---

## 8. Bounded Overrides

Overrides let people adjust behavior without changing the profile. They resolve at the runtime-override layer, above app config and below remote enterprise policy, and are **bounded**: they cannot weaken safety-critical outcomes.

| Override | Effect | Bound |
|----------|--------|-------|
| `show_once` | A user dismisses a `blur` interstitial for this creative. | Cannot lift `block`, `critical`, or enterprise-blocked decisions. |
| `allowlist` | Operator marks a source trusted. | Ignored for enterprise-blocked categories (§5). |
| `sensitivity` | Global threshold nudge in `[-0.5, 0.5]`; negative is stricter. | Folded into thresholds before resolution. |

```js
// A user chose "show once" on a blurred ad.
aegis.policy.override({ snapshotId: decision.snapshotId, action: "allow", scope: "once" });
// Nudge stricter globally.
aegis.policy.setSensitivity(-0.1);
```

The applied override is recorded on the decision as `overrideApplied` for auditability, and surfaces in metrics as a precision signal: a high override-to-block ratio suggests over-blocking.

---

## 9. Protection-Level Ceiling

The protection level is the **enforcement ceiling**. It caps how far the engine will act, independent of the computed action, and is the last transform before assembly.

| Level | Ceiling | Effect on a computed `block` |
|-------|---------|------------------------------|
| `off` | none | AEGIS disabled upstream; the engine does not run. |
| `monitor` | `allow` | Becomes `allow`, with `downgradedFrom: "block"`. |
| `label` | `label` | Becomes `label`. |
| `blur` | `blur` | Becomes `blur`. |
| `block` | `block` | Unchanged. |
| `strict` | `block` plus `report` | Stays `block`, and `alsoReport` is set. |

```
CLAMP(action, level) → action, downgradedFrom, alsoReport

    visible ranking:  allow < label < blur < block

    escalate and report are routing outcomes, not visible enforcement.
    They are not ranked and pass through unchanged.

    monitor  → allow for visible actions; downgradedFrom = original
    label    → min(action, label)
    blur     → min(action, blur)
    block    → action unchanged
    strict   → action unchanged, alsoReport = true

    downgradedFrom is set whenever the visible action changed, else null
```

Two details worth stating because the earlier revision left them ambiguous. `strict` sets `alsoReport` on the `Decision` rather than replacing the action, so a strict deployment reports *and* blocks. And `escalate` under `monitor` is preserved rather than flattened to `allow`, which means a pilot still generates review traffic; see §17 if that is not what you want.

---

## 10. Configuration Precedence and Remote Policy

### 10.1 Layer order

Every value the engine uses (a threshold, a default action, an allowlist entry) resolves through a fixed layer order, lowest to highest priority:

```
built-in  <  environment  <  app-level  <  target profile  <  runtime overrides  <  remote enterprise policy
```

Worked resolution of the `adult_content` "high" threshold under `child_safe`:

| Layer | Sets | Running value |
|-------|------|--------------:|
| built-in | `0.15` | `0.15` |
| environment | not set | `0.15` |
| app-level | `0.20` | `0.20` |
| target profile (`child_safe`) | `0.15` | `0.15` |
| runtime overrides | sensitivity `-0.05` | `0.10` |
| remote enterprise policy | pins `0.10` | **`0.10`** |

App config raised the threshold and the profile pulled it back down. That is the layer order working as intended: a local relaxation cannot outrank the profile above it.

Profiles set many values at once. An explicit property at the same layer wins within that layer, but a higher layer still overrides both.

### 10.2 Remote enterprise policy

For managed deployments, a centrally managed policy sits at the **top** of the chain. It can pin thresholds, force `blockedCategories`, restrict overrides, and set the protection level, and none of it can be weakened locally. This is what lets a school district or enterprise guarantee a posture across a fleet:

- A student cannot `show_once` past a district-blocked category.
- A local allowlist entry cannot re-enable an org-blocked category.
- A local protection-level change cannot rise above, or if pinned differ from, the managed level.

Remote policy is fetched and cached. If it is unreachable, the engine uses the **last-known-good** policy rather than silently dropping enterprise controls.

---

## 11. Explanation Composition

Every binding decision carries a human-readable explanation, composed from the scoring rationale plus the policy reason:

- **Score-driven:** *"Promotional content contains high-risk reward scam language."* (from the scoring engine's Explanation Builder)
- **Policy-driven:** *"Category blocked by organization policy."* (blocked category), or *"Flagged for review (low confidence)."* (escalate)
- **Clamp note (internal):** when the protection level downgraded the action, `downgradedFrom` records it. The user-facing text reflects the *applied* action, not the would-be one.

The explanation is safe to surface in `label` and `blur` interstitials. It never includes raw creative content beyond what the snapshot already exposed.

---

## 12. Worked Examples

All under the §6.2 matrix.

**A. Scam card, `general` profile, `block` level.** Score `0.82` against a scam/general critical threshold of `0.80`, so the level is `critical`, not `high`. No blocked category or allowlist match, so resolution runs the full pipeline. The confidence gate passes on `high` confidence, no override applies, and the `block` ceiling permits the computed action. Binding action **`block`**, `appliedThreshold: 0.80`.

**B. Same card, `monitor` level (pilot).** Identical through step 7. The clamp forces the visible action to **`allow`** and records `downgradedFrom: "block"`. Metrics still count the would-be block.

**C. Suggestive ad, `general` profile, `label` level.** Score `0.74` sits above the `adult_content`/`general` high threshold of `0.55` and below critical `0.80`, so the level is `high` and the recommended action is `blur`. The `label` ceiling clamps it. Binding action **`label`**, `downgradedFrom: "blur"`.

**D. Gambling ad on a kids' app, `gambling` blocked.** The `gambling` category triggers at a level above `none` and appears in `blockedCategories`, so resolution stops at step 2 with **`block`** and `source: "policy"`. The score never matters here, and a user `show_once` is rejected as out of bounds.

**E. Low-confidence phishing.** Score `0.66` against a phishing high threshold of `0.50` and critical of `0.70` gives level `high`, recommending `blur`. Confidence is `low` and `minForAutoAction` is `medium`, so the gate at step 6 downgrades the action to **`escalate`** and the creative routes to review.

**F. Allowlisted publisher blog.** The source matches `allowedDomains` and no enterprise block applies to the triggered categories, so resolution stops at step 3 with **`allow`**, `source: "allowlist"`, `riskScore: null`. Scoring already ran; what the allowlist skipped is enforcement, not classification.

---

## 13. Engine Procedure

```
EVALUATE(assessment, context) → Decision

  1. cfg ← effective config for context          (precedence merge, §10)

  2. blocked ← first category in assessment where
                 level ≠ none and category ∈ cfg.blockedCategories
     if blocked:
        return DECISION(block, source: policy, reason: category_blocked,
                        alsoReport: cfg.protectionLevel = strict)

  3. if context.sourceDomain matches cfg.allowedDomains:
        return DECISION(allow, source: allowlist, riskScore: null)

  4. for each category: RESOLVE_LEVEL using cfg      (§6.1)
     top ← most severe result

  5. action ← ACTION_FOR(top.level, top.category, cfg)      (§6.3)

  6. action ← CONFIDENCE_GATE(action, assessment.confidence, cfg)   (§7)

  7. action ← APPLY_OVERRIDES(action, assessment, context, cfg)     (§8)

  8. action, downgradedFrom, alsoReport ← CLAMP(action, cfg.protectionLevel)  (§9)

  9. return DECISION(action, downgradedFrom, alsoReport,
                     appliedThreshold: top.appliedThreshold,
                     explanation: COMPOSE(assessment, cfg))         (§11)

  Purity: the same (assessment, context, config) always yields the same
  Decision. No I/O, no hidden state, nothing thrown to the caller.
```

Note step 2 reads `category`, matching the `CategoryResult` contract in Risk Scoring §3.4.

---

## 14. Configuration

Plain object under the `policy` namespace, alongside `detection`, `creativeExtraction`, and `riskScoring`. No `aegis.` prefix.

| Property | Type | Proposed | Description |
|----------|------|----------|-------------|
| `policy.targetProfile` | `enum` | `general` | Active target profile; selects threshold sets. |
| `policy.protectionLevel` | `enum` | `block` | Enforcement ceiling: `off`, `monitor`, `label`, `blur`, `block`, `strict`. |
| `policy.childSafeMode.enabled` | `boolean` | `false` | Forces strict thresholds and `block` fallbacks; implied by `child_safe`. |
| `policy.allowedDomains` | `string[]` | `[]` | Trusted sources, resolved to `allow`. |
| `policy.blockedCategories` | `string[]` | `[]` | Categories always blocked. |
| `policy.overrides.showOnce.enabled` | `boolean` | `true` | Allow bounded show-once overrides. |
| `policy.sensitivity` | `float` | `0.0` | Threshold nudge in `[-0.5, 0.5]`. |
| `riskScoring.threshold.{label,blur,block}` | `float` | `0.40 / 0.60 / 0.80` | Global baseline, used only where no per-category threshold exists (§6.4). |
| `riskScoring.confidence.minForAutoAction` | `enum` | `medium` | Below this, non-`allow` downgrades to `escalate`. |

```js
const config = {
  policy: {
    targetProfile: "child_safe",
    protectionLevel: "block",
    allowedDomains: ["blog.example.com"],
    blockedCategories: ["gambling"],
    sensitivity: 0.0,
  }
};
```

---

## 15. Metrics and Events

Decisions are delivered through a `PolicyEventListener` with an `onEvaluated` callback, matching the listener model used by the extraction and scoring layers. No event-name strings are emitted.

```ts
interface PolicyEventListener {
  onEvaluated(decision: Decision): void;
}
```

Payload fields that matter downstream:

```json
{
  "snapshotId": "snap_native_002",
  "action": "label",
  "appliedThreshold": 0.55,
  "protectionLevel": "label",
  "downgradedFrom": "blur",
  "source": "policy"
}
```

Metrics owned here: **actions applied versus downgraded** (via `downgradedFrom`, the heart of `monitor`-mode evaluation), **user overrides** and **false-positive reports** as the precision signal, **escalation volume**, and **report routing success**. A rising override-to-block ratio is the earliest sign of over-blocking. Events carry references and metadata only, never raw creative content.

---

## 16. Failure Modes

| Situation | Engine behavior |
|-----------|-----------------|
| Assessment arrives at reduced confidence | Confidence gate downgrades non-`allow` toward `escalate` rather than hard-acting. |
| No per-category threshold configured | Falls back to the global `riskScoring.threshold.*` baseline (§6.4). |
| Scoring returned a fallback with no usable score | Decision carries the SDK fallback action, `source: "fallback"`, `riskScore: null`, in the configured fallback direction. |
| Remote enterprise policy unreachable | Use last-known-good cached policy; never silently drop enterprise controls. |
| Allowlisted source, org-blocked category | Blocked category wins, since it is checked first; the allowlist is ignored for that category. |
| Override attempts to lift a `critical` or enterprise block | Override rejected; the decision stands. |

**Two invariants:** the engine is deterministic, so no decision depends on hidden state; and it never throws to the caller, so a malformed assessment yields a conservative decision under the active fallback policy rather than an exception.

The corollary for operators: tune *enforcement* here (protection level, thresholds, allowlists, overrides) and tune *detection* in the scoring layer. Keeping them separate is what makes a `block` to `monitor` rollback safe and instant.

---

## 17. Open Questions

| Question | Context | Decision needed |
|----------|---------|-----------------|
| **Where does the allowlist really sit?** | [Home](#) §6.1 says an allowlisted domain "skips classification entirely," which requires a check before the scoring engine. This page's allowlist runs after a `RiskAssessment` already exists, so it can only skip enforcement. | Either add a pre-scoring allowlist short-circuit and document both, or correct Home. The compute saving is the whole point of the earlier check. |
| **Double thresholding** | §6.1 documents two passes as deliberate, with the policy pass binding. It is coherent, but it is also duplicated logic in two components, and the second pass silently overrides a level the scoring engine already published. | Confirm the split. The alternative is for scoring to publish raw scores only and let policy own banding entirely. |
| **Confidence gate ownership** | Applied in Risk Scoring §7 and again here (§7). Idempotent, but the two can be configured with different `minForAutoAction`. | Pick one owner, or document that policy's value always governs. |
| **`escalate` under `monitor`** | Preserved rather than flattened, so an observe-only pilot still sends traffic to the review queue. | Decide whether `monitor` means "no visible action" or "no action at all." |
| **Canonical `HarmCategory` value** | This page uses `adult_content`. Home uses `adult`. Risk Scoring §15 and the Module Guide §16 both track this. | Publish one enum; the rename must land on all four pages at once. |
| **`aegis.policy.*` API surface** | `allow()`, `blockCategory()`, `override()`, `setSensitivity()` are assumed here. The documented SDK surface is `new Aegis({ apiKey })` and `aegis.start()`. Same gap as `aegis.modules.*` in the Module Guide. | Confirm whether policy mutation is a client method, a config-only concern, or a remote-policy operation. |
| **Escalation endpoint config** | §7 refers to a configured escalation route, but no key for it exists in §14. | Add `policy.escalate.endpoint` or equivalent, or state that routing is host-supplied. |

---

## See Also
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework): produces the `RiskAssessment` this engine consumes
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction): the front of the pipeline
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works): full pipeline overview
- [**How To Use**](https://github.com/AEGIS-INFRA/.github/wiki/How-To-Use): protection levels and overrides in code
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration): `policy.*` and `riskScoring.threshold.*`
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring): `onEvaluated` events and precision metrics
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
