# Rendley SDK — Agent Skills

LLM-ready reference skills for building with [`@rendley/sdk`](https://www.npmjs.com/package/@rendley/sdk), the browser-based video editing SDK. They give AI coding assistants (Claude Code, Cursor, Copilot, or any agent that can read files) accurate, curated knowledge of the SDK's API, patterns, and gotchas — distilled from the official docs, the SDK source, and production usage.

All examples are **TypeScript-first and fully JavaScript-compatible** (drop the type annotations; enums are runtime values).

## Structure

The skill is hierarchical: a lean `SKILL.md` routes to focused reference files, so an agent only loads what the task needs (progressive disclosure).

```
rendley-sdk/
├── SKILL.md                                  ← start here: mental model, golden rules, routing table
└── references/
    ├── engine-lifecycle.md                   Engine init, license, display/canvas, settings, teardown
    ├── media-library-storage.md              addMedia, MediaData lifecycle, hashing, persistence providers
    ├── timeline-layers.md                    playback, layers, move/trim/split/duplicate clips
    ├── clip-types.md                         all 13 clip types: video, audio, text, shape, lottie, custom…
    ├── styling-transforms.md                 position/scale/rotation, crop/zoom, bounds editing, hit testing
    ├── text-subtitles-fonts.md               TextClip, HTML text, captions/SubtitlesManager, FontRegistry
    ├── effects-filters-transitions-masks.md  shader effects, LUT filters, transitions, clip masks
    ├── animation-keyframes.md                PropertyAnimator keyframes + legacy in/out/loop presets
    ├── export-rendering.md                   export options, codecs, chunked output, progress, limits
    └── events-undo-serialization.md          event catalog, undo/redo idioms, serialize/deserialize
```

## Usage

**Claude Code** — copy (or symlink) the `rendley-sdk` folder into your project's skills directory:

```bash
mkdir -p .claude/skills
cp -r path/to/rendley-sdk/skills/rendley-sdk .claude/skills/
```

Claude discovers it automatically and loads the relevant reference files when you work on Rendley-related code.

**Cursor / Windsurf / other assistants** — keep the folder anywhere in your repo and reference it from your rules file (e.g. `.cursorrules`): *"When working with @rendley/sdk, first read `skills/rendley-sdk/SKILL.md` and follow its routing table to the relevant reference file."*

**Any LLM** — the files are plain Markdown. Paste `SKILL.md` plus the reference file matching your task into the context.

## Links

- Full API reference (TypeDoc): https://docs.rendley.com/sdk/api-reference/index.html
- Guides & documentation: https://docs.rendleysdk.com
- Website: https://rendley.com
