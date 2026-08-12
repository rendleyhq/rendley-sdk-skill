# Clip types

`ClipTypeEnum`: `gif, image, svg, video, audio, text, html_text, shape, lottie, subtitles, adjustment, placeholder, custom`.

Two creation styles, both via `layer.addClip(...)`:
- **Options object** — `layer.addClip({ type?, mediaDataId?, startTime, duration?, ... })`. For media-backed clips the `type` is inferred from the media; duration is inferred for video/audio.
- **Constructed instance** — `layer.addClip(new LottieClip({...}))` (required for Lottie and SubtitlesClip).

Shared `ClipOptions`: `type, id, name, mediaDataId, subtitlesId, subtitlesOffset, startTime, duration, leftTrim, rightTrim, filters, effects, style, isVisible, wrapMode, blendMode`.

## Media-backed: video / audio / image / gif / svg

```typescript
const mediaId = await engine.getLibrary().addMedia("https://example.com/clip.mp4");
const clip = await layer.addClip({ mediaDataId: mediaId, startTime: 0 });          // type inferred
const img  = await layer.addClip({ mediaDataId: imageId, startTime: 0, duration: 5 });
```

**VideoClip** (`type: "video"`) — options add `volume, muted, playbackSpeed, perservePitch` (note SDK spelling), `volumeFadeInDuration, volumeFadeInCurve: FadeCurveEnum, volumeFadeOutDuration, volumeFadeOutCurve, freezeTime`.

```typescript
videoClip.setVolume(0.5); videoClip.setMuted(true);
videoClip.setVolumeFadeInDuration(1.0); videoClip.setVolumeFadeOutDuration(2.0);
videoClip.setPlaybackSpeed(2, /*preserveLeftBound*/ true, /*preserveTrimmedDuration*/ false);
// speed is positive only, range [0.25, 4] ([0.25, 2] on Safari); no reverse playback.
// After a speed change call timeline.adjustClipsLayout() — neighbors move by design.
videoClip.setPerservePitch(true);
videoClip.setFreezeTime(2.0);        // freeze-frame at source time; setFreezeTime() / removeFreezeTime() to clear
const png = await videoClip.extractFrameAsBase64Image({ mimeType: "image/jpeg", quality: 0.9 });
const audioClip = await videoClip.extractAudioClip();
const samples = videoClip.getAudioSamples(0);              // Float32Array[] (needs clipAudioStoreSamples)
videoClip.getFilmstripData(); videoClip.getFilmstripDataRange(start, end); // needs clipVideoStoreFilmstrip BEFORE add
```

**AudioClip** (`type: "audio"`) — same volume/fade/speed API; `hasSprite() === false` (no visual). **ImageClip** — `updateMediaData(newMediaId, { imageFitStyle: FitStyleEnum.OUTSIDE, toCropImage: true })` to swap the source. **GifClip** — animated; `setPlaybackSpeed(2)`, `setWrapMode(WrapModeEnum.REPEAT)` to loop. **SvgClip** — created automatically when the media is an SVG; re-rasterizes on scale so it stays crisp (up to 4096×4096).

## Text (`type: "text"`)

```typescript
const textClip = await layer.addClip({
  type: "text",
  text: "Hello World",
  startTime: 0,
  duration: 5,
  style: { fontSize: 120, color: "#FFFFFF", fontFamily: "Inter", fontWeight: "700" },
});
textClip.setText("New text"); textClip.getText();
```

Full `TextStyle` API in [text-subtitles-fonts](text-subtitles-fonts.md). Rule: `style.setFontSize(px)` for static sizing (re-rasterizes); `style.setScale()` for animation — never keyframe `fontSize`.

## HTML text (`type: "html_text"`)

```typescript
const clip = await layer.addClip({
  type: "html_text",
  htmlText: `<span style="background: linear-gradient(90deg,#f00,#00f); -webkit-background-clip: text; color: transparent;">Gradient</span>`,
  fonts: ["Inter"],   // families used — must ALSO be registered in FontRegistry
  startTime: 0,
  duration: 5,
});
clip.setHtmlText("<span>Updated</span>");
```

## Shape (`type: "shape"`)

