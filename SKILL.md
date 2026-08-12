---
name: rendley-sdk
description: Use when building, integrating, or debugging anything with the Rendley Video SDK (@rendley/sdk) — browser-based video editing, timeline/clip manipulation, media library, subtitles, effects, keyframe animation, export/rendering, undo, or project serialization. Routes to focused reference files — load the one matching the task.
---

# Rendley Video SDK

`@rendley/sdk` is a video editing SDK that runs entirely in the browser: WebGL (Pixi.js) preview and compositing, WebCodecs hardware encode with ffmpeg-wasm fallback. Ships ESM + CJS + bundled `.d.ts`.

**TypeScript & JavaScript**: All examples here are TypeScript. Everything works identically in plain JS — drop the type annotations and `as` casts. Enums (`ClipTypeEnum`, `EventsEnum`, `WrapModeEnum`, …) are runtime values, so `import { ClipTypeEnum } from "@rendley/sdk"` works in JS too. Type-only exports (`EventPayloadMap`, `*Options`, `*Schema`-inferred types) are TS-only; in JS use JSDoc `@type {import("@rendley/sdk").EngineOptions}` if you want editor help.

## Mental model

```
Engine (singleton)  ← Engine.getInstance()
├── Display            WebGL canvas, composition resolution, background
├── Library            media/effects/filters/transitions/subtitles assets (content-hashed, deduped)
├── Timeline           playback clock, fps, layers
│   └── Layer[]        horizontal tracks, bottom→top stacking; owns Transitions
│       └── Clip[]     NON-OVERLAPPING units: video/audio/image/text/shape/lottie/…
│           ├── style             ClipStyle transform (position/scale/rotation/crop/…)
│           ├── propertyAnimator  keyframe system (preferred)
│           └── animationController  legacy in/out/loop presets
├── Settings           encoder, decoder, filmstrips, hashing, render loop
├── SubtitlesManager   global subtitle styling + rendering
├── FontRegistry       canvas font registry (separate from document.fonts!)
├── UndoManager        undo/redo with grouping and pausing
├── StorageController  persistence providers (IndexedDB built in)
└── events             typed EventEmitter (EventsEnum)
```

The Engine is the single source of truth for document state. Host UI state (React/Vue/…) should hold only **ids** (selected clip id, project id) and re-read from the SDK on events — never mirror SDK objects into UI state.

## Minimal end-to-end

```typescript
import { Engine } from "@rendley/sdk";

await Engine.getInstance().init({
  license: { licenseName: "YOUR_LICENSE_NAME", licenseKey: "YOUR_LICENSE_KEY" },
  display: {
    width: 1920,
    height: 1080,
    backgroundColor: "#000000",
    view: document.getElementById("myCanvas") as HTMLCanvasElement,
  },
});

const engine = Engine.getInstance();
const mediaId = await engine.getLibrary().addMedia("https://example.com/clip.mp4");
const layer = engine.getTimeline().createLayer();
await layer.addClip({ mediaDataId: mediaId, startTime: 0 });

await engine.play();

const result = await engine.export();
if (result?.blob) {
  const url = URL.createObjectURL(result.blob);
  // download / upload "video." + result.extension
}
```

## Golden rules (violating these causes the most bugs)

1. **Engine is a singleton, init once.** Calling `init()` twice throws — guard with `isInitialized()` and `await Engine.getInstance().destroy()` before re-init. `display.view` must be an in-DOM canvas with non-zero size.
2. **Clips on the same layer never overlap.** Use another layer, or call `timeline.adjustClipsLayout()` after `setStartTime` / `setLeftTrim` / `setRightTrim` / `setPlaybackSpeed` to reflow.
3. **Trim semantics trap**: `startTime` anchors the *untrimmed* block; the visible start is `leftBound = startTime + leftTrim`. To place trimmed content at timeline time T, set `startTime = T - leftTrim`. Both `setLeftTrim(1)` and `setRightTrim(1)` shorten the clip by 1s.
4. **Gate every save on `Engine.getInstance().isSafeToSerialize()`** — the Library hashes/transcodes/filmstrips asynchronously and serializing mid-flight produces an unrestorable project.
5. **Group compound edits** in `undoManager.startGroup(...)`/`endGroup()`; call `cancelGroup()` when nothing was recorded (an empty group wipes the redo stack).
6. **Register custom clips before `init()`/`deserialize()`**: `Engine.getInstance().registerCustomClip(MyClip, "my-type")`.
7. **Media does not persist by itself.** Only assets with a `permanentUrl` or a configured storage provider survive `deserialize`. Assets registered with `serializable: false` must be re-added in the `onSetupLibrary` init hook.
8. **`Engine.deserialize` may swap the singleton** — re-fetch `Engine.getInstance()` after awaiting it, and never mutate the engine while a deserialize is in flight.
9. **Always use the setters/getters, never assign public fields directly.** `clip.setStartTime(2)`, not `clip.startTime = 2`; `clip.style.setPosition(x, y)`, not `clip.style.position = [x, y]`. Setters emit events, record undo, frame-align times, and invalidate render caches — direct writes silently skip all of that, leaving the UI stale, undo broken, and serialization out of sync. Reading public fields (`timeline.currentTime`, `timeline.isPlaying`, `layer.clipsIds`) is fine.
10. **Don't duplicate SDK state in the host app — the Engine IS the ground truth.** Never mirror clips/layers/media into your own stores (Redux/Zustand/refs) and try to keep the copies in sync; the mirror will drift the first time undo, deserialize, or an SDK-internal change (adjustClipsLayout, transitions, placeholder swaps) mutates the document. Instead: hold only **ids** and UI-only state in the host, read live values from the SDK when rendering (`getClipById(id).getStartTime()`), and subscribe to events (`clip:updated`, `clip:style:updated`, `layer:added`, …) to trigger re-reads/re-renders. See [events-undo-serialization](references/events-undo-serialization.md).

## Reference files — read the one matching your task

| Task | Reference |
|---|---|
| Init, license, display, settings, teardown, custom clip registration | [engine-lifecycle](references/engine-lifecycle.md) |
| Adding media, MediaData lifecycle, hashing, storage providers, persistence | [media-library-storage](references/media-library-storage.md) |
| Playback, fps/frames, layers, moving/trimming/splitting/duplicating clips | [timeline-layers](references/timeline-layers.md) |
| Creating any clip type (video, audio, image, text, shape, lottie, custom, …) | [clip-types](references/clip-types.md) |
| Position/scale/rotation/crop/zoom, corner radius, fit-to-screen, bounds editing, hit testing | [styling-transforms](references/styling-transforms.md) |
| Text clips, HTML text, subtitles/captions, fonts | [text-subtitles-fonts](references/text-subtitles-fonts.md) |
| Shader effects, LUT filters, transitions, clip masks | [effects-filters-transitions-masks](references/effects-filters-transitions-masks.md) |
| Keyframe animation (PropertyAnimator) and preset in/out/loop animations | [animation-keyframes](references/animation-keyframes.md) |
| Export/render, codecs, chunked output, progress, cancellation, capability probing | [export-rendering](references/export-rendering.md) |
| Events catalog, undo/redo patterns, serialize/deserialize, autosave | [events-undo-serialization](references/events-undo-serialization.md) |

## Reference sources

- **Full API reference (TypeDoc)**: https://docs.rendley.com/sdk/api-reference/index.html — exact signatures for every exported class/method; consult it when a signature or option here isn't detailed enough
- Guides & docs site: https://docs.rendleysdk.com
- Source of truth: `src/index.ts` (public exports) and `src/modules/*` in this repo
