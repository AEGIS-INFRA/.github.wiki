
> **Component deep-dive.** This page is a full technical reference for the front layer of AEGIS CORE: the subsystem that finds advertising surfaces and turns them into clean, analyzable artifacts for the [Risk Scoring Engine](#).

Ad Creative Extraction is the foundation of everything downstream. The Risk Scoring system can be excellent at spotting scams, and Policy Engine applying perfect rules, but both are useless if this layer fails to isolate the creative correctly. **Detection quality bounds the accuracy of the entire pipeline.**

The has front layer is comprised of 2 units:

- **Detection** discovers likely advertising surfaces and emits structured `AdCandidate` records.
- **Extraction** (the `CreativeExtractor` component) turns those candidates into stable `CreativeSnapshot` artifacts.

This separation creates a clean boundary: detection identifies the surface, extraction normalizes it, and the scoring layer decides what it means.

---

## Table of Contents

1. [Design Goals](#1-design-goals)
2. [Architecture](#2-architecture)
3. [Core Data Contracts](#3-core-data-contracts)
4. [Detection and Scoring](#4-detection-and-scoring)
5. [Access-Mode Resolution](#5-access-mode-resolution)
6. [Extraction Layer](#6-extraction-layer)
7. [Privacy by Design](#7-privacy-by-design)
8. [Runtime Discipline](#8-runtime-discipline)
9. [Worked Example: A News Page](#9-worked-example-a-news-page)
10. [Implementation and Configuration](#10-implementation-and-configuration)
11. [Metrics and Events](#11-metrics-and-events)
12. [Failure Modes and Key Considerations](#12-failure-modes-and-key-considerations)
13. [Known Gaps](#13-known-gaps)

---

## 1. Design Goals

### 1.1 Properties

The extraction layer optimizes for six properties:

- **Broad recall.** Find ad surfaces in form of iframes, native cards, overlays, recommendation widgets, video units, canvas surfaces, Shadow DOM components, etc. 
- **Explainability.** Every candidate records *why* it looked ad-like (which signals fired, with what weight), so detection is auditable rather than a black box.
- **Determinism.** The same page state produces the same snapshot, so captures can be replayed, debugged, and tested.
- **Honest partial extraction.** When the browser blocks full access, capture what's permitted and *do not *  never fail silently or over-capture the page.
- **Privacy.** Capture candidate regions, not whole pages; prefer metadata over raw content where applicable; keep everything local by default.
- **Runtime safety.** Do cheap work first; never block rendering, drain battery, or flood the runtime.

The guiding principle: capture enough to understand the creative, but no more than the creative requires.

### 1.2 Evaluation Goals

| Goal | Target | Current |
|---|---|---|
| Detection recall | ≥ 95% | 93.96% |
| Detection precision | ≥ 93% | 92.71% |
| Creative-type coverage | 100% of catalogued types | 97 / 97 |
| Boundary accuracy | ≥ 0.90 IoU vs human-marked bounds | not yet measured |
| Capture determinism | ≥ 99% identical snapshots on repeat | not yet measured |
| Limitation honesty | 100% of partial captures record a limitation note | not yet measured |
| Main-thread block | ≤ 5 ms P90 per scan | not yet measured |
| Time to snapshot | ≤ 50 ms P90 | not yet measured |

---

## 2. Architecture

At a high level, the layer observes the page, discovers candidate nodes, **scores and gates each node**, groups the survivors into one candidate per creative, assigns an access mode, extracts the best available representation, and emits a structured snapshot to the scoring engine.

<img width="350"  alt="image" src="https://github.com/user-attachments/assets/a877c1ca-2840-4b09-b493-e23ad9dee802" />

---

## 3. Core Data Contracts

These are canonical typed inter-stage communication. concrete structures will be finalized during implementation.  

### 3.1 `AdCandidate`

A likely advertising or promotional surface found on a page where it is, why it looked ad-like, how confident detection is, and what access mode applies.

```ts
interface AdCandidate {
  candidateId: string;
  adLikelihood: number;          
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
    nodeRole?: string;             // declared; not currently populated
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
  visualCapture?: {                // only when captureScreenshot is enabled
    localRef: string;              // local:// reference; never uploaded by default
    width: number;
    height: number;
    format: "png" | "jpeg" | "webp";
  };
  extractionNotes: string[];       // limitation + provenance records
  privacy: {
    localOnly: boolean;
    containsRawDom: boolean;
    containsScreenshot: boolean;
    ttlEpochMs?: number;           // read by SnapshotStore; not currently written
  };
}
```

The `CreativeSnapshot` is the output that the `RiskScoringEngine` consumes.

---

## 4. Detection and Scoring

Detection discovers likely ad surfaces, scores them, and groups the survivors. It is broad-recall, incremental, explainable, and efficient. Because modern pages mutate continuously, detection cannot rely on a one-time scan.

### 4.1 Observers

Detection currently observes the page through a single primitive:

| Observer | Watches | Role | Status |
|----------|---------|------|--------|
| `MutationObserver` | DOM tree / attribute changes | Incremental discovery of new nodes. | **Implemented** |
| `IntersectionObserver` | viewport visibility / proximity | Prioritize visible candidates. | Not implemented |
| `ResizeObserver` | element size changes | Catch lazy-loaded and reflowing placements. | Not implemented |
| Scroll / viewport events | scroll position | Lazy-load prioritization. | Not implemented |

Mutation events feed a **candidate queue** that is processed in **batches** rather than synchronously, so detection never blocks the main thread.

### 4.2 Candidate discovery signals

There is rarely one selector that says "this is the ad," so detection reasons from many weak signals, each with a strength and a known limitation:

| Signal | Example | Strength | Limitation |
|--------|---------|----------|------------|
| Legal-grade disclosure | "Paid partnership", "Presented by", FTC affiliate wording | High | May be visually detached. |
| Weak disclosure label | "Sponsored", "Promoted", "Advertisement" | Medium-high | Also used editorially. |
| Accessibility label | `aria-label="Sponsored"` | High | Often missing. |
| Nearby disclosure | small "Ad" label beside a card | High | Spatial association is ambiguous. |
| Promotional language | offer/urgency/benefit copy | Medium-high | Overlaps commerce content. |
| DOM attributes | `class="ad-slot"`, `data-sponsored="true"` | Medium | Easy to confuse / spoof. |
| `iframe` presence | display ad inside a frame | Medium | Legitimate embeds use frames too. |
| CTA density | "Buy now", "Install", "Shop" | Medium | Product pages also have CTAs. |
| Recommendation-grid pattern | "Recommended for you" cards | Medium | Editorial modules look similar. |
| Sticky placement | fixed bottom banner | Medium | Cookie/consent banners overlap. |
| Standard ad dimensions | 300×250, 728×90, 970×250 | Low | Weak by itself. |

### 4.3 Tiered disclosure


| Tier | Signal name | Covers | Weight |
|------|-------------|--------|-------:|
| **Legal-grade** | `explicit_disclosure_label` | Regulator-driven wording: FTC affiliate disclosures, "Paid partnership", "Presented by", "Paid post" | `+0.45` |
| **Commercial-placement** | `weak_disclosure_label` | Platform/publisher conventions: "Sponsored", "Promoted", "Advertisement", "Partner content" | `+0.25` |

Why the split matters:

- **Legal-grade wording is near-conclusive.** It is written to satisfy a regulator, so it appears almost exclusively on genuine paid placements and can carry a high weight without inflating false positives.
- **Commercial-placement wording is common but ambiguous.** "Sponsored" appears on editorial partnerships, section headers, and unrelated UI. Weighted at legal-grade strength it produced false positives; weighted at zero, it lost a large tail of real creatives.
- **Two tiers let the threshold do the work.** A weak label alone (`0.25`) sits below the gate; a weak label plus CTA density or an ad-like attribute clears it.

Both tiers match against text sourced from `textContent`, `alt`, `title`, and the accessibility tree - see [12](#12-failure-modes-and-key-considerations) on why the text source matters more than the pattern.

### 4.4 Grouping and deduplication

A single ad often spans several nodes  an outer slot wrapper, an `iframe`, a container `div`, an image, a CTA button, and a disclosure label. Emitting each independently makes extraction noisy and expensive.

Grouping runs on **nodes that have already been scored and cleared the threshold**. The detector performs **candidate boundary analysis** (bounds overlap, visual quality, text/CTA coverage), runs a **duplicate/stability check** within `detection.dedupeWindowMs`, and either reuses/updates an existing candidate or creates a new one  collapsing the cluster into **one normalized `AdCandidate` per creative**.

<img width="8192" alt="image" src="https://github.com/user-attachments/assets/0aec0ed4-d696-4ee7-8d83-94cc590981b0" />


### 4.5 The scoring model

Rather than declaring an element an ad outright, the detector assigns a **continuous likelihood score** in `[0, 1]`. This lets downstream stages pick a threshold appropriate to their tolerance for false positives vs. false negatives.

The score answers one question: *is this candidate likely enough to be worth extracting?*

```
adLikelihood(c) = clamp( Σ positiveSignals − Σ negativeSignals , 0, 1 )
```

- **Positive signals** raise the score: disclosure labels (both tiers), ad-like attributes, iframe hints, CTA text, promotional language, standard ad sizes.
- **Negative signals** lower it: article body, navigation, headers, footers, and other normal site chrome.
- **Clamp** keeps the result in `[0, 1]`: near `0` = probably not an ad, near `1` = very likely a creative.

### 4.6 Signal registry

Twelve signals are registered (`signal-registry.ts`):

| Feature | Signal name | Weight | Notes |
|---------|-------------|-------:|-------|
| Legal-grade disclosure label | `explicit_disclosure_label` | `+0.45` | Strongest single semantic signal. |
| Weak disclosure label | `weak_disclosure_label` | `+0.25` | Commercial-placement wording — see §4.3. |
| Promotional language | `promotional_language` | `+0.25` | Offer/urgency/benefit copy. |
| Ad-like attribute tokens | `ad_attribute_tokens` | `+0.20` | Cheap but brittle. |
| Cross-origin iframe | `cross_origin_iframe` | `+0.20` | Stronger combined with ad-like size. |
| CTA density | `cta_density` | `+0.20` | Captures promotional intent. |
| Recommendation-widget language | `recommendation_language` | `+0.18` | Common in sponsored modules. |
| Sticky placement | `sticky_placement` | `+0.10` | Useful paired with CTA/label. **†** |
| Standard ad dimensions | `standard_ad_dimensions` | `+0.08` | Weak supporting evidence. **†** |
| Late mutation after viewport approach | `late_mutation` | `+0.08` | **Registered but never computed  see §13.** |
| Editorial-marker penalty | `editorial_marker` | `−0.25` | Reduces false positives. |
| Navigation/header penalty | `nav_chrome` | `−0.20` | Avoids selecting site chrome. |


### 4.7 Score bands

| Score range | Meaning | Typical handling |
|-------------|---------|------------------|
| `0.00–0.39` | Unlikely ad | Ignore, or retain for debug metrics only. |
| `0.40–0.69` | Possible promotional surface | Extract in broad-recall mode. |
| `0.70–0.89` | Likely creative | Extract by default. |
| `0.90–1.00` | High-confidence creative | Prioritize extraction. |

The extraction gate is `detection.adLikelihoodThreshold` (default `0.40`).

---

## 5. Access-Mode Resolution

Detection and extraction must respect browser boundaries. Some candidates are fully reachable through the DOM; others are opaque because they are cross-origin iframes, encapsulated behind Shadow DOM, or rendered as pixels (canvas/video). The same-origin policy and iframe sandboxing constrain what scripts can read, and Shadow DOM intentionally hides component internals.

A robust detector treats these as **explicit access modes**, not errors. The mode is assigned *before* extraction and determines what can be captured.

### 5.1 Capability matrix

| Access mode | Text | Links | Metadata | Visual crop | Best for |
|-------------|:----:|:-----:|:--------:|:-----------:|----------|
| `dom_subtree_accessible` | ✅ | ✅ | ✅ | permitted when enabled | native cards, inline sponsored modules |
| `cross_origin_iframe_metadata_only` | ❌ | limited | ✅ | ❌ | third-party iframe ads |
| `shadow_host_only` | limited | limited | ✅ | permitted when enabled | web components |
| `canvas_region_only` | ❌ | ❌ | limited | permitted when enabled | canvas-rendered creatives |
| `video_container_only` | limited | limited | ✅ | permitted when enabled | video placements |
| `metadata_and_bounds_only` | ❌ | limited | ✅ | ❌ | fallback cases |

**"Permitted when enabled" means off by default.** `creativeExtraction.captureScreenshot` is `false, `RegionCaptureService` blocks cross-origin capture  so `cross_origin_iframe_metadata_only` can never yield a crop.

### 5.2 Assigning the access mode

`resolveAccessMode()` is the single assignment point. Every candidate passes
through it exactly once, before extraction, and leaves with exactly one mode.

Checks run in order of specificity, most constrained first:

| Order | Condition | Mode |
|---|---|---|
| 1 | Frame whose origin differs from the host document | `cross_origin_iframe_metadata_only` |
| 2 | `source.nodeRole` identifies a shadow host | `shadow_host_only` |
| 3 | Candidate resolves to a `<canvas>` | `canvas_region_only` |
| 4 | Candidate resolves to a video player container | `video_container_only` |
| 5 | Subtree is readable from the host document | `dom_subtree_accessible` |
| 6 | None of the above | `metadata_and_bounds_only` |

Order matters because the conditions overlap. A cross-origin iframe inside a
shadow host is reachable by neither path, and checking origin first means the
stricter limit wins rather than whichever check happened to run.

The fallback at step 6 is what makes the rest of the page's honesty claim true.
A candidate that cannot be classified gets the mode that promises least, so an
unrecognized surface yields bounds and metadata rather than a DOM extraction
that quietly returns nothing. Detection never assigns a richer mode than it can
verify.


---

## 6. Extraction Layer

Once a candidate clears the threshold and its access mode is assigned, the `CreativeExtractor` converts the `AdCandidate` into a `CreativeSnapshot`. Extraction is deterministic, privacy-aware, and explicit about partial results  it is the normalization step that prepares artifacts for scoring.

### 6.1 Access-mode dispatch
<img width="900" alt="image" src="https://github.com/user-attachments/assets/fe86ba2e-f1be-4c37-a9fc-9a4d0d5840b2" />



### 6.2 Extraction Accuracy

An accurate snapshot captures the **primary message, disclosure label, call to action, destination metadata, and visible bounds** where available  and avoids unrelated article text, navigation, comments, or neighboring widgets. Visual assets are captured only where `creativeExtraction.captureScreenshot` is enabled and the region is same-origin. The richness varies by access mode:

- A DOM-accessible **native card** yields text, link URLs, image references, and geometry.
- A cross-origin **iframe** yields the frame `src`, bounds, and a nearby disclosure label detected on the host page  but no internal DOM and no crop.
- A **Shadow DOM** creative would expose only host bounds and metadata (not currently reachable — see §5.2).

The snapshot must be *complete enough* for scoring and *accurate* about what was captured.

### 6.3 Frame-aware extraction

Not every frame is opaque. Where the same-origin policy permits, the extractor reads frame content directly:

- **`srcdoc` frames**  content is inline in the parent document and always readable.
- **Same-origin frames**  the child document is traversed and its text folded into `domText`.
- **Cross-origin frames**  `src` and bounds only.

Successful frame reads are recorded with the `frame_content_read` note, which is the extractor's source marker for "text in this snapshot came from inside a frame, not the host document." Consumers that need to reason about frame boundaries (e.g. attributing a disclosure to the right document) should key on it.

### 6.4 `extractionNotes` semantics

Two fields record what happened during a scan, and they answer different questions.

| Field | Lives on | Answers |
|---|---|---|
| `signals` | `AdCandidate` | Why did we think this was an ad? |
| `extractionNotes` | `CreativeSnapshot` | What could the extractor not get, and where did the content come from? |

Positive findings belong in `signals`. A disclosure label or a CTA is evidence that the surface is an ad, which is a detection question, and it is already scored and weighted there.

`extractionNotes` records limitations and provenance, because those are the only things a reader cannot infer from the snapshot itself. A populated `domText` already proves text was extracted. An empty `domText` proves nothing: the creative may have had no text, or the extractor may have been locked out. Only a note separates the two.

Notes fall into two kinds:

- **Limitations.** What the access mode or runtime prevented, one note per distinct limit.
- **Source.** Where the captured content came from, when that is not obvious from the snapshot, for example text read from inside a frame rather than the host document.


### 6.5 Extraction output examples

Both examples reflect **default configuration**: no capture library, `captureScreenshot: false`, no cross-origin capture.

**Cross-origin iframe ad** (DOM inaccessible; metadata and bounds only):

```json
{
  "candidateId": "cand_sidebar_001",
  "snapshotId": "snap_sidebar_001",
  "snapshotType": "iframe_region",
  "captureEpochMs": 1763698800000,
  "bounds": { "x": 1030, "y": 220, "width": 300, "height": 250 },
  "extractionNotes": ["<cross-origin limitation note>", "<dom-inaccessible note>"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": false }
}
```

**DOM-accessible sponsored native card** (text, links, image refs; no crop):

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
  "extractionNotes": ["capture_success"],
  "privacy": { "localOnly": true, "containsRawDom": false, "containsScreenshot": false }
}
```

---

## 7. Privacy by Design

Creative extraction can become invasive if it captures too much of the page. The default posture is **local-first and minimal**:

- Capture **candidate regions, not full pages**.
- Prefer **selected text and metadata** over raw HTML (`containsRawDom: false` by default).
- Use **ephemeral** candidate and snapshot IDs; avoid persistent cross-site identifiers.
- **Disable screenshot, raw DOM, and content upload by default** (`creativeExtraction.captureScreenshot = false`; the default build ships no capture library at all).
- **Record limitations and source** in `extractionNotes` and the `privacy` block.

The layer is a purpose-limited creative-extraction subsystem, not a browsing-history archive. These guarantees are surfaced on every snapshot via the `privacy` object, and they feed the privacy assertions in [Metrics and Monitoring](#).

---

## 8. Runtime Discipline

The detector and extractor run inside the user's browsing experience. If they cause jank, block rendering, drain battery, or flood the runtime with capture jobs, the architecture has failed regardless of accuracy. The layer does cheap work first and expensive work only when justified:

- **Batch** DOM mutations rather than reacting to each.
- Use **lightweight prefilters** before scoring.
- **Score before any visual capture**  never screenshot a low-likelihood candidate.
- **Debounce** repeated extraction of the same surface (`detection.dedupeWindowMs`, default `30000`).
- **Cache** stable candidates by content hash.
- Apply **backpressure** when the queue is busy (`detection.maxCandidatesPerView`, default `100`).
- **Defer or skip** candidates scoring below `detection.deferBelowScore` (default `0.65`) under load.

> Accuracy matters, but deployability matters just as much. A detector that is 2% more accurate but introduces visible scroll jank will be removed by the host developer.

---

## 9. Worked Example: A News Page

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

Observed detection behavior:

| Surface | adLikelihood | Decision | Why |
|---------|-------------:|----------|-----|
| Sidebar iframe ad | `0.94` | **Detected + extracted** | Weak disclosure label + cross-origin iframe + ad-slot attributes. |
| Sponsored native card | `0.80` | **Detected + extracted** | "Sponsored" (weak tier) + `data-promoted` + CTA. |
| Sticky bottom promo | `0.70` | **Detected + extracted** | Promotional language + CTA; clears the "likely" band, so it extracts by default. |
| Editorial recommendation | `0.00` | **Ignored** | Editorial markers; no ad signals. |

The sidebar iframe produces an `iframe_region` snapshot (`src` + bounds; DOM inaccessible, no crop). The sponsored card produces a `dom_text_and_image` snapshot (text, link, image refs). Three snapshots flow to the `RiskScoringEngine`; the editorial card never enters the pipeline.

---

## 10. Implementation and Configuration

### 10.1 Entry point

`AegisDetectionOrchestrator` is the **single public entry point**. It owns detector → pipeline wiring; callers do not construct the pipeline themselves.

```ts
const orchestrator = new AegisDetectionOrchestrator({
  config,                       // { detection, creativeExtraction }
  consumer: riskScoringEngine,  // CreativeSnapshotConsumer
  metrics,
  events,                       // CreativeEventListener
});

orchestrator.start();   // registers the MutationObserver and begins batching
orchestrator.stop();
```

### 10.2 Pipeline

The detector emits grouped candidates and the extractor normalizes them:

```ts
class CreativeDetectionPipeline {
  constructor(
    private extractor: CreativeExtractor,
    private consumer: CreativeSnapshotConsumer,   // e.g. RiskScoringEngine
    private metrics: MetricsReporter,
  ) {}

  async handleCandidate(candidate: AdCandidate): Promise<void> {
    this.metrics.increment("candidate.emitted");
    const snapshot = await this.extractor.extract(candidate);
    if (!snapshot) {
      this.metrics.increment("snapshot.extraction_failed");
      return;
    }

    this.metrics.increment("snapshot.extraction_success");
    await this.consumer.handle(snapshot, candidate);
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
        return this.extractMetadataOnly(candidate);  
    }
  }
}
```

Each `extract*` method honors the privacy defaults (no raw DOM, no screenshot unless enabled) and populates `extractionNotes` from the closed vocabulary.

### 10.3 Configuration keys

Configuration is a plain object with two namespaces:

```ts
const config = {
  detection: { /* ... */ },
  creativeExtraction: { /* ... */ },
};
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `detection.adLikelihoodThreshold` | `float` | `0.40` | Minimum likelihood to proceed to grouping and extraction. |
| `detection.deferBelowScore` | `float` | `0.65` | Under load, defer or skip candidates below this score. |
| `detection.dedupeWindowMs` | `integer` | `30000` | Window for duplicate/stability checks during grouping. |
| `detection.maxCandidatesPerView` | `integer` | `100` | Backpressure cap. |
| `creativeExtraction.captureScreenshot` | `boolean` | `false` | Allow visual capture. Requires a capture library, which the default build does not bundle. Never applies cross-origin. |

Future configs:  `detection.enabled`, `detection.observers.mutation`, `detection.observers.intersection`, `detection.observers.resize`, `detection.dedupe.enabled`, `creativeExtraction.text.enabled`, `creativeExtraction.image.enabled`, `creativeExtraction.ocr.enabled`, `creativeExtraction.retentionTtlMs`.

---

## 11. Metrics and Events

Events are delivered through a **`CreativeEventListener` with `onDetected` / `onExtracted` callbacks**.

| Callback | Invoked when | Key payload fields |
|----------|--------------|--------------------|
| `onDetected` | A candidate clears the threshold. | `adLikelihood`, `accessMode`, `placement` |
| `onExtracted` | A snapshot is produced. | `snapshotType`, `hasText`, `hasImage`, `extractionNotes` |

Future Counters: `candidate.emitted`, `candidate.below_threshold`, `snapshot.extraction_success`, `snapshot.extraction_failed`.

Neither callback carries raw creative text or images. `onExtracted` reports `hasText` / `hasImage` booleans and `extractionNotes`, not the content itself.

---

## 12. Failure Modes and Key Considerations

| Failure | Consequence | Guard |
|---------|-------------|-------|
| **Misread available text** | Text was on the page and detection failed to read it correctly. | Boundary-aware text extraction (`textContent` fuses adjacent elements and destroys `\b` anchors); read `alt` and `title`, where disclosures frequently sit; corpus-tested patterns rather than hand-written ones. |
| **Missed detection** | Nothing to analyze; harmful ad passes. | Broad-recall signals + tiered disclosure (§4.3) + continuous mutation observation + low threshold. |
| **Over-selection** | Surrounding page noise confuses scoring. | Grouping/dedup + negative signals + bounded regions. |
| **Under-selection** | Truncated creative; missing context. | Candidate boundary analysis + visible-bounds capture. |
| **Unstable extraction** | Breaks replay, debugging, model reliability. | Deterministic capture + content-hash caching + stability check. |

---

## 13. Known Gaps

Areas where the implementation is narrower than this design, tracked as planned improvements. Each is scoped and understood; none are blockers for the current pipeline.

| Area | Current state | Direction |
|------|---------------|-----------|
| **Full access-mode coverage** | Detection emits the two most common modes. The remaining four are specified, but not implemeted. | Route mode assignment through the resolver and populate the node-role hint it depends on. Unlocks Shadow DOM, canvas, and video surfaces. |
| **Viewport-aware scheduling** | A single mutation observer drives discovery. Load shedding is score-based rather than visibility-based, and the lazy-placement signal that depends on viewport proximity is registered but not computed. | Add visibility observation. Prioritizes what the user can actually see and completes the signal set. |
| **Extraction backpressure** | Candidates are extracted as they arrive. Behaviour under sustained mutation bursts, such as infinite scroll, is not yet characterized. | Establish a concurrency bound and document it as part of the runtime budget. |
| **Snapshot retention** | The retention window is defined but not yet stamped at capture time, so eviction is externally managed. | Stamp TTL during extraction so retention is enforced in-engine. |
| **Layout-dependent signals** | Geometry signals evaluate to zero in the current test environment, which has no layout engine. Test scores are a lower bound relative to a real browser. | Add a layout-capable test target so placement and dimension signals are exercised in CI. |

---

## See Also
- [**How It Works**](https://github.com/AEGIS-INFRA/.github/wiki/How-It-Works) — where this layer sits in the pipeline
- [**Risk Scoring Framework**](https://github.com/AEGIS-INFRA/.github/wiki/Risk-Scoring-Framework) — the downstream consumer of `CreativeSnapshot`
- [**Configuration**](https://github.com/AEGIS-INFRA/.github/wiki/Configuration) — `detection.*` and `creativeExtraction.*`
- [**Metrics and Monitoring**](https://github.com/AEGIS-INFRA/.github/wiki/Metrics-and-Monitoring) — `CreativeEventListener` callbacks
- [**Home**](https://github.com/AEGIS-INFRA/.github/wiki/Home)

**Project resources**

- Source & issues: `https://github.com/AEGIS-INFRA/aegis-core`
- Wiki: `https://github.com/AEGIS-INFRA/.github/wiki`
