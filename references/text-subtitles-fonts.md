# Text, Subtitles & Fonts

## TextClip

```typescript
const textClip = await layer.addClip({
  type: "text",
  text: "Hello World",
  startTime: 0,
  duration: 5,
  style: { fontSize: 120, color: "#FFFFFF", fontFamily: "Inter", fontWeight: "700" },
});
textClip.setText("Updated"); textClip.getText();
```

`TextStyle` setters (each has a getter): `setColor`, `setFontSize`, `setFontFamily`, `setFontWeight("700")`, `setFontStyle`, `setTextAlign`, `setLineHeight(1.5)`, `setLetterSpacing(2)`, `setPadding(10)`, `setWordWrapWidth(px | null)`, `setBackgroundColor("#0000FF" | null)`, `setStrokeColor("#000000")`, `setStrokeThickness(2)`, `setDropShadow(true)`, `setDropShadowColor/Alpha/Blur/Distance/Angle`.

Rules: `setFontSize` for static sizing, `style.setScale()` for animation (never keyframe fontSize). Keyframeable text extras: `text, color, fontSize, letterSpacing, lineHeight, strokeColor, strokeThickness, dropShadow*` — hold-keyframes on `text` give letter-by-letter typing effects.

## HtmlTextClip

```typescript
const clip = await layer.addClip({
  type: "html_text",
  htmlText: `<span style="...">Rich text</span>`,
  fonts: ["Inter"],       // families used inside the HTML
  startTime: 0, duration: 5,
});
clip.setHtmlText("<b>new</b>"); clip.getHtmlText();
```

Fonts listed in `fonts` must **also** be registered in the FontRegistry (below) or the canvas renders a fallback.

## Subtitles: data model

`Subtitles` is a Library asset; `SubtitlesClip` places it on the timeline; `SubtitlesManager` styles and renders it globally.

```typescript
import { Subtitles, SubtitlesClip } from "@rendley/sdk";

const subtitles = new Subtitles({
  textBlocks: [
    { text: "Hello", time: 0, duration: 1 },
    { text: "beautiful world", time: 1, duration: 2,
      wordTimings: [{ time: 1.0, duration: 0.6 }, { time: 1.7, duration: 0.9 }] }, // honored only if length == word count
  ],
});
const subtitlesId = engine.getLibrary().addSubtitles(subtitles);

const clip = new SubtitlesClip({ subtitlesId });
await layer.addClip(clip);
```

From SRT: `engine.getSubtitlesManager().convertSRTToSubtitles(srtContent)` — but **sanitize imported blocks** (SRT files can have out-of-order or overlapping entries; sort by time and clamp overlaps before adding).

Editing blocks: `subtitles.getTextBlocks()`, `addTextBlock(block, index?)`, `updateTextBlock(index, { time })`, `removeTextBlock(index)`, `setTextBlocks(blocks)`, `fitDurationToBlocks()`. Lookup: `clip.getSubtitlesId()`, `library.getSubtitlesById(id)`, `timeline.getClipsBySubtitlesId(id)`.

Attach subtitles to media clips instead of a dedicated clip: `clip.setSubtitles(subtitlesId, offset)`, `clip.setSubtitlesOffset(0.5)`; across many clips `timeline.setSubtitles(subtitlesId, 0, [clipIdA, clipIdB])`.

Good ASR→blocks chunking defaults (production-tuned): max 5 words / 20 chars / 3 s per block, hard caps 10 words / 50 chars; avoid ending blocks on function words.

## SubtitlesManager: global styling

Style is **project-wide**, not per-clip:

```typescript
const sm = Engine.getInstance().getSubtitlesManager();

sm.setMainTextStyle({
  fontSize: 20, color: "#FFFFFF", fontFamily: "Roboto", fontWeight: "bold",
  strokeColor: "#000000", strokeThickness: 2,
  backgroundColor: "#000000", backgroundPadding: 8, backgroundCornerRadius: 6,
  dropShadow: true, dropShadowColor: "#000000", dropShadowAlpha: 0.6, dropShadowBlur: 4,
});
sm.setHighlightedTextStyle({ fontWeight: "bold", color: "#FFFF00" });
sm.setHighlightEnabled(true);
sm.setHighlightAnimation("wiggle", 0.6);   // HighlightAnimationEnum: none | pop | pop_rotate | wiggle
sm.setTextMode("partial");                  // "full" | "partial" (karaoke-style reveal)
sm.setPosition(540, 1600);
sm.setScale(1.2);
```

Second signature: `setMainTextStyle(patch, /*reset*/ true)` replaces instead of merging.

**Word-wrap gotcha**: a style that sets fonts/colors but no layout lets text run edge-to-edge and overflow the frame. Always set:

```typescript
sm.setMainTextStyle({ wordWrap: true, wordWrapWidth: engine.getDisplay().getResolution()[0] * 0.8 });
```

Related settings: `settings.setSubtitlesScaleOnResize(b)`, `setSubtitlesAutoWrapOnResize(b)`. Events: `subtitles:main-style:updated`, `subtitles:highlighted-style:updated`, `subtitles:content:updated {subtitlesId}`, `subtitles:textblock:added/removed/updated {subtitlesId, index}`, `subtitles:transform:updated`, `subtitles:text-mode:updated`.

## FontRegistry

```typescript
const fonts = Engine.getInstance().getFontRegistry();
await fonts.loadFromCssUrl("Bebas Neue", "https://fonts.googleapis.com/css2?family=Bebas+Neue"); // Google-style CSS
await fonts.loadFromUrl("BrandFont", "https://cdn.example.com/brand.woff2");                      // direct file
fonts.isFontLoaded("Inter", "400");
```

**Two-registry trap**: `document.fonts` (DOM, used for HTML previews) and the SDK's canvas registry are separate. A family visible in a DOM preview may still render as fallback on the canvas — treat a font as "loaded" only when the **SDK registry** has it. Load fonts before setting `fontFamily` on styles, and load project fonts before `Engine.deserialize`. Missing fonts after deserialize surface in `onSetupLibrary`'s `missingFonts: { family, weight? }[]` — group by family and load each family once with all weights.

Events: `font:added`, `font:removed`, `font:error`.
