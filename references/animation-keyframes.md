# Animation & Keyframes

Two systems exist; **prefer `clip.propertyAnimator`** (keyframes, since 1.15.0). `clip.animationController` is the older preset in/out/loop system — use it only for canned entrance/exit animations.

## PropertyAnimator (keyframes)

Keyframe times are **clip-local seconds** (0 = clip's visible start), frame-aligned to the timeline grid.

```typescript
const pa = clip.propertyAnimator;

// two keyframes = linear interpolation
pa.addKeyframe("positionX", 0, 100);
pa.addKeyframe("positionX", 2, 1600);

// bezier easing via handles (0..1 normalized space)
pa.addKeyframe("positionX", 0, 100,
  { time: 0.33, value: 0 },   // handleIn
  { time: 0.66, value: 1 });  // handleOut

// hold keyframe (step, no interpolation) — e.g. text typing effects
pa.addKeyframe("text", 0.5, "Hel", undefined, undefined, true);

// edit / move / remove / inspect
pa.updateKeyframe("positionX", 2, { value: 700 });
pa.moveKeyframe("positionX", 2, 2.5);
pa.duplicateKeyframe("positionX", 2, 3);
pa.removeKeyframeAtTime("positionX", 0);
pa.removeTrack("positionX");   pa.clear();          // clear(property?) — all tracks if omitted
pa.hasTrack("positionX");      pa.getTrack("positionX")?.keyframes;
pa.getKeyframeAtTime("positionX", 2);
pa.getKeyframesBetween("positionX", 0, 5);
pa.getNextKeyframe("positionX", 1); pa.getPrevKeyframe("positionX", 1);
pa.getAllKeyframeTimes();      pa.getAnimatedProperties();
pa.evaluateProperty("positionX", 1.5);              // sample without applying

// snapshot the current live value as a keyframe (record-mode UIs)
pa.recordProperty("positionX", timeline.currentTime - clip.getStartTime());
```

### Animatable keys

All clips: `positionX/Y` + `position`, `scaleX/Y` + `scale`, `rotation`, `alpha`, `cropLeft/Top/Right/Bottom` + `crop`, `cropOffsetX/Y` + `cropOffset`, `zoomX/Y` + `zoom`, `cornerRadiusTL/TR/BR/BL` + `cornerRadius`.
TextClip adds: `text, color, fontSize, letterSpacing, lineHeight, strokeColor, strokeThickness, dropShadow*` (**don't** keyframe `fontSize` — animate `scale`). ShapeClip adds fill/stroke/shadow/star properties. Discover per-clip: `pa.getRegisteredProperties()`.

### Compound tracks (AE-style)

`position`, `scale`, `crop`, `cropOffset`, `zoom`, `cornerRadius` are compounds linked to their component tracks:

```typescript
pa.splitTrack("position");        // edit positionX / positionY independently
pa.canMergeTrack("position") && pa.mergeTrack("position");
pa.isSplit("position");
```

### Effect / filter / custom properties

```typescript
const blur = clip.addEffect("builtin-blur", { strength: 0 });
pa.addKeyframe(`effect:${blur.getId()}:strength`, 0, 0);
pa.addKeyframe(`effect:${blur.getId()}:strength`, 1, 16);

const filter = clip.addFilter(libraryFilterId);
pa.addKeyframe(`filter:${filter.getId()}:intensity`, 0, 0);

// custom clips register their own animatable properties:
pa.registerProperty({
  key: "amplitude",
  type: PropertyDescriptionTypeEnum.NUMBER,
  get: () => this.amplitude,
  set: (v) => (this.amplitude = v),
});
```

### Initial values

The value a property returns to outside/without keyframes:

```typescript
pa.setInitialPropertyValue("positionX", 0);
pa.getInitialPropertyValue("positionX");
```

### Common recipes

- **Fade in/out**: keyframe `alpha` 0→1 at the start, 1→0 near the clip end.
- **Ken Burns**: keyframe `zoom` + `cropOffset` (keeps selection handles stable, unlike scaling).
- **Typewriter text**: hold keyframes on `text` with successive substrings.

Changes emit `clip:keyframe:changed {clipId, property?}`. High-frequency keyframe evaluation also fires `clip:style:updated` storms — debounce autosave and UI reactions accordingly.

## AnimationController (legacy in/out/loop presets)

```typescript
import { AnimationTypeEnum, AnimationSpaceEnum, EasingEnum } from "@rendley/sdk";

clip.animationController.setAnimation(AnimationTypeEnum.IN, {
  name: "Slide + Fade",
  propertyAnimations: [
    { property: "positionX", keyframes: [
      { time: 0, value: -1920, easing: EasingEnum.CubicOut, space: AnimationSpaceEnum.RELATIVE_ADDITIVE },
      { time: 1, value: 0, space: AnimationSpaceEnum.RELATIVE_ADDITIVE },
    ]},
    { property: "alpha", keyframes: [
      { time: 0, value: 0, space: AnimationSpaceEnum.ABSOLUTE },
      { time: 1, value: 1, space: AnimationSpaceEnum.ABSOLUTE },
    ]},
  ],
});
clip.animationController.setAnimationDuration(AnimationTypeEnum.IN, 0.8);
await clip.animationController.loadAnimation(AnimationTypeEnum.OUT, url);  // JSON AnimationData
clip.animationController.removeAnimation(AnimationTypeEnum.LOOP);
clip.animationController.setLoopCount(3);
```

`AnimationTypeEnum`: `IN | OUT | LOOP`. Spaces: `ABSOLUTE`, `RELATIVE_ADDITIVE`, `RELATIVE_MULTIPLICATIVE`, `PERCENTAGE`, `ADDITIVE_MULTIPLICATIVE_TO_RELATIVE`. Easing: 33 tween.js names (`linearIn` … `bounceInOut`). When durations don't fit the clip, priority is In → Out → Loop.

Both systems write through runtime-only animation offsets on `ClipStyle` (`setAnimationPositionOffset` etc.) — they never mutate the authored style values.
