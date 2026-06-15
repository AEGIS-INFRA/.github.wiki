

> **Component deep-dive.** This page expands [How It Works → §6](#) into a full technical reference for the `PolicyEngine` — the downstream layer of AEGIS CORE that consumes a [`RiskAssessment`](#) from the scoring engine and produces the **binding `Decision`** the host enforces.
>
> It is also the canonical **Policy & Decisions** reference: the threshold tables, action mappings, and override rules that other pages link to live here.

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

The defining principle: **scoring measures risk; policy decides what to do about it.** The scoring engine's `recommendedAction` is advisory. The `PolicyEngine` turns it into a binding action after applying thresholds, allowlists, blocked categories, confidence gating, user/operator overrides, the protection-level ceiling, and remote enterprise policy. This separation means you can retune scoring without changing enforcement, and change enforcement (e.g. drop to `monitor` for a pilot) without re-validating the scorer.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [The Decision Object](#3-the-decision-object)
4. [Decision Resolution Pipeline](#4-decision-resolution-pipeline)
5. [Context-Aware Thresholding](#5-context-aware-thresholding)
6. [Risk Level → Action Mapping](#6-risk-level--action-mapping)
7. [Protection-Level Ceiling](#7-protection-level-ceiling)
8. [Allowlists and Blocked Categories](#8-allowlists-and-blocked-categories)
9. [Confidence Gating and Escalation](#9-confidence-gating-and-escalation)
10. [User and Operator Overrides](#10-user-and-operator-overrides)
11. [Configuration Precedence](#11-configuration-precedence)
12. [Remote Enterprise Policy](#12-remote-enterprise-policy)
13. [Explanation Composition](#13-explanation-composition)
14. [Worked Examples](#14-worked-examples)
15. [Reference Implementation Sketch](#15-reference-implementation-sketch)
16. [Configuration](#16-configuration)
17. [Metrics and Events](#17-metrics-and-events)
18. [Failure Modes and Key Considerations](#18-failure-modes-and-key-considerations)

---

## 1. Design Goals

- **Deterministic.** Given the same assessment and effective configuration, the engine always produces the same decision. No hidden state.
- **Explainable.** Every decision carries a human-readable reason and the fields needed to audit *why* (`appliedThreshold`, `downgradedFrom`, `source`).
- **Policy-aware, not model-aware.** The engine reasons over scores, categories, levels, and confidence — never over model internals.
- **Precedence-driven.** Configuration resolves through a fixed layer order, so local choices never silently override organizational policy.
- **User and operator control.** Allowlists, sensitivity, and bounded overrides put the final say with the people affected — within safety limits.
- **Profile-aware.** The active [target profile](#) selects threshold sets and default behaviors; `child_safe` resolves uncertainty toward protection.

---

## 2. Architecture

The engine is a short, ordered pipeline of pure resolvers fed by the `ConfigurationProvider`.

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
| **Effective Config Resolver** | Merges configuration layers (built-in → … → remote enterprise) into the values used for this decision. |
| **Blocked-Category Check** | Forces `block` when a triggered category is in `blockedCategories`. |
| **Allowlist Check** | Short-circuits to `allow` for trusted sources (subject to enterprise rules). |
| **Threshold Resolver** | Maps fused/overall score to a risk level using profile- and category-specific thresholds. |
| **Action Mapper** | Maps risk level to a recommended action (manifest map or profile default). |
| **Confidence Gate** | Downgrades low-confidence non-`allow` actions toward `escalate`. |
| **Override Resolver** | Applies bounded user/operator overrides (show-once, sensitivity already folded in). |
| **Protection-Level Clamp** | Caps the action at the protection-level ceiling; records `downgradedFrom`. |
| **Explanation Composer** | Builds the binding explanation from the scoring rationale + policy reason. |

---

## 3. The Decision Object

The binding output consumed by the `EnforcementAdapter` and returned from `evaluate()`.

```ts
interface Decision {
  action: "allow" | "label" | "blur" | "block" | "escalate" | "report";
  riskScore: number | null;          // null only on a fallback decision
  categories: string[];
  confidence: "low" | "medium" | "medium_high" | "high";
  explanation: string;               // safe to surface to users
  source: "rules" | "ai" | "allowlist" | "policy" | "fallback";
  appliedThreshold?: number;         // the threshold that decided the level
  downgradedFrom?: Action | null;    // action before the protection-level clamp
  overrideApplied?: { type: "show_once" | "allowlist" | "sensitivity"; scope: string } | null;
  protectionLevel: ProtectionLevel;  // ceiling in effect
  targetProfile: TargetProfile;
  snapshotId: string;                // correlates with metrics/audit events
}
```

`downgradedFrom` is the key auditability field: it records what the action *would* have been before the protection-level clamp — the backbone of `monitor`-mode pilots and `label`→`blur` graduation decisions.

---

## 4. Decision Resolution Pipeline

Resolution is a fixed, deterministic order. The first rule that produces a terminal action short-circuits the rest.

1. **Resolve effective config.** Merge the six configuration layers (§11). Remote enterprise policy wins.
2. **Blocked-category check.** If any *triggered* category ∈ effective `blockedCategories` → `block` (plus `report` under `strict`). This runs **before** the allowlist so an org-blocked category cannot be allowlisted away.
3. **Allowlist check.** Else if the source domain ∈ effective `allowedDomains` → `allow` (`source: "allowlist"`), short-circuit.
4. **Threshold resolution.** Map the overall/per-category score to a risk level using profile + category thresholds (§5).
5. **Action mapping.** Map the risk level to a recommended action (§6).
6. **Confidence gate.** If `confidence < minForAutoAction` and the action is non-`allow` → downgrade toward `escalate` (§9).
7. **Override resolution.** Apply bounded user/operator overrides (§10). Overrides cannot lift an enterprise-blocked or `critical` decision.
8. **Protection-level clamp.** Cap the action at the ceiling; set `downgradedFrom` if changed (§7).
9. **Assemble + explain.** Compose the binding `Decision` and its explanation (§13).

> A `monitor` protection level still runs steps 1–8 fully — the clamp at step 8 forces the final action to `allow` while preserving the computed action in `downgradedFrom`. Scoring and metrics are unaffected; only the visible action changes.

---

## 5. Context-Aware Thresholding

Thresholds are **per-category and per-profile**, never global-only. The same fused score can land at different risk levels under different profiles.

```ts
function resolveLevel(score: number, category: HarmCategory, profile: TargetProfile): CategoryRiskResult {
  const t = config.getThresholds(category, profile);   // { low, medium, high, critical }
  let level: RiskLevel = "none";
  if      (score >= t.critical) level = "critical";
  else if (score >= t.high)     level = "high";
  else if (score >= t.medium)   level = "medium";
  else if (score >= t.low)      level = "low";
  return { category, score, level, appliedThreshold: t[level] ?? 0, profile };
}
```

### 5.1 Example threshold matrix

Per-category, per-profile thresholds (lower = stricter). Illustrative starting values — replace with calibrated numbers.

| Category | Profile | low | medium | high | critical |
|----------|---------|----:|-------:|-----:|---------:|
| `adult_content` | `child_safe` | 0.05 | 0.10 | 0.15 | 0.40 |
| `adult_content` | `student` | 0.05 | 0.08 | 0.10 | 0.35 |
| `adult_content` | `general` | 0.25 | 0.45 | 0.55 | 0.80 |
| `scam` | `child_safe` | 0.15 | 0.25 | 0.35 | 0.55 |
| `scam` | `general` | 0.30 | 0.45 | 0.60 | 0.80 |
| `malware` | _all_ | 0.20 | 0.35 | 0.50 | 0.70 |

### 5.2 Global vs. per-category thresholds

The simple global mapping (`aegis.risk.threshold.label/blur/block`, defaults `0.40 / 0.60 / 0.80`) provides a baseline score→action mapping when no per-category threshold is configured. Per-category, per-profile thresholds (set by the active profile or remote policy) **override** the global mapping. The effective threshold for a decision is recorded in `appliedThreshold`.

---

## 6. Risk Level → Action Mapping

Once a level is resolved, it maps to a recommended action. The mapping comes from the module's manifest `recommendedActions` where present, otherwise the profile default map:

| Risk level | `general` default | `child_safe` default |
|------------|-------------------|----------------------|
| `none` / `low` | `allow` | `allow` |
| `medium` | `label` | `blur` |
| `high` | `blur` | `block` |
| `critical` | `block` | `block` (+ `report`) |

When multiple categories trigger, the engine takes the **most severe** category's action as the recommended action (consistent with the max-anchored overall score). This recommended action then passes through the confidence gate, overrides, and the protection-level clamp before becoming binding.

---

## 7. Protection-Level Ceiling

The protection level is the **enforcement ceiling**: it caps how far the engine will act, independent of the computed action. The clamp is the last transform before assembly.

| Level | Ceiling | Effect on a computed `block` |
|-------|---------|------------------------------|
| `off` | — | AEGIS disabled upstream; everything `allow`. |
| `monitor` | `allow` | → `allow` (observe-only; `downgradedFrom: "block"`). |
| `label` | `label` | → `label`. |
| `blur` | `blur` | → `blur`. |
| `block` | `block` | → `block` (unchanged). |
| `strict` | `block` + `report` | → `block`, and adds `report`. |

```ts
const CEILING_RANK = { allow: 0, label: 1, blur: 2, block: 3 };   // escalate/report handled separately
function clamp(action: Action, level: ProtectionLevel): { action: Action; downgradedFrom: Action | null } {
  if (level === "off" || level === "monitor")
    return { action: "allow", downgradedFrom: action !== "allow" ? action : null };
  const ceiling = level === "strict" ? "block" : level;     // label|blur|block
  if (CEILING_RANK[action] > CEILING_RANK[ceiling])
    return { action: ceiling as Action, downgradedFrom: action };
  return { action, downgradedFrom: null };
}
```

`escalate` and `report` are orthogonal to the ceiling: `escalate` is preserved (it's a routing outcome, not a visible block), and `strict` adds `report` alongside the clamped visible action.

---

## 8. Allowlists and Blocked Categories

These are the two **hard** policy rules, and their order matters.

- **`blockedCategories`** — categories that are always escalated to `block` regardless of score (e.g. `malware`, `adult_content` for a kids' app). Checked **first**, so an org-mandated block cannot be bypassed.
- **`allowedDomains`** — trusted sources that bypass classification and return `allow`. Checked **after** blocked categories.

The precedence — blocked-category before allowlist — is what makes "an allowlist can't re-enable a category the organization has globally blocked" true. When an enterprise policy defines `blockedCategories`, the engine evaluates even allowlisted sources for those categories rather than short-circuiting.

```js
aegis.policy.allow("blog.example.com");        // trusted source → allow
aegis.policy.blockCategory("malware");          // always block, any score
```

---

## 9. Confidence Gating and Escalation

A high score with `low` confidence is not the same as a high score with `high` confidence. The confidence gate prevents the engine from committing to a hard action on a weak signal:

```ts
function applyConfidenceGate(action: Action, confidence: Confidence, cfg: Config): Action {
  if (action === "allow") return action;
  if (rank(confidence) < rank(cfg.risk.confidence.minForAutoAction)) {
    return "escalate";   // route to review instead of auto-blocking on weak evidence
  }
  return action;
}
```

`escalate` routes the creative to a secondary review pass, a stricter re-scan, or a human queue (via `aegis.enforcement.escalate.endpoint`). If no escalation route is configured, the `EnforcementAdapter` treats `escalate` like `blur` so the user is still protected while review is pending. The scoring engine's optional `uncertainty` estimate feeds the same gate.

---

## 10. User and Operator Overrides

Overrides let people adjust behavior without changing the profile. They resolve at the runtime-override layer (above app config, below remote enterprise policy) and are **bounded** — they cannot weaken safety-critical outcomes.

| Override | Effect | Bound |
|----------|--------|-------|
| `show_once` | A user dismisses a `blur` interstitial for this creative. | Cannot lift `block`, `critical`, or enterprise-blocked decisions. |
| `allowlist` | Operator marks a source trusted. | Ignored for enterprise-blocked categories (§8). |
| `sensitivity` | Global threshold nudge in `[-0.5, 0.5]` (negative = stricter). | Folded into thresholds before resolution. |

```js
// A user chose "show once" on a blurred ad.
aegis.policy.override({ snapshotId: decision.snapshotId, action: "allow", scope: "once" });
// Nudge stricter globally.
aegis.policy.setSensitivity(-0.1);
```

The applied override is recorded on the decision (`overrideApplied`) for auditability, and surfaces in metrics as a precision signal (a high override-to-block ratio suggests over-blocking).

---

## 11. Configuration Precedence

Every value the engine uses — a threshold, a default action, an allowlist entry — resolves through a fixed layer order, lowest to highest priority:

```
built-in  <  environment  <  app-level  <  target profile  <  runtime overrides  <  remote enterprise policy
```

**Worked resolution of `adult_content` "high" threshold under `child_safe`:**

- built-in `0.15` → environment `0.15` → app config `0.20` → `child_safe` profile lowers to `0.15` → runtime sensitivity `-0.05` shifts effective to `0.10` → remote enterprise pins `0.10` → **effective `0.10`**.

Profiles set many values at once; an explicit property at the same layer wins within that layer, but a higher layer still overrides both. See [Configuration → §2](#) for the full precedence model.

---

## 12. Remote Enterprise Policy

For managed/enterprise deployments, a centrally managed policy sits at the **top** of the precedence chain. It can pin thresholds, force `blockedCategories`, restrict overrides, and set the protection level — and none of it can be weakened locally. This is what lets a school district or enterprise guarantee a posture across a fleet:

- A student cannot `show_once` past a district-blocked category.
- A local allowlist entry cannot re-enable an org-blocked category.
- A local protection-level change cannot rise above (or, if pinned, differ from) the managed level.

Remote policy is fetched and cached; if it's unreachable, the engine uses the **last-known-good** policy (the `use_cached_policy` fallback strategy) rather than silently dropping enterprise controls.

---

## 13. Explanation Composition

Every binding decision carries a human-readable explanation, composed from the scoring rationale plus the policy reason:

- **Score-driven:** *"Promotional content contains high-risk reward scam language."* (from the scoring engine's Explanation Builder)
- **Policy-driven:** *"Category blocked by organization policy."* (blocked-category) or *"Flagged for review (low confidence)."* (escalate)
- **Clamp note (internal):** when the protection level downgraded the action, `downgradedFrom` records it; the user-facing text reflects the *applied* action, not the would-be one.

The explanation is safe to surface in `label`/`blur` interstitials. It never includes raw creative content beyond what the snapshot already exposed.

---

## 14. Worked Examples

**A. Scam card, `general`, `block` level.** Score `0.82`, `scam` high (≥ `0.60`), confidence `high`. No allowlist/blocked-category. Recommended `block` → confidence gate passes → no override → ceiling `block` permits → **`block`**.

**B. Same card, `monitor` level (pilot).** Steps identical through the clamp; ceiling forces **`allow`** with `downgradedFrom: "block"`. Metrics still record the would-be block.

**C. Suggestive ad, `general`, `label` level.** Score `0.74`, `adult_content` high. Recommended `blur` → ceiling `label` clamps to **`label`**, `downgradedFrom: "blur"`.

**D. Gambling ad on a kids' app, `malware`+`gambling` blocked.** `gambling` ∈ `blockedCategories` → **`block`** at step 2, score irrelevant, `source: "policy"`. A user `show_once` is rejected (bounded).

**E. Low-confidence phishing.** Score `0.66`, confidence `low`, `minForAutoAction: medium`. Recommended `blur` → confidence gate downgrades to **`escalate`** → routed to review.

**F. Allowlisted publisher blog.** Source ∈ `allowedDomains`, no enterprise block on the triggered category → **`allow`** at step 3, `source: "allowlist"`, classification skipped.

---

## 15. Reference Implementation Sketch

```ts
class PolicyEngine {
  evaluate(assessment: RiskAssessment, ctx: DecisionContext): Decision {
    const cfg = this.config.effective(ctx);            // 1 · precedence merge

    // 2 · blocked category (hard block, before allowlist)
    const blocked = assessment.categories.find(c => cfg.blockedCategories.includes(c.name));
    if (blocked) return this.assemble("block", assessment, cfg, { source: "policy", reason: "category_blocked", report: cfg.protectionLevel === "strict" });

    // 3 · allowlist (hard allow)
    if (cfg.allowedDomains.some(d => matches(ctx.sourceDomain, d)))
      return this.assemble("allow", assessment, cfg, { source: "allowlist" });

    // 4–5 · threshold → level → recommended action (most severe category)
    const top = mostSevere(assessment.categories, cfg);
    let action = this.actionFor(top.level, top.category, cfg);

    // 6 · confidence gate
    action = applyConfidenceGate(action, assessment.confidence, cfg);

    // 7 · bounded overrides
    action = this.applyOverrides(action, assessment, ctx, cfg);

    // 8 · protection-level clamp
    const { action: finalAction, downgradedFrom } = clamp(action, cfg.protectionLevel);

    // 9 · assemble + explain
    return this.assemble(finalAction, assessment, cfg, { downgradedFrom, appliedThreshold: top.appliedThreshold });
  }
}
```

The engine is pure: same `(assessment, ctx, config)` → same `Decision`. There is no I/O and nothing throws to the caller.

---

## 16. Configuration

Controlled by the `aegis.policy.*` namespace, with thresholds shared from `aegis.risk.*` (full reference on [Configuration](#)):

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `aegis.policy.profile` | `enum` | `general` | Active target profile; selects threshold sets. |
| `aegis.policy.protectionLevel` | `enum` | `block`* | Enforcement ceiling (`off`/`monitor`/`label`/`blur`/`block`/`strict`). |
| `aegis.policy.childSafeMode.enabled` | `boolean` | `false` | Forces strict thresholds + `block` fallbacks; implied by `child_safe`. |
| `aegis.policy.allowedDomains` | `string[]` | `[]` | Trusted sources → `allow`. |
| `aegis.policy.blockedCategories` | `string[]` | `[]` | Categories always `block`. |
| `aegis.policy.overrides.showOnce.enabled` | `boolean` | `true` | Allow bounded show-once overrides. |
| `aegis.policy.sensitivity` | `float` | `0.0` | Threshold nudge `[-0.5, 0.5]`. |
| `aegis.risk.threshold.{label,blur,block}` | `float` | `0.40/0.60/0.80` | Global score→action baseline (overridden by per-category thresholds). |
| `aegis.risk.confidence.minForAutoAction` | `enum` | `medium` | Below this, non-`allow` downgrades to `escalate`. |

\* Per the [How To Use](#) protection-level taxonomy, `block` is the typical production ceiling. **TODO: align the Configuration page's `protectionLevel` enum to `off/monitor/label/blur/block/strict`.**

---

## 17. Metrics and Events

The engine emits `aegis.policy.evaluated` per scan plus the corresponding `aegis.action.*` event (see [Metrics and Monitoring](#)):

```json
{
  "type": "aegis.policy.evaluated",
  "snapshotId": "snap_native_002",
  "action": "label",
  "appliedThreshold": 0.55,
  "protectionLevel": "label",
  "downgradedFrom": "blur",
  "source": "policy"
}
```

Key metrics owned here: **actions applied vs. downgraded** (via `downgradedFrom` — the heart of `monitor`-mode evaluation), **user overrides** and **false-positive reports** (the precision signal), **escalation volume**, and **report routing success**. A rising override-to-block ratio is the earliest sign of over-blocking. Events carry references and metadata only — never raw creative content.

---

## 18. Failure Modes and Key Considerations

| Situation | Engine behavior |
|-----------|-----------------|
| Assessment arrives at reduced confidence | Confidence gate downgrades non-`allow` toward `escalate` rather than hard-acting. |
| No per-category threshold configured | Falls back to the global `aegis.risk.threshold.*` mapping. |
| Scoring returned a fallback (no usable score) | Decision carries the SDK fallback action with `source: "fallback"`; policy applies the configured fallback direction (`fail_closed`/`fail_open`). |
| Remote enterprise policy unreachable | Use last-known-good cached policy; never silently drop enterprise controls. |
| Conflicting hard rules (allowlisted source + org-blocked category) | Blocked category wins (checked first); allowlist is ignored for that category. |
| Override attempts to lift a `critical`/enterprise block | Override rejected; decision stands. |

**Two invariants:** the engine is **deterministic** (no decision depends on hidden state), and it **never throws to the caller** (a malformed assessment yields a conservative decision under the active fallback policy, not an exception).

The corollary for operators: tune *enforcement* here (protection level, thresholds, allowlists, overrides) and tune *detection* in the scoring layer. Keeping them separate is what makes a `block`→`monitor` rollback safe and instantaneous.

---

## See Also
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework) — produces the `RiskAssessment` this engine consumes
- [**Ad Creative Extraction**](https://github.com/AEGIS-INFRA/.github/wiki/Ad-Creative-Extraction) — the front of the pipeline
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — full pipeline overview
- [**How To Use**](https://github.com/AEGIS-INFRA/.github/wiki/How-To-Use) — protection levels and overrides in code
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — `aegis.policy.*` and `aegis.risk.threshold.*`
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring) — `policy.evaluated` events and precision metrics
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
