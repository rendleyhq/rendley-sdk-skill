# Media, Library & Storage

The Library (`Engine.getInstance().getLibrary()`) is the asset store: media, effects, filters, transitions, subtitles. Media is content-hashed and de-duplicated (re-adding the same bytes reuses the entry). **Adding only loads into memory** — nothing persists unless stored via a provider or given a `permanentUrl`.

## Adding media

```typescript
const library = Engine.getInstance().getLibrary();

// source: URL string | File | Uint8Array
const mediaId = await library.addMedia("https://example.com/photo.jpg");
const mediaId2 = await library.addMedia(file, "image/jpeg", "my-image.jpg");
// full signature: addMedia(source, mimeType?, filename?, id?, forcedHash?)

const info = await library.probeMediaData(file);          // metadata without adding
await library.deleteMedia(mediaId);
await library.replaceMedia(mediaId, newFile, { mimeType: "video/mp4", fit: FitStyleEnum.MATCH_SIZE });
const audioMediaId = await library.extractAudioFromMedia(videoMediaId);
```

Batch uploads: `Promise.all(files.map(f => library.addMedia(f)))`, then sync (below).

Formats: video MP4/MOV/AVI/WEBM/MKV/M3U8; audio MP3/M4A/OGG/WAV/AAC; image JPEG/PNG/GIF/WEBP/BMP/HEIC; SVG files become `SvgClip`s automatically. Remote URLs are fetched — CORS must allow it (a silent `addMedia` failure on an HTTPS URL is almost always CORS).

## MediaData lifecycle

```typescript
import { MediaDataStatus } from "@rendley/sdk";

const media = library.getMediaById(mediaId);
media.status;            // none | error | loading | transcoding | ready | destroyed
await media.waitForStatus(MediaDataStatus.READY, 200 /*pollMs*/, 60000 /*timeoutMs*/);
media.duration; media.width; media.height; media.filename; media.hash;
media.setPermanentUrl("https://cdn.example.com/image.jpg"); // survives deserialize without a storage provider
media.setCustomData("MY_KEY", "value");
```

Waiting for async adds — prefer the event + status pattern over polling:

```typescript
import { EventsEnum } from "@rendley/sdk";

Engine.getInstance().events.once(EventsEnum.LIBRARY_ADDED, async ({ mediaDataId }) => {
  const media = library.getMediaById(mediaDataId);
  await media.waitForStatus(MediaDataStatus.READY);
  // now safe to create clips / read metadata
});
await library.addMedia(url, undefined, filename);
```

For stock/async media that should appear on the timeline immediately, add a placeholder clip and bind it: `layer.addClip({ mediaDataId, type: "placeholder", startTime, duration })` then `media.addPlaceholderClip(clip.getId())` — the SDK swaps it for the real clip when ready.

`library.isProcessing()`, `hasPendingMedia()`, `hasLoadingMedia()`, `await library.waitForMediaLoadsToSettle()` — and `Engine.getInstance().isSafeToSerialize()` folds these into the save gate.

## Hashing

Default SHA-256 is slow on big files. For anything beyond ~hundreds of MB:

```typescript
import { HashAlgorithmEnum } from "@rendley/sdk";
Engine.getInstance().getSettings().setMediaHashAlgorithm(HashAlgorithmEnum.XXHash64); // or XXHash128
// background hashing (worker pool, opt-in):
// forcedSettings: { mediaBackgroundHashing: true, mediaHashMaxWorkers: 5 }
```

**Background-hashing sync gotcha**: with background hashing on, media added has *no hash yet* when a post-upload `syncAllMedia()` runs — the sync silently skips unhashed media and nothing re-triggers it. Re-sync whenever a hash job finishes:

```typescript
engine.events.on(EventsEnum.LIBRARY_MEDIA_HASH_UPDATED, ({ mediaDataId, status }) => {
  if (status === MediaProcessStatusEnum.DONE) debouncedSyncAllMedia();
});
```

## Storage providers (persistence)

```typescript
import { Engine, StorageIndexedDB, StorageProviderBase, StorageProviderTypeEnum } from "@rendley/sdk";

await Engine.getInstance().init({
  storages: [new MyRemoteStorage(projectId), new StorageIndexedDB()], // order = upload & resolve priority
  // ...
});

await media.store();                 // store one
await library.syncAllMedia();        // sync everything (replaces deprecated storeAllMedia)
await library.isAllMediaSynced();
await library.isAllMediaRestorable();
```

Custom provider: `class MyStorage extends StorageProviderBase`, call `super(StorageProviderTypeEnum.REMOTE)`, implement `init(projectId)`, `destroy()`, `storeMedia(storageData)`, `hasMedia(hash)`, `getMedia(hash)`, `removeMedia(hash)`, `getMediaHashList()`, `sync(master)`, `isActive()`.

**Destructive-diff warning**: `syncAllMedia` diffs the provider's hash list against the library — any stored hash without matching library media **gets deleted**. Consequences:
- If your provider fetches its hash list remotely and the fetch fails, keep the previous list (returning empty would trigger deletion/full re-upload).
- Cancel any pending/debounced sync **before** `Engine.destroy()` — a timer firing during teardown diffs an emptying library against storage and deletes payloads still referenced.
- Bind providers to the real project id from the start (pass it into the constructor); the SDK initializes storage before deserializing and would otherwise use its temporary empty-document id.

## Registering non-media assets

```typescript
await library.addFilter({ id, name, lutUrl, serializable: true });
await library.addEffect({ id, name, fragmentSrc, properties: {}, serializable: true });
await library.addTransition({ id, name, transitionSrc, serializable: true });
const subtitlesId = library.addSubtitles(subtitles);
```

`serializable: false` assets are *not* saved into the project. After `Engine.deserialize`, the SDK reports them via the init hook — re-register there:

```typescript
await Engine.getInstance().init({
  onSetupLibrary: async ({ missingEffects, missingFilters, missingTransitions, missingFonts }) => {
    for (const fx of missingEffects) {
      const def = await fetchEffect(fx.id, fx.provider);
      await Engine.getInstance().getLibrary().addEffect({ ...def, serializable: false });
    }
    // same for filters/transitions; fonts via FontRegistry
  },
});
```

Cleanup helpers: `removeUnusedMedia()`, `removeUnusedSubtitles()`, `removeUnusedEffects()`, `removeUnusedFilters()`, `removeUnusedTransitions()`, `removeUnusedAssets()`.

Rendley's public LUT filter pack: manifest `https://cdn.rendleysdk.com/sdk/assets/filters/filters.json`, LUT at `filtersRoot + entry.path + "lut.png"`.