```typescript
import { ClipTypeEnum, ShapeTypeEnum } from "@rendley/sdk";

const shape = await layer.addClip({
  type: ClipTypeEnum.SHAPE,
  shape: ShapeTypeEnum.RECTANGLE,   // rectangle | ellipse | circle | triangle | star | polygon | bezier
  startTime: 0,
  duration: 5,
  style: { fillColor: "#6d6ff2", strokeColor: "#FFFFFF", strokeWidth: 4, width: 600, height: 300 },
});
shape.style.setCornerRadius([40, 40, 40, 40]);
```

`ShapeStyle` extras: `setFillColor/setHasFill/setFillGradient(ShapeGradient|null)`, `setStrokeColor/Width/Alpha/setStrokeGradient`, shadow (`setHasShadow`, `setShadowColor/Blur/setShadowOffset(x, y)` — note the SDK stores shadow as an `[x,y]` offset and defaults every shadow field to zero, so enabling shadow without setting fields renders nothing), star (`setNrPoints/setInnerRadius/setOuterRadius`), rounded rect (`setRectRadius`), polygon/bezier (`setPoints`/`setBezierNodes`, `null` entries separate sub-shapes). Prefer shape clips over uploading rectangle/circle images — cheaper and crisper.

## Lottie (constructed, not options)

```typescript
import { LottieClip, WrapModeEnum } from "@rendley/sdk";

const lottie = new LottieClip({
  dataUrl: "/anims/data.json",
  assetsUrl: "/anims/assets",        // optional, inferred from dataUrl
  propertiesUrl: "/anims/properties.json", // optional, enables setProperty()
  startTime: 0,
  wrapMode: WrapModeEnum.CLAMP,
});
await layer.addClip(lottie);

lottie.setProperty("titleColor", "#FF0000");     // via propertiesUrl definitions
lottie.replaceText("Title 01/Text", "Hello");
lottie.replaceFillColor("path", [1, 0, 0]);
lottie.replaceImage("Title 01/Image 01", url);   // not officially supported
lottie.setPlaybackSpeed(2);
lottie.replaceAnimationData(newJson);            // does NOT serialize
```

## Adjustment (`type: "adjustment"`) — affects everything below it

```typescript
const adjLayer = timeline.createLayer();  // must be ABOVE the layers it should affect
const adj = await adjLayer.addClip({ type: ClipTypeEnum.ADJUSTMENT, startTime: 0, duration: 6 });
adj.addEffect("builtin-blur", { strength: 16 });
```

## Placeholder (`type: "placeholder"`) — async/stock media

```typescript
const clip = await layer.addClip({ mediaDataId, type: "placeholder", startTime, duration });
engine.getLibrary().getMediaById(mediaDataId).addPlaceholderClip(clip.getId());
// SDK swaps in the real clip when the media reaches READY
```

Skip placeholder clips when splitting/exporting logic iterates clips — they're still loading.

## Subtitles clip

```typescript
const subtitlesClip = new SubtitlesClip({ subtitlesId });
await layer.addClip(subtitlesClip);
```

Rendering/styling is global via `SubtitlesManager` — see [text-subtitles-fonts](text-subtitles-fonts.md).

## Custom clips

```typescript
import { Engine, CustomClip, Pixi, ClipSchema, Zod } from "@rendley/sdk";

class PulseClip extends CustomClip {
  static TYPE = "pulse";
  constructor(options) {
    super(options);
    this.sprite = new Pixi.Sprite();
    this.graphics = new Pixi.Graphics();
    this.sprite.addChild(this.graphics);
  }
  update(currentTime) {
    super.update(currentTime);                       // always call super first
    const local = currentTime - this.getLeftBound(); // clip-local time
    /* draw into this.graphics */
  }
  destroy() { super.destroy(); this.graphics.destroy(true); }
}

// BEFORE Engine.init/deserialize, or saved projects can't restore instances:
Engine.getInstance().registerCustomClip(PulseClip, PulseClip.TYPE);
const clip = await layer.addClip({ type: PulseClip.TYPE, startTime: 0, duration: 6 });
```

Overridable hooks: `constructor(options)`, `async init(layerId)`, `update(currentTime)`, `serialize()`, `static deserialize(payload)`, `clone()`, `destroy()`, plus `getPropertiesDescription()` / `getProperty` / `setProperty` for inspector integration. Extend the serialization schema with `ClipSchema.extend({ myField: Zod.number().optional() })`. For heavy rendering, draw to an `OffscreenCanvas` in a Worker and blit into `this.sprite.texture`.
