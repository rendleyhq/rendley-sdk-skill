# Events, Undo & Serialization

## Events

`Engine.getInstance().events` is a typed EventEmitter3. Use the `EventsEnum` constants (string values shown below are the canonical colon-separated forms).

```typescript
import { EventsEnum, EventPayloadMap } from "@rendley/sdk"; // EventPayloadMap is TS-only

const events = Engine.getInstance().events;
const onClipUpdated = (payload: EventPayloadMap[EventsEnum.CLIP_UPDATED]) => { /* { clipId } */ };
events.on(EventsEnum.CLIP_UPDATED, onClipUpdated);
events.once(EventsEnum.LIBRARY_ADDED, ({ mediaDataId }) => { /* one-shot for async adds */ });
events.off(EventsEnum.CLIP_UPDATED, onClipUpdated);        // ALWAYS symmetric off in cleanup
events.removeAllListeners();
```

### Catalog (event → payload)

| Group | Events |
|---|---|
| Core | `ready` — · `playing {isPlaying}` · `time` number (per frame!) · `log {name,message}` · `error {name,message}` |
| Render | `render:completed` — · `render:error {name,message}` · `render:canceled` — |
| Layer | `layer:added/removed/updated {layerId}` · `layer:property:updated {layerId,property,value}` · `layers:order:updated {layersIds}` · `layer:error` |
| Clip | `clip:added/updated {clipId}` · `clip:removed {clipId,layerId}` · `clip:updated:text {clipId,text}` · `clip:style:updated {clipId,property,value}` · `clip:error` |
| Clip FX | `clip:filter:added/removed/updated {clipId,id,filterId}` · `clip:effect:added/removed {clipId,id,effectId}` · `clip:effect:updated {clipId,id,property,value}` · `clip:mask:added/removed {clipId,id,maskClipId}` · `clip:lottie-property:updated {clipId,propertyId}` |
| Animation | `clip:animation:updated {clipId}` · `clip:keyframe:changed {clipId,property?}` |
| Library | `library:added/removed/replaced {mediaDataId}` · `library:media:ready {mediaDataId}` · `library:media:updated {mediaDataId,status}` · `library:media:samples:updated` / `library:media:filmstrip:updated` / `library:media:hash:updated {mediaDataId,status}` · `library:progress {mediaDataId,status,progress}` · `library:effect:added/removed {effectId}` · `library:filter:*` · `library:transition:*` · `library:error` |
| Transition | `transition:added/removed {layerId,transitionId}` · `transition:updated {transitionId}` · `transition:property:changed {id,property,value}` |
| Subtitles | `subtitles:added/removed {subtitlesId}` · `subtitles:content:updated {subtitlesId}` · `subtitles:duration:updated` · `subtitles:textblock:added/removed/updated {subtitlesId,index}` · `subtitles:main-style:updated` · `subtitles:highlighted-style:updated` · `subtitles:animation:updated` · `subtitles:text-mode:updated` · `subtitles:transform:updated` |
| Fonts/Display | `font:added/removed {fontId}` · `font:error` · `display:resolution:updated {width,height}` · `display:background:updated {backgroundColor}` |
| Undo/Project | `undo:redo:changed {canUndo,canRedo}` · `undo:performed {group}` · `redo:performed {group}` · `undo:process:custom {undoRecord,redoGroup}` · `project:id:changed {projectId}` |

### Patterns

- **`time` fires every frame** — handlers must be cheap. Write to DOM nodes/refs directly, never per-tick framework state updates.
- One-shot `once(LIBRARY_ADDED)` + `media.waitForStatus(READY)` for async media adds.
- Known quirk: `library:progress` is typed as a number but emits `{ progress }` at runtime — unwrap defensively.
- Wildcard-ish autosave: subscribe to `Object.values(EventsEnum)` minus an exclusion list (`time`, `playing`, `log`, render events), debounce ~2s, and **cancel** the pending save on `time` ticks so keyframe evaluation noise doesn't thrash it.

## Undo / Redo

