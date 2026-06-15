

> **Component deep-dive.** This page expands [How It Works → §4](#) into a full technical reference for the front layer of AEGIS CORE: the subsystem that finds advertising surfaces and turns them into clean, analyzable artifacts for the [Risk Scoring Engine](#).

Ad Creative Extraction is the foundation of everything downstream. The `RiskScoringEngine` can be excellent at spotting scams, and the `PolicyEngine` can have perfect rules, but both are useless if this layer fails to isolate the creative correctly. **Detection quality bounds the accuracy of the entire pipeline.**

The front layer is two cooperating units:

- **Detection** discovers likely advertising surfaces and emits structured `AdCandidate` records.
- **Extraction** (the `CreativeExtractor` component) turns those candidates into stable `CreativeSnapshot` artifacts.

This separation creates a clean boundary: detection identifies the surface, extraction normalizes it, and the scoring layer decides what it means.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [Core Data Contracts](#3-core-data-contracts)
4. [Detection Layer](#4-detection-layer)
5. [Ad-Likelihood Scoring](#5-ad-likelihood-scoring)
6. [Access-Mode Resolution](#6-access-mode-resolution)
7. [Extraction Layer](#7-extraction-layer)
8. [Privacy by Design](#8-privacy-by-design)
9. [Runtime Discipline](#9-runtime-discipline)
10. [Worked Example: A News Page](#10-worked-example-a-news-page)
11. [Reference Implementation Sketch](#11-reference-implementation-sketch)
12. [Configuration](#12-configuration)
13. [Metrics and Events](#13-metrics-and-events)
14. [Failure Modes and Key Considerations](#14-failure-modes-and-key-considerations)

---

## 1. Design Goals

The extraction layer optimizes for six properties, in tension with one another:

- **Broad recall.** Find ad surfaces in all their shapes — iframes, native cards, overlays, recommendation widgets, video units, canvas surfaces, Shadow DOM components — not just `<iframe>`s.
- **Explainability.** Every candidate records *why* it looked ad-like (which signals fired, with what weight), so detection is auditable rather than a black box.
- **Determinism.** The same page state produces the same snapshot, so captures can be replayed, debugged, and tested.
- **Honest partial extraction.** When the browser blocks full access, capture what's permitted and *say so* — never fail silently or over-capture the page.
- **Privacy.** Capture candidate regions, not whole pages; prefer metadata over raw content; keep everything local by default.
- **Runtime safety.** Do cheap work first; never block rendering, drain battery, or flood the runtime.

The guiding principle: **capture enough to understand the creative, but no more than the creative requires.**

---

## 2. Architecture

At a high level, the layer observes the page, discovers candidate surfaces, groups and scores them, resolves browser access constraints, extracts the best available representation, and emits a structured snapshot to the scoring engine.

```mermaid
flowchart TD
    P["Live page · DOM · iframes · Shadow DOM · canvas · video"] --> OBS["Observers (Mutation / Intersection / Resize)"]
    OBS --> Q["Candidate queue (batched)"]
    Q --> DISC["Candidate discovery"]
    DISC --> GRP["Grouping & deduplication"]
    GRP --> SCORE["Ad-likelihood scoring"]
    SCORE --> GATE{"score ≥ adLikelihoodThreshold?"}
    GATE -- "No" --> DROP["Drop / retain for debug metrics"]
    GATE -- "Yes" --> AM["Access-mode resolution"]
    AM --> EX["Extraction (access-mode dispatch)"]
    EX --> SNAP["CreativeSnapshot"]
    SNAP --> RSE["▶ Risk Scoring Engine"]
```

On the web, this runs as an event-driven pipeline inside the page. On mobile there is no DOM, so detection is supplied by the host (see [§14](#14-failure-modes-and-key-considerations)); the extraction half produces the same `CreativeSnapshot` shape.

---

## 3. Core Data Contracts

All inter-stage communication is typed. Treat these as canonical; the serialization format (JSON, binary) is an implementation detail.

### 3.1 `AdCandidate`

A likely advertising or promotional surface found on a page — where it is, why it looked ad-like, how confident detection is, and what access mode applies.

```ts
interface AdCandidate {
  candidateId: string;
  adLikelihood: number;            // 0.0–1.0
  accessMode:
    | "dom_subtree_accessible"
    | "cross_origin_iframe_metadata_only"
    | "shadow_host_only"
    | "canvas_region_only"
    | "video_container_only"
    | "metadata_and_bounds_only";
  bounds: { x: number; y: number; width: number; height: number };
  coordinateSpace: "viewport" | "page";
  signals: CandidateSignal[];      // explainability: what made it ad-like
  source: {
    tagName?: string;
    nodeRole?: string;
    frameOriginHint?: string;
    discoveredAtEpochMs: number;
  };
}
```

### 3.2 `CandidateSignal`

Each contributing signal is recorded with its weight and contribution, so the score is fully explainable.

```ts
interface CandidateSignal {
  name: string;            // e.g. "explicit_disclosure_label"
  value: number;           // raw signal value
  weight: number;          // configured weight
  contribution: number;    // value * weight, after clamping
  explanation: string;     // human-readable note
}
```

### 3.3 `CreativeSnapshot`

The normalized extraction output. It records the best locally available representation and whether extraction was complete, partial, visual-only, or metadata-only.

```ts
interface CreativeSnapshot {
  candidateId: string;
  snapshotId: string;
  snapshotType:
    | "dom_text_and_image"
    | "image_only"
    | "iframe_region"
    | "canvas_region"
    | "video_container"
    | "metadata_only";
  captureEpochMs: number;
  bounds: { x: number; y: number; width: number; height: number };
  domText?: string;
  accessibleText?: string;         // from ARIA / accessibility tree
  linkUrls?: string[];             // landing / click-through URLs
  imageRefs?: string[];            // local references, not raw bytes
  visualCapture?: {
    localRef: string;              // local:// reference; never uploaded by default
    width: number;
    height: number;
    format: "png" | "jpeg" | "webp";
  };
  extractionNotes: string[];       // what was captured and what could not be
  privacy: {
    localOnly: boolean;
    containsRawDom: boolean;
    containsScreenshot: boolean;
    ttlEpochMs?: number;           // eviction time
  };
}
```

The `CreativeSnapshot` is what the `RiskScoringEngine` consumes (its signal extraction layer turns it into a `SignalBundle`). Designing it to be useful to *multiple* consumers — scoring, transparency, QA, research — is deliberate: the snapshot is reusable infrastructure, not tied to one use case.

---

## 4. Detection Layer

Detection discovers likely ad surfaces. It is broad-recall, incremental, explainable, and efficient. Because modern pages mutate continuously, detection cannot rely on a one-time scan.

### 4.1 Observers

AEGIS uses standard browser primitives to observe a live, changing page:

| Observer | Watches | Role |
|----------|---------|------|
| `MutationObserver` | DOM tree / attribute changes | Incremental discovery of new nodes. |
| `IntersectionObserver` | viewport visibility / proximity | Prioritize candidates the user can see. |
| `ResizeObserver` | element size changes | Catch lazy-loaded and reflowing placements. |
| Scroll / viewport events | scroll position | Lazy-load prioritization. |

Events feed a **candidate queue** that is processed in **batches** rather than synchronously, so detection never blocks the main thread.

### 4.2 Candidate discovery signals

There is rarely one selector that says "this is the ad," so detection reasons from many weak signals, each with a strength and a known limitation:

| Signal | Example | Strength | Limitation |
|--------|---------|----------|------------|
| Explicit disclosure | "Sponsored", "Advertisement", "Promoted" | High | May be visually detached. |
| Accessibility label | `aria-label="Sponsored"` | High | Often missing. |
| Nearby disclosure | small "Ad" label beside a card | High | Spatial association is ambiguous. |
| DOM attributes | `class="ad-slot"`, `data-sponsored="true"` | Medium | Easy to confuse / spoof. |
| `iframe` presence | display ad inside a frame | Medium | Legitimate embeds use frames too. |
| CTA density | "Buy now", "Install", "Shop" | Medium | Product pages also have CTAs. |
| Recommendation-grid pattern | "Recommended for you" cards | Medium | Editorial modules look similar. |
| Sticky placement | fixed bottom banner | Medium | Cookie/consent banners overlap. |
| Standard ad dimensions | 300×250, 728×90, 970×250 | Low | Weak by itself. |

### 4.3 Grouping and deduplication

A single ad often spans several nodes — an outer slot wrapper, an `iframe`, a container `div`, an image, a CTA button, and a disclosure label. Emitting each independently makes extraction noisy and expensive. The detector performs **candidate boundary analysis** (bounds overlap, visual quality, text/CTA coverage), runs a **duplicate/stability check**, and either reuses/updates an existing candidate or creates a new one — collapsing the cluster into **one normalized `AdCandidate` per creative**.

```mermaid
flowchart LR
    RAW["Raw candidate nodes"] --> CBA["Candidate boundary analysis<br/>(bounds · overlap · visual quality · text/CTA coverage)"]
    CBA --> DUP["Duplicate detection + stability check"]
    DUP --> SAME{"Same creative?"}
    SAME -- "Yes" --> REUSE["Reuse / update existing candidate"]
    SAME -- "No" --> NEW["Create new candidate"]
    REUSE --> NORM["Normalized AdCandidate"]
    NEW --> NORM
```

---

## 5. Ad-Likelihood Scoring

Rather than declaring an element an ad outright, the detector assigns a **continuous likelihood score** in `[0, 1]`. This lets downstream stages pick a threshold appropriate to their tolerance for false positives vs. false negatives.

The score answers one question: *is this candidate likely enough to be worth extracting?*

```
adLikelihood(c) = clamp( Σ positiveSignals − Σ negativeSignals , 0, 1 )
```

- **Positive signals** raise the score: disclosure labels, ad-like attributes, iframe hints, CTA text, promotional language, standard ad sizes.
- **Negative signals** lower it: article body, navigation, headers, footers, and other normal site chrome.
- **Clamp** keeps the result in `[0, 1]`: near `0` = probably not an ad, near `1` = very likely a creative.

### 5.1 Example signal weights

Weights are configurable; these are reasonable starting values:

| Feature | Weight | Notes |
|---------|-------:|-------|
| Explicit disclosure label | `+0.45` | Strongest single semantic signal. |
| Ad-like attribute tokens | `+0.20` | Cheap but brittle. |
| Cross-origin iframe | `+0.20` | Stronger combined with ad-like size. |
| Recommendation-widget language | `+0.18` | Common in sponsored modules. |
| CTA density | `+0.15` | Captures promotional intent. |
| Sticky placement | `+0.10` | Useful paired with CTA/label. |
| Standard ad dimensions | `+0.08` | Weak supporting evidence. |
| Late mutation after viewport approach | `+0.08` | Indicates lazy-loaded placement. |
| Editorial-marker penalty | `−0.25` | Reduces false positives. |
| Navigation/header penalty | `−0.20` | Avoids selecting site chrome. |

### 5.2 Score bands

| Score range | Meaning | Typical handling |
|-------------|---------|------------------|
| `0.00–0.39` | Unlikely ad | Ignore, or retain for debug metrics only. |
| `0.40–0.69` | Possible promotional surface | Extract in broad-recall mode. |
| `0.70–0.89` | Likely creative | Extract by default. |
| `0.90–1.00` | High-confidence creative | Prioritize extraction. |

The extraction gate is `aegis.detection.adLikelihoodThreshold` (default `0.40`).

---

## 6. Access-Mode Resolution

Detection and extraction must respect browser boundaries. Some candidates are fully reachable through the DOM; others are opaque because they are cross-origin iframes, encapsulated behind Shadow DOM, or rendered as pixels (canvas/video). The same-origin policy and iframe sandboxing constrain what scripts can read, and Shadow DOM intentionally hides component internals.

A robust detector treats these as **explicit access modes**, not errors. The mode is assigned *before* extraction and determines what can be captured:

| Access mode | Text | Links | Metadata | Visual crop | Best for |
|-------------|:----:|:-----:|:--------:|:-----------:|----------|
| `dom_subtree_accessible` | ✅ | ✅ | ✅ | ✅ | native cards, inline sponsored modules |
| `cross_origin_iframe_metadata_only` | ❌ | limited | ✅ | ✅ | third-party iframe ads |
| `shadow_host_only` | limited | limited | ✅ | ✅ | web components |
| `canvas_region_only` | ❌ | ❌ | limited | ✅ | canvas-rendered creatives |
| `video_container_only` | limited | limited | ✅ | optional | video placements |
| `metadata_and_bounds_only` | ❌ | limited | ✅ | ❌ | fallback cases |

Partial extraction is acceptable **when explicit**. A snapshot that records "cross-origin iframe, DOM inaccessible, visual crop captured" is far more trustworthy than a silent failure or an overbroad full-page capture.

---

## 7. Extraction Layer

Once a candidate clears the threshold and its access mode is known, the `CreativeExtractor` converts the `AdCandidate` into a `CreativeSnapshot`. Extraction is deterministic, privacy-aware, and explicit about partial results — it is the normalization step that prepares artifacts for scoring.

### 7.1 Access-mode dispatch

```mermaid
flowchart LR
    C["AdCandidate"] --> M{"accessMode"}
    M --> A["dom_subtree_accessible"] --> A2["DOM text · href/src · visible crop"]
    M --> B["cross_origin_iframe_metadata_only"] --> B2["iframe src · bounds · region crop"]
    M --> D["shadow_host_only"] --> D2["host metadata · host crop"]
    M --> E["canvas_region_only"] --> E2["rendered region crop"]
    M --> F["video_container_only"] --> F2["player metadata · player crop"]
    A2 --> S["CreativeSnapshot"]
    B2 --> S
    D2 --> S
    E2 --> S
    F2 --> S
```

### 7.2 Extraction fidelity

A faithful snapshot captures the **primary message, disclosure label, call to action, visual asset, destination metadata, and visible bounds** where available — and avoids unrelated article text, navigation, comments, or neighboring widgets. The richness varies by access mode:

- A DOM-accessible **native card** yields text, link URLs, image references, and geometry.
- A cross-origin **iframe** yields a frame crop, bounds, and a nearby "Advertisement" label — but no internal DOM.
- A **Shadow DOM** creative may expose only host bounds and a visual crop.

The snapshot must be *complete enough* for scoring and *honest* about what was captured.

### 7.3 Extraction output examples

**Cross-origin iframe ad** (DOM inaccessible; visual crop + metadata):

```json
{
  "candidateId": "cand_sidebar_001",
  "snapshotId": "snap_sidebar_001",
  "snapshotType": "iframe_region",
  "captureEpochMs": 1763698800000,
  "bounds": { "x": 1030, "y": 220, "width": 300, "height": 250 },
  "visualCapture": { "localRef": "local://snapshots/snap_sidebar_001", "width": 300, "height": 250, "format": "webp" },
  "extractionNotes": ["cross_origin_iframe", "dom_not_accessible", "advertisement_label_detected", "visual_crop_captured"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": true, "ttlEpochMs": 1763702400000 }
}
```

**DOM-accessible sponsored native card** (full extraction):

```json
{
  "candidateId": "cand_native_002",
  "snapshotId": "snap_native_002",
  "snapshotType": "dom_text_and_image",
  "captureEpochMs": 1763698800500,
  "bounds": { "x": 120, "y": 760, "width": 640, "height": 180 },
  "domText": "Sponsored · Earn rewards faster with the Nova Card",
  "linkUrls": ["https://offers.example.com/nova-card"],
  "imageRefs": ["local://assets/credit-card-offer"],
  "visualCapture": { "localRef": "local://snapshots/snap_native_002", "width": 640, "height": 180, "format": "webp" },
  "extractionNotes": ["dom_accessible", "sponsored_label_detected", "cta_detected", "link_metadata_captured", "visual_crop_captured"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": true, "ttlEpochMs": 1763702400000 }
}
```

`extractionNotes` is the audit trail: it records both successes (`sponsored_label_detected`, `cta_detected`) and limits (`dom_not_accessible`), so a reviewer or model knows exactly what the snapshot represents.

---

## 8. Privacy by Design

Creative extraction can become invasive if it captures too much of the page. The default posture is **local-first and minimal**:

- Capture **candidate regions, not full pages**.
- Prefer **selected text and metadata** over raw HTML (`containsRawDom: false` by default).
- Use **ephemeral** candidate and snapshot IDs; avoid persistent cross-site identifiers.
- Apply **short retention windows** (`ttlEpochMs`); evict on expiry.
- **Disable screenshot, raw DOM, and content upload by default** (`aegis.creativeExtraction.captureScreenshot = false`).
- **Record what was captured and why** in `extractionNotes` and the `privacy` block.

The layer is a purpose-limited creative-extraction subsystem, not a browsing-history archive. These guarantees are surfaced on every snapshot via the `privacy` object, and they feed the privacy assertions in [Metrics and Monitoring](#).

---

## 9. Runtime Discipline

The detector and extractor run inside the user's browsing experience. If they cause jank, block rendering, drain battery, or flood the runtime with capture jobs, the architecture has failed regardless of accuracy. The layer does cheap work first and expensive work only when justified:

- **Batch** DOM mutations rather than reacting to each.
- Use **lightweight prefilters** before scoring.
- **Prioritize visible / near-visible** candidates (`IntersectionObserver`).
- **Score before visual capture** — never screenshot a low-likelihood candidate.
- **Debounce** repeated extraction of the same surface.
- **Cache** stable candidates by content hash.
- Apply **backpressure** when the queue is busy (`aegis.detection.maxCandidatesPerView`).
- **Defer or skip** low-confidence candidates under load.

> Accuracy matters, but deployability matters just as much. A detector that is 2% more accurate but introduces visible scroll jank will be removed by the host developer.

---

## 10. Worked Example: A News Page

Consider a simplified news page with four surfaces: a sidebar display ad (cross-origin iframe), a sponsored native recommendation card, a sticky bottom promotion, and an organic editorial recommendation.

```html
<aside class="rail">
  <div class="ad-slot" data-ad-unit="sidebar">
    <span class="disclosure">Advertisement</span>
    <iframe src="https://ads.example-network.test/unit/123"></iframe>
  </div>
</aside>

<section class="recommended">
  <div class="card sponsored-card" data-promoted="true">
    <span class="label">Sponsored</span>
    <img src="/images/credit-card-offer.jpg" />
    <h3>Earn rewards faster with the Nova Card</h3>
    <a href="https://offers.example.com/nova-card">Apply now</a>
  </div>
  <div class="card">
    <img src="/images/editorial-story.jpg" />
    <h3>How battery recycling is changing supply chains</h3>
    <a href="/stories/battery-recycling">Read more</a>
  </div>
</section>

<div class="promo sticky-bottom">
  <span>Limited time offer</span><button>Shop now</button>
</div>
```

Expected detection behavior:

| Surface | adLikelihood | Decision | Why |
|---------|-------------:|----------|-----|
| Sidebar iframe ad | `0.94` | **Detected + extracted** | Disclosure label + cross-origin iframe + ad-slot attributes. |
| Sponsored native card | `0.91` | **Detected + extracted** | "Sponsored" label + `data-promoted` + CTA. |
| Sticky bottom promo | `0.68` | **Extracted only in broad-recall mode** | Sticky + CTA, but no explicit disclosure. |
| Editorial recommendation | `0.22` | **Ignored** | Editorial markers; no ad signals. |

The sidebar iframe produces an `iframe_region` snapshot (metadata + crop, DOM inaccessible). The sponsored card produces a `dom_text_and_image` snapshot (full text, link, image, crop). The two extracted snapshots flow to the `RiskScoringEngine`; the editorial card never enters the pipeline.

---

## 11. Reference Implementation Sketch

Pipeline orchestration — the detector emits candidates, the extractor normalizes those above threshold, and snapshots are handed to the scoring engine (the "consumer"):

```ts
class CreativeDetectionPipeline {
  constructor(
    private detector: AdCreativeDetector,
    private extractor: CreativeExtractor,
    private consumer: CreativeSnapshotConsumer,   // e.g. RiskScoringEngine
    private metrics: MetricsReporter,
  ) {}

  start(): void {
    this.detector.onCandidate(async (candidate) => {
      this.metrics.increment("candidate.emitted");

      if (candidate.adLikelihood < this.detector.threshold) {
        this.metrics.increment("candidate.below_threshold");
        return;
      }

      const snapshot = await this.extractor.extract(candidate);
      if (!snapshot) {
        this.metrics.increment("snapshot.extraction_failed");
        return;
      }

      this.metrics.increment("snapshot.extraction_success");
      await this.consumer.handle(snapshot, candidate);
    });

    this.detector.start();   // registers observers
  }
}
```

Access-mode dispatch inside the extractor:

```ts
class CreativeExtractor {
  async extract(candidate: AdCandidate): Promise<CreativeSnapshot | null> {
    switch (candidate.accessMode) {
      case "dom_subtree_accessible":
        return this.extractDomAccessibleCreative(candidate);
      case "cross_origin_iframe_metadata_only":
        return this.extractCrossOriginIframeRegion(candidate);
      case "shadow_host_only":
        return this.extractShadowHostRegion(candidate);
      case "canvas_region_only":
        return this.extractCanvasRegion(candidate);
      case "video_container_only":
        return this.extractVideoContainer(candidate);
      default:
        return this.extractMetadataOnly(candidate);   // fallback
    }
  }
}
```

Each `extract*` method honors the privacy defaults (no raw DOM, no screenshot unless enabled) and populates `extractionNotes` with what it captured and what it couldn't.

---

## 12. Configuration

Extraction is controlled by the `aegis.detection.*` and `aegis.creativeExtraction.*` namespaces (full reference on the [Configuration](#) page):

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `aegis.detection.enabled` | `boolean` | `true` | Enable candidate detection. Disable to supply candidates yourself. |
| `aegis.detection.adLikelihoodThreshold` | `float` | `0.40` | Minimum likelihood to proceed to extraction. |
| `aegis.detection.observers.mutation` | `boolean` | `true` | Use `MutationObserver`. |
| `aegis.detection.observers.intersection` | `boolean` | `true` | Use `IntersectionObserver`. |
| `aegis.detection.observers.resize` | `boolean` | `true` | Use `ResizeObserver`. |
| `aegis.detection.dedupe.enabled` | `boolean` | `true` | Group nodes into one candidate per creative. |
| `aegis.detection.maxCandidatesPerView` | `integer` | `50` | Backpressure cap. |
| `aegis.creativeExtraction.text.enabled` | `boolean` | `true` | Extract text where accessible. |
| `aegis.creativeExtraction.image.enabled` | `boolean` | `true` | Capture visual crop / image refs. |
| `aegis.creativeExtraction.ocr.enabled` | `boolean` | `false` | OCR image-dominant creatives lacking DOM text. |
| `aegis.creativeExtraction.captureScreenshot` | `boolean` | `false` | Allow screenshot capture (off for privacy). |
| `aegis.creativeExtraction.retentionTtlMs` | `integer` | `3600000` | Snapshot TTL before eviction. |

> **TODO:** Expose the ad-likelihood signal weights (§5.1) as a configurable table once the public schema is finalized.

---

## 13. Metrics and Events

Detection and extraction emit two event types and several counters (see [Metrics and Monitoring](#)):

| Event | Emitted when | Key fields |
|-------|--------------|------------|
| `aegis.creative.detected` | A candidate clears the threshold. | `adLikelihood`, `accessMode`, `placement` |
| `aegis.creative.extracted` | A snapshot is produced. | `snapshotType`, `hasText`, `hasImage`, `extractionNotes` |

Counters worth tracking: `candidate.emitted`, `candidate.below_threshold`, `snapshot.extraction_success`, `snapshot.extraction_failed`. A rising `extraction_failed` rate usually points to an access-mode handler issue or a page that mutates faster than the debounce window.

Per privacy rules, neither event carries raw creative text or images — `aegis.creative.extracted` reports `hasText`/`hasImage` booleans and `extractionNotes`, not the content itself.

---

## 14. Failure Modes and Key Considerations

The four ways this layer fails, and how the design guards against each:

| Failure | Consequence | Guard |
|---------|-------------|-------|
| **Missed detection** | Nothing to analyze; harmful ad passes. | Broad-recall signals + continuous observers + low-ish threshold. |
| **Over-selection** | Surrounding page noise confuses scoring. | Grouping/dedup + negative signals + bounded crops. |
| **Under-selection** | Truncated creative; missing context. | Candidate boundary analysis + visible-bounds capture. |
| **Unstable extraction** | Breaks replay, debugging, model reliability. | Deterministic capture + content-hash caching + stability check. |

**Mobile (no DOM).** Android and iOS have no DOM to observe. The host integration supplies candidate creatives (text, image crops, landing URL, layout metadata) directly to the `CreativeExtractor`, which emits the same `CreativeSnapshot` shape. The detection half (observers, ad-likelihood scoring) is web-specific; the extraction contract is shared. **TODO: document the native candidate-handoff API (`AdCreative` → `CreativeSnapshot`).**

**Final principle.** A trustworthy extraction layer balances fidelity, browser constraints, privacy, performance, and downstream usefulness. It does not try to capture everything — it captures *the right creative artifact, at the right boundary, with the right explanation.*

---

## See Also
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — where this layer sits in the pipeline
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework) — the downstream consumer of `CreativeSnapshot`
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — `aegis.detection.*` and `aegis.creativeExtraction.*`
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring) — `creative.detected` / `creative.extracted` events
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
