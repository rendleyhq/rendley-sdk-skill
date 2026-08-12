# Effects, Filters, Transitions & Masks

**Two-level model everywhere**: a *definition* is registered in the Library (`EffectData`/`FilterData`/`TransitionData` with an id), an *instance* is attached to a clip or layer (`Effect`/`Filter`/`Transition` with its own instance id). Don't confuse the two ids.

## Effects (GLSL shaders, per-clip)

```typescript
// built-in — no registration needed
clip.addEffect("builtin-blur", { strength: 8 });

// custom
const libraryEffectId = await engine.getLibrary().addEffect({
  id: "my-effect",
  name: "My Effect",
  fragmentSrc,               // GLSL fragment shader
  properties: {},            // uniform defaults
  serializable: true,        // false ⇒ must re-register in onSetupLibrary after deserialize
});
const effect = clip.addEffect(libraryEffectId, { uAngle: 5.0 });

effect.setProperty("uAngle", 2.0); effect.getProperty("uAngle");
effect.getId();               // INSTANCE id — used for removal and keyframe track keys
clip.removeEffect(effect.getId());
clip.getEffects(); clip.getEffectById(id);
engine.getLibrary().getBuiltInEffectIds(); // getRegisteredEffectIds() / getAllEffectIds()
```

Built-in ids (all `builtin-*`): `adjustment, advanced-bloom, ascii, bevel, bloom, blur, bulge-pinch, chroma-key, color-overlay, color-replacement, cross-hatch, crt, dot, drop-shadow, emboss, glow, godray, hsl-adjustment, motion-blur, noise, old-film, outline, pixelate, radial-blur, reflection, rgb-split, shockwave, tilt-shift, twist, zoom-blur`.

Common property shapes: `builtin-blur {strength}` · `builtin-pixelate {size:[24,24]}` · `builtin-drop-shadow {color:[1,0,0], alpha, blur, offset:[10,10]}` · `builtin-adjustment {brightness, contrast, saturation, temperature, vibrance, gamma, hue, red, green, blue}` (multipliers default 1, additives 0) · `builtin-chroma-key {keyColor, similarity, smoothness, spill, lumaWeight}` · `builtin-rgb-split {red:[-10,0], green, blue}`.

Shader uniforms available: `uTime`, `uSampler`, `outputFrame`, `inputSize`, `resolution`, `inputPixel`, `inputClamp`.

Animate an effect property with keyframes using the track key `` `effect:${effect.getId()}:${property}` `` — see [animation-keyframes](animation-keyframes.md).

To affect *everything below*, put the effect on an adjustment clip on a layer above (see clip-types).

## Filters (LUT color grading, per-clip)

```typescript
const libraryFilterId = await engine.getLibrary().addFilter({
  id: "teal-orange", name: "Teal & Orange",
  lutUrl: "/luts/teal-orange.png",
  serializable: true,
});
const filter = clip.addFilter(libraryFilterId);
filter.setIntensity(0.5);
clip.removeFilter(filter.getId());
```

No built-in filters ship in the SDK; Rendley's public pack: manifest `https://cdn.rendleysdk.com/sdk/assets/filters/filters.json`, LUT at `filtersRoot + entry.path + "lut.png"`. Keyframe track key: `` `filter:${filter.getId()}:intensity` ``.

## Transitions (per-layer, between two adjacent clips)

```typescript
const libraryTransitionId = await engine.getLibrary().addTransition({
  id: "my-wipe", name: "Wipe",
  transitionSrc: shaderSrc,     // gl-transitions style GLSL
  properties: {},
  serializable: true,
});

const instanceId = layer.addTransition({
  startClipId: clipA.getId(),
  endClipId: clipB.getId(),     // must be ADJACENT clips on this layer
  inDuration: 1,
  outDuration: 1,               // both clamp to the clips' trimmed durations
  transitionId: libraryTransitionId,
});

const t = layer.getTransitionById(instanceId);
t.setProperty("uRadius", 8.0);
layer.removeTransition(instanceId);
layer.removeAllTransitionsByTransitionId(libraryTransitionId);
```

Shader contract: `vec4 transition(vec2 uv) { return mix(getFromColor(uv), getToColor(uv), progress); }`. Adding a transition that conflicts with an existing one replaces it. Events: `transition:added/removed/updated`, `transition:property:changed`.

## Masks (one clip masks another)

```typescript
import { MaskWrapModeEnum } from "@rendley/sdk";

const maskLayer = timeline.createLayer();
maskLayer.setVisibility(false);                 // or use hideMaskClip below
const maskClip = await maskLayer.addClip({ type: "shape", shape: "circle", startTime: 0, duration: 5 });

target.addClipMask(maskClip, { hideMaskClip: true, wrapMode: MaskWrapModeEnum.CLAMP }); // clamp | repeat | mirror
target.getMasks();                              // MaskFilter[]
target.removeClipMask(maskClip);                // takes the Clip INSTANCE, not an id
```

Maskable targets: video, image, gif, HTML text, Lottie. Mask cycles are rejected by the SDK. Since 1.16.0 masks are fully reference-based (clip-to-clip attachments resolved after layer updates).

**Cleanup gotcha**: when deleting a clip, the SDK detaches the *clip-as-mask-source* side automatically, but the clip's **own masks are yours to release** — call `removeClipMask` for each of `clip.getMasks()` before removing the clip. Events: `clip:mask:added/removed {clipId, id, maskClipId}`.
