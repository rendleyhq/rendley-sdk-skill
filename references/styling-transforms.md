# Styling & transforms

Every clip with a sprite exposes `clip.style` (a `ClipStyle`, or subclass `TextStyle`/`ShapeStyle`/`SvgStyle`/`HtmlTextStyle`).

**Always go through the setters** (`setPosition`, `setScale`, …) — never assign style fields directly. Setters emit `clip:style:updated`, record undo, and invalidate the render cache; direct field writes render stale, break undo, and desync serialization.

## Coordinate system

Origin is **top-left of the composition**; position refers to the clip's anchor (center for most sprites). On a 1920×1080 canvas, `setPosition(960, 540)` centers the clip. Rotation is **radians**.

## Core transform API

```typescript
clip.style.setPosition(960, 540);        const [x, y] = clip.style.getPosition();
clip.style.setScale(1.5, 1.5);           const [sx, sy] = clip.style.getScale();
clip.style.setRotation(Math.PI / 8);     clip.style.getRotation();
clip.style.setAlpha(0.4);                clip.style.getAlpha();
clip.style.setSize(400, 200);            const [w, h] = clip.style.getSize();   // also getRawSize()
clip.style.setZIndex(2);                 // orders clips WITHIN a layer only; layers order via timeline.layersOrder
```

Size vs scale: `setSize` changes the layout box (re-rasterizes text/shapes/svg); `setScale` is a cheap transform — use scale for animation.

## Crop / zoom / crop offset

Available on video, image, and gif clips. Crop values are pixels from each edge in source space.

```typescript
clip.style.setCrop(0, 300, 0, 300);      // left, top, right, bottom (optional 5th arg updatePosition=true)
clip.style.getCrop();
clip.style.setCropOffset(20, -10);       // pan the source inside the crop window
clip.style.setZoom(1.4, 1.4);            // zoom inside the crop window
```

All are keyframeable (`cropLeft/Top/Right/Bottom`, `cropOffsetX/Y`, `zoomX/Y` + compound tracks) — a crop+zoom+offset keyframe combo gives Ken-Burns-style moves without touching position/scale (so selection handles stay put).

## Corner radius

```typescript
clip.style.setCornerRadius(60);                        // uniform
clip.style.setCornerRadius([60, 60, 0, 0]);            // TL, TR, BR, BL
clip.style.setCornerRadius([0.5, 0.5, 0.5, 0.5], true); // relative (0..1 of size) — 0.5 = pill/circle
```

## Fit helpers

```typescript
import { FitToScreenEnum } from "@rendley/sdk";
clip.style.fitToScreen(FitToScreenEnum.INSIDE, /*center*/ true, /*margin*/ 0); // INSIDE | OUTSIDE | STRETCH
clip.style.positionToCenter();
clip.style.scaleDownToFit();
```

## Blend & wrap modes (on the clip, not style)

```typescript
import { BlendModeEnum, WrapModeEnum } from "@rendley/sdk";
clip.setBlendMode(BlendModeEnum.SCREEN);   // NORMAL | ADD | SCREEN | MULTIPLY
clip.setWrapMode(WrapModeEnum.PING_PONG);  // CLAMP | REPEAT | PING_PONG | EMPTY — behavior outside media duration
clip.setVisible(false);
```

## Hit testing (canvas → clip)

```typescript
// per clip:
clip.hitTest({ cursorX, cursorY });                 // resolve overlaps by highest layer index yourself
// or engine-level:
engine.getDisplay().getClipIdByCursorPosition(x, y);
```

## Interactive bounds editing (resize/move/rotate gestures)

For read-only geometry: `clip.getBoundingInfo(): ClipBoundingInfo` (corners, size, rotation for drawing selection handles) and `clip.getBoundingCapabilities()` (what this clip type supports).

For gestures, use a `BoundsEditSession` — it batches the whole gesture into **one undo entry** and supports cancel:

```typescript
const session = clip.beginBoundsEdit();

// during pointermove:
session.resize("right", targetWidth, targetHeight, {
  mode: "auto",            // "auto" | "crop" | "scale" | "wrap"
  fixedPoint: "opposite",  // "anchor" | "center" | "opposite" | [x, y]
});
session.move(x, y);
session.rotate(radians, { snap: true });

// on pointerup:
session.commit();          // or session.cancel() to revert everything
session.isFinished();
```

Don't mix session edits with direct `clip.style.set*` calls mid-gesture; pick one path per gesture.

## Notes

- `getRegisteredProperties()` on `clip.propertyAnimator` lists everything animatable for that clip type.
- Animation-time offsets (`setAnimationPositionOffset` etc.) are runtime-only and never serialized — they're how the animation systems write values without disturbing the authored style.
- Text: never keyframe `fontSize`; keyframe `scale` instead (fontSize re-rasterizes every frame).
