# Timeline & Layers

## Timeline: playback and time

```typescript
const timeline = Engine.getInstance().getTimeline();

await timeline.play();
timeline.pause();
timeline.stop();
timeline.seek(5.5);              // snaps to frame boundaries, emits "time"
timeline.currentTime; timeline.isPlaying;
timeline.setVolume(0.5); timeline.getVolume();
timeline.getFitDuration();       // right-most clip end across visible layers (there is NO getDuration())
```

There is no built-in stop-at-end — implement it in your `time` handler:

```typescript
engine.events.on(EventsEnum.TIME, (time) => {
  if (time >= timeline.getFitDuration() && timeline.isPlaying) {
    timeline.pause();
    timeline.seek(timeline.getFitDuration());
  }
});
```

**Pause before structural edits** (adding/removing clips, cross-layer moves) — otherwise playback continues over a changing layout:

```typescript
if (timeline.isPlaying) timeline.pause();
```

## Frames & fps

```typescript
timeline.setFps(30); timeline.getFps();
timeline.getFrameDuration();                            // 1/fps
timeline.alignTime(2.31, AlignRoundEnum.NEAREST);       // NEAREST | UP | DOWN
timeline.getFrameNumberFromTime(2.31);
```

All clip times are seconds, frame-aligned internally via `alignTime`.

## Layers

Layers are horizontal tracks of **non-overlapping** clips. `timeline.layersOrder` index 0 = **bottom** of the visual stack (a timeline UI typically renders it inverted).

```typescript
const layer = timeline.createLayer();              // append (top)
const bg = timeline.createLayer({ index: 0 });     // insert at bottom
timeline.removeLayer(layer.id);
timeline.getLayerById(id); timeline.getLayerByClipId(clipId); timeline.getLayerIdx(layerId);

layer.setName("Background music"); layer.getName();
layer.setVisibility(false);        // hidden layers are excluded from getFitDuration and render
layer.setMuted(true); layer.setVolume(0.5);
layer.getClips(); layer.getClipIds(); layer.getClipById(id);
layer.isEmpty(); layer.getDuration();
layer.hasEmptySpace(5, 10); layer.getNextEmptySpace(5, 10);
```

Lookups from the timeline: `getClipById`, `getClips()`, `getClipsByMediaId(mediaId)`, `getClipsBySubtitlesId(id)`.

## Clip manipulation

```typescript
// add — see clip-types subskill for per-type option shapes
const clip = await layer.addClip({ mediaDataId, startTime: 0 });
await layer.addClip({ mediaDataId, startTime: 0 }, { adjustLayout: false }); // skip reflow on insert

// move
clip.moveBy(1.5);            // relative (drag)
clip.setStartTime(4);        // absolute

// trim — both shorten the clip
clip.setLeftTrim(0.5); clip.setRightTrim(0.5);
clip.getStartTime(); clip.getEndTime(); clip.getDuration();       // full untrimmed duration
clip.getTrimmedDuration(); clip.getLeftBound(); clip.getRightBound();

// split at TIMELINE time; keeps left piece, returns the new right-hand clip
const rightClip = await layer.splitClip(clip.getId(), timeline.currentTime);

// cross-layer
await timeline.moveClipToLayer(clipId, otherLayerId);

// delete
timeline.removeClip(clipId);   // or layer.removeClip(clipId)

// reflow after timing changes
timeline.adjustClipsLayout();  // returns true if anything moved; also on layer.adjustClipsLayout()
```

### The startTime/trim trap (most common integration bug)

`startTime` anchors the **untrimmed** block; trimming slides the visible start *into* the timeline: `visibleStart = startTime + leftTrim`. So "play content trimmed to 56s–86s starting at timeline 0s" is:

```typescript
await layer.addClip({ mediaDataId, startTime: 0 - 56, leftTrim: 56, rightTrim: sourceDuration - 86 });
// i.e. startTime = desiredTimelineStart - leftTrim
```

Similarly, `setLeftTrim` moves the visible start — to trim while keeping on-timeline position fixed, compensate `startTime` by the trim delta.

### Duplicate pattern

```typescript
const copy = clip.clone();
copy.generateNewId();                      // REQUIRED — clone keeps the id
copy.setStartTime(clip.getRightBound() - copy.getLeftTrim());
await layer.addClip(copy);
// if the target spot overlaps (threshold ~half a frame: 0.5/fps), create a new layer instead
```

### Ripple delete

```typescript
const delta = clip.getTrimmedDuration();
timeline.removeClip(clipId);
// then shift every later clip on all layers by -delta yourself; the SDK has no built-in ripple
```

### Extract audio from a video clip

```typescript
const audioClip = timeline.extractAudio(videoClip);   // new AudioClip on a layer
// vs. library.extractAudioFromMedia(mediaId) which creates a new Library entry
```

## Undo integration

Wrap every multi-step operation (split-all-under-playhead, duplicate-with-new-layer, resize) in one undo group so it reverts as one action — and so a new layer + its clip revert together, never leaving a stranded empty layer:

```typescript
const undo = Engine.getInstance().getUndoManager();
undo.startGroup("Duplicate clip");
try { /* ... */ } finally { hasRecords ? undo.endGroup() : undo.cancelGroup(); }
```

See [events-undo-serialization](events-undo-serialization.md) for the full undo idioms.
