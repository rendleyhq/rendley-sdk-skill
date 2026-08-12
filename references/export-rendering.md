# Export & Rendering

## Basic export

```typescript
const result = await Engine.getInstance().export();
// ExportResult: { blob?: Blob, outputChunkHelper?: OutputChunkHelper, extension: string } | null (null = canceled)

await engine.export({ from: 1.02, to: 5.33 });          // time range
await engine.export({ type: "video_only" });             // "video_only" | "audio_only" (ExportVideoType enum)
await engine.export({ resolutionScale: 0.5 });           // 1920x1080 → 960x540
await engine.export({ type: "audio_only", audioFormat: "mp3" }); // aac (default) | m4a | mp3 | wav | ogg
await engine.exportAudioRange({ from, to, includeClipIds, excludeClipIds, audioFormat });
await engine.cancelExport();                              // emits render:canceled; export() resolves null
engine.isRendering();
```

Note: aac/m4a add frame padding — avoid them when concatenating exported audio chunks.

Download pattern:

```typescript
const result = await engine.export();
if (result?.blob) {
  const url = URL.createObjectURL(result.blob);
  const a = document.createElement("a");
  a.href = url; a.download = "video." + result.extension; a.click();
  URL.revokeObjectURL(url);
}
```

## Encoder settings

```typescript
import { VideoCodec } from "@rendley/sdk";
const settings = engine.getSettings();

settings.setEncoderCodec(VideoCodec.H264);      // H264 (mp4/aac, default) | VP8 | VP9 (webm/ogg)
settings.setEncoderBitrate(8_000_000);          // good default: width * height * qualityBpp (~2.4)
settings.setEncoderUseWebCodecs(true);          // hardware encode
settings.setEncoderPreferredAcceleration("prefer-hardware");
settings.setEncoderKeyframeInterval(n); settings.setEncoderCrf(n);
```

Restore defaults after a custom export: read `settings.getDefaultSettings()` and re-apply bitrate/codec.

**Transparent WebM recipe** (alpha):

```typescript
settings.setEncoderUseWebCodecs(false);
settings.setEncoderUseAlpha(true);
settings.setEncoderCodec(VideoCodec.VP8);   // or VP9
```

## Safety limits (production-validated)

- **Even dimensions**: H.264 4:2:0 rejects odd sizes — `Math.floor(Math.round(v) / 2) * 2` on both axes; keep display width/height divisible by 2. `resolutionScale` can produce odd dims — prefer exporting at native even resolution.
- **Max 4096 px per axis** (H.264 level 5.2 / common hardware limit) and ~**3840×2160 total pixels** (hardware encoders rarely validated beyond 4K).
- **~2 GB browser Blob cap**: pre-flight `estimate = bitrate/8 * duration`; if ≥ 2 GB use chunked output (below). Never merge chunks in-browser.
- **Non-ready media is silently dropped from the render.** Before an unattended/headless export, wait for every clip's media: `media.waitForStatus(MediaDataStatus.READY, 200, 60000)`.

## Chunked output (> 2 GB)

```typescript
settings.setRenderUseChunkedOutput(true);   // + setRenderChunkedOutputMaxSize(n)

const result = await engine.export();
if (result?.outputChunkHelper) {
  const helper = result.outputChunkHelper;
  for (const chunk of helper.getChunks()) {
    const bytes = await helper.readChunkAsBytes(chunk.id);   // also readChunkAsBlob/Url
    await uploadToServer(bytes);
    await helper.removeChunk(chunk.id);                       // free as you go
  }
  // helper.isSaveToFileSupported() && helper.browseAndSaveToFile(name, onProgress)
}
```

**Avoid `readMergedChunks*`** — merging hits the blob allocation cap the chunking exists to avoid.

## Capability probing

```typescript
import { probeExportSupport } from "@rendley/sdk";   // also engine.isExportSupported(options)

const info = await probeExportSupport({ width: 1920, height: 1080, framerate: 30, bitrate: 8e6, dryRun: true });
info.supported; info.webCodecsAvailable; info.usingWebCodecsEncoder;
info.activeCodec; info.activeContainer;              // "mp4" | "webm"
info.codecs;      // per-codec: supported, hardwareAccelerated, bitrateModes, resolution ladder 480p→4K
info.dryRun;      // 8-frame encode test result
```

Use this before offering export options in UI (codec pickers, max-resolution clamps).

## Progress, completion, errors

There is **no dedicated progress event** — derive from `time` vs total duration, clamped monotonic (time can jitter backwards):

```typescript
engine.events.on(EventsEnum.TIME, (time) => {
  const pct = Math.min(100, (time / timeline.getFitDuration()) * 100);
  if (pct >= lastPct) { lastPct = pct; progressEl.textContent = `${Math.round(pct)}%`; } // write to DOM/refs, not state
});
engine.events.on(EventsEnum.RENDER_COMPLETED, onDone);
engine.events.on(EventsEnum.RENDER_ERROR, ({ name, message }) => onError(name, message));
engine.events.on(EventsEnum.RENDER_CANCELED, onCanceled);
```

Wire `cancelExport()` to both the Cancel button **and** component unmount. Add a `beforeunload` guard while rendering ("closing the tab cancels the export"). Consider caching the finished blob to IndexedDB keyed by project id so a post-export crash/reload can still offer the file.

Stall/crash resilience settings: `setRenderProcessingStallTimeout(ms)` (stall watchdog with per-clip decoder recovery), `setRenderCancelFailTimeout(ms)`.

## Server-side rendering

Same SDK in headless Chromium (repo `rendleyhq/video-rendering-server`): serialize the project in the browser, deserialize server-side, export chunked across CPU cores. Needs GPU + ≥4 cores. See https://docs.rendleysdk.com rendering/render-on-server.