Enable at init: `enableUndoRedo: true`. Access: `Engine.getInstance().getUndoManager()`.

```typescript
const undo = Engine.getInstance().getUndoManager();
await undo.undo(); await undo.redo();
undo.canUndo(); undo.canRedo(); undo.clear();
undo.setMaxUndoHistory(500);              // default ~100
```

### Grouping — the dominant idiom

Every user-level action that makes multiple SDK calls gets exactly one group:

```typescript
undo.startGroup("Add media to timeline");
let hasRecords = false;
try {
  const layer = timeline.createLayer();
  const clip = await layer.addClip({ mediaDataId, startTime });
  hasRecords = !!clip;
} finally {
  if (hasRecords) undo.endGroup();
  else undo.cancelGroup();   // an empty group pushed onto the stack WIPES the redo stack
}
```

This also guarantees a new-layer-plus-clip reverts as one undo — never a stranded empty layer.

### Pausing — live drags & text inputs

Don't record every pixel of a drag: `undo.pushPause()` on focus/drag-start, mutate freely, `undo.popPause()` on blur/commit (record one grouped change there if needed). Guard against leaked pauses (blur that never fires): before undo/redo, `if (undo.getPause()) undo.clearPauseStack()`. A document-level `pointerdown` + `window blur` watchdog that force-blurs the active editor keeps pauses from sticking.

### Custom undo records

```typescript
undo.recordCustomUndo("my-app:rename", { prev, next });

events.on(EventsEnum.UNDO_PROCESS_CUSTOM, ({ undoRecord, redoGroup }) => {
  // apply the inverse, then push the redo inverse:
  redoGroup.records.push(new UndoRecord(undoRecord.action, inverseData));
});
```

### Timing trap

The SDK clears its `isPerforming` flag and pops its pause **before** emitting `undo:performed`. Any cleanup/sweep listening to that event runs with recording live and ungrouped — e.g. auto-removing a just-restored empty layer records a standalone action and wipes redo. Gate such sweeps on `undo.getPerforming()` and your own flags, not on `undo:performed`.

## Serialization

```typescript
// SAVE — always gated:
if (Engine.getInstance().isSafeToSerialize()) {
  const state = Engine.getInstance().serialize();  // plain object, EngineSchema shape
  await persist(JSON.stringify(state));
}

// LOAD — after init, static method, always awaited:
await Engine.getInstance().init({ /* license, display, storages, onSetupLibrary */ });
await Engine.deserialize(state);
```

Serialized shape: `{ version, projectId?, display{width,height,backgroundColor}, timeline{fps, layers[{id, clips[], transitions[]}]}, library{media[], subtitles[], effects, filters, transitions}, subtitlesManager?, fontRegistry?, settings?, customData? }`.

- **Partial update**: `await timeline.loadSerializedData(serializedTimeline)` replaces the timeline while keeping library/display/settings — much cheaper than a full re-deserialize. Never call full `deserialize` repeatedly to apply diffs.
- **Baseline gotcha**: `serialize(deserialize(x))` is *not* byte-identical — the engine re-normalizes on load. After loading, re-serialize once and use that as your dirty-check/autosave baseline, or every open looks like a change. Also strip volatile fields (e.g. `createdAt`) before comparing.
- **Migration**: deserialization runs the internal Upgrader first (per-version migrations keyed on `data.version`, failures logged per-step, then stamps the current version). Old projects load automatically; never hand-migrate.
- **Missing assets**: non-serializable effects/filters/transitions/fonts surface via `onSetupLibrary` — see [media-library-storage](media-library-storage.md).
- **Custom clips** must be registered (`registerCustomClip`) before `Engine.deserialize`.
- **Templates**: a template is just a serialized project (`Zod.infer<typeof EngineSchema>`) — patch `projectId` and `Engine.deserialize` it.
- **Archives**: `ZipArchive` (exported) + `engine.getFFmpeg()` virtual FS enable full project export/import as a zip, rewriting each media's `permanentUrl` to an in-archive path.
- Undo history itself serializes: `undo.serialize()` / `await undo.deserialize(data)`.
