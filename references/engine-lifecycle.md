# Engine lifecycle

## Initialization

```typescript
import { Engine, AntialiasTypeEnum } from "@rendley/sdk";

await Engine.getInstance().init({
  license: {
    licenseName: "YOUR_LICENSE_NAME",
    licenseKey: "YOUR_LICENSE_KEY",
  },
  display: {
    width: 1920,               // composition resolution — keep divisible by 2 for H.264
    height: 1080,
    backgroundColor: "#000000",
    view: document.getElementById("myCanvas") as HTMLCanvasElement, // must be in-DOM, non-zero size
  },
});
```

Full `EngineOptions`:

| Option | Purpose |
|---|---|
| `license` | `{ licenseName, licenseKey?, enableRemoteValidation?, isSublicense? }` |
| `display` | `DisplayOptions` — `width`, `height`, `backgroundColor`, `view`, `antialias: AntialiasTypeEnum` (`NONE` \| `MSAA` default \| `FXAA`) |
| `storages` | `StorageProviderBase[]` — persistence providers, order matters (see media-library-storage) |
| `transcoder` | custom `ITranscodeProvider` |
| `ffmpeg` | custom wasm paths `{ coreURL, wasmURL }` for self-hosting |
| `enableUndoRedo` | default **off** — set `true` to record undo |
| `forcedSettings` | `Partial<SettingsSchema>` applied over defaults (see below) |
| `onSetupLibrary` | `async (data: LibrarySetupData) => void` — restore non-serialized effects/filters/transitions/fonts after deserialize |
| `dataHashFunction` | override content hashing `(data: Uint8Array) => Promise<string>` |

License modes: static key (above), remote validation (`enableRemoteValidation: true`, `licenseKey` optional — auto key rotation), or sublicense (`isSublicense: true` for multi-subdomain).

### Production-grade `forcedSettings` example

From the production editor (timeline UI with filmstrips + waveforms + background hashing):

```typescript
import { HashAlgorithmEnum, MonoMixType, AutoLayoutMode } from "@rendley/sdk";

forcedSettings: {
  clipAudioStoreSamples: true,
  clipAudioSampleForceMono: true,
  clipAudioMonoMixType: MonoMixType.ABSOLUTE_MAX,
  clipAudioSampleRate: 150,
  clipVideoStoreFilmstrip: true,          // must be set BEFORE adding videos — not retroactive
  clipVideoFilmstripMaxWidth: 200,
  clipVideoFilmstripInterval: 1,
  renderVideoUseDirectFrames: true,
  mediaHashAlgorithm: HashAlgorithmEnum.XXHash64,  // SHA256 default is slow on large files
  mediaBackgroundHashing: true,
  mediaHashMaxWorkers: 5,
  mediaInfoMaxWorkers: 5,
  clipImageLoadOnInit: true,
},
```

After init: `Engine.getInstance().getSettings().setViewAutoLayoutOnResize(AutoLayoutMode.PREFER_HEIGHT)` and similar setters tune behavior live.

## Correct startup ordering

The production-proven sequence for an editor route:

1. Locate/create the canvas (must be attached to the DOM).
2. If `Engine.getInstance().isInitialized()` — cancel any pending media sync, then `await Engine.getInstance().destroy()`.
3. Construct storage providers **bound to the target project id** (the SDK initializes storage before deserializing and would otherwise use its temporary empty-document id).
4. `Engine.getInstance().registerCustomClip(MyClip, MY_TYPE)` — **before** init/deserialize so saved projects restore instances.
5. `await Engine.getInstance().init({...})`.
6. Subscribe events (`engine.events.on(...)`).
7. Load fonts needed by the project.
8. `await Engine.deserialize(savedState)` (static method) if restoring.
9. `if (engine.getProjectId() !== projectId) await engine.setProjectId(projectId);`

## Readiness & state checks

```typescript
const e = Engine.getInstance();
e.isInitialized();     // init() resolved
e.isReady();           // nothing currently loading
e.isSafeToSerialize(); // ready AND library not processing (hashing/transcoding) — gate saves on this
e.isRendering();       // export in progress
Engine.getSDKVersion();
```

## Subsystem accessors

`getDisplay()`, `getTimeline()`, `getLibrary()`, `getSettings()`, `getFontRegistry()`, `getUndoManager()`, `getSubtitlesManager()`, `getStorageController()`, `getFFmpeg()`, `getMediaHashService()`, `getMediaInfoService()`, `getClipById(id)`, `events`. Playback proxies: `play()`, `pause()`, `stop()`, `seek(seconds)`.

## Display

```typescript
const display = Engine.getInstance().getDisplay();
display.setBackgroundColor("#FF6A00");
display.setBackgroundColor("linear-gradient(to right, #FF0000, #00FF00)");
const [width, height] = display.getResolution();
const clipId = display.getClipIdByCursorPosition(960, 540); // hit test at canvas coords
```

DOM canvas size ≠ composition resolution — scaling is automatic. Selection is **not** an SDK concept: hold the selected clip id in your own state and use `getClipById(id)`.

### Persistent-canvas pattern (SPA layouts)

Never let the framework unmount/remount the canvas — that kills the WebGL context. Keep one `<canvas>` in a permanent hidden container, and **move the DOM node** into whichever view hosts the composition:

```typescript
// mount:
host.appendChild(canvas);
// unmount cleanup:
persistentContainer.appendChild(canvas); // return it, never destroy it
```

## Frame capture

```typescript
const dataUri = await Engine.getInstance().getFrameAsBase64Image(2.5, "image/jpeg", 0.9);
const pixels = await Engine.getInstance().getFrameAsPixelData(2.5, /* optional region */);
```

## Project id, reset, teardown

```typescript
await Engine.getInstance().setProjectId("my-project-id"); // re-creates StorageController, emits project:id:changed
await Engine.getInstance().reset();      // clears layers/clips/library → blank 1920x1080/30fps project
Engine.getInstance().destroy();          // reset singleton state
Engine.getInstance().destroy(true);      // + destroy modules, WebGL ctx, fonts, storages
```

Teardown order on route unmount: `events.off(...)` for every handler → cancel pending media syncs (a debounced sync firing during teardown diffs an emptying library against storage and **deletes payloads still referenced**) → `Engine.getInstance().destroy()`.

## Gotchas

- "Engine is already initialized" → guard with `isInitialized()` + `destroy()`; never double-init.
- Blank canvas → `display.view` not in DOM, or zero-sized.
- `Engine.deserialize` is re-entrancy-guarded: calling it while one is in flight queues data and returns the *previous* promise. Always `await` it, and re-fetch `Engine.getInstance()` afterward — it may have swapped the singleton. Never mutate the engine (add clips/media) mid-deserialize: just-added media gets orphaned ("Could not determine type for clip options").
- `(window as any).engine = Engine.getInstance()` is handy in dev; remove for production.
