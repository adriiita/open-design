# Vibe Life

Reusable Open Design package for Vibe Life, a system that turns raw ideas and persistent brand context into publish-ready personal-brand content across text, voice, avatar video, and HyperFrames-edited video.

## Product Overview

This system supports a creator workspace where specialist agents collaborate on a publishable content package. The expected UI includes a brand-memory panel, raw-idea composer, agent status rail, draft/review messages, and output previews for text, voice, avatar video, and HyperFrames edits.

The visual source comes from the linked local folder `/Users/agniiiva/Adrita/open-design/vibe-life-design/vl`, captured through the bounded local intake command documented in `context/local-code/vl.md`. The evidence shows a warm cream-paper interface, strong ink outlines, Space Grotesk display/body type, Instrument Serif italic accents, JetBrains Mono metadata labels, hard sticker shadows, pill navigation, rounded cards, ambient dotted textures, and playful CRT/worm/bean-smile motifs. This package adapts those concrete rules into a content-studio product system rather than copying the original daily-life app content.

## Source Context

- Setup and intake contract: `context/source-context.md`
- Local evidence note: `context/local-code/vl.md`
- Captured design tokens: `context/local-code/vl/files/DESIGN.md`
- Captured CSS implementation: `context/local-code/vl/files/styles.css`
- Captured component sources: `context/local-code/vl/files/*.jsx`
- Preserved visual assets: `assets/`
- Reusable source examples: `source_examples/`

No GitHub repositories were linked in the setup. No `context/.../files/build/...` runtime icon evidence was captured, so this package does not fabricate a root `build/` directory.

## Package Contents

- `DESIGN.md` - canonical design rules for product context, color, type, spacing, layout, components, motion, voice, and anti-patterns.
- `colors_and_type.css` - reusable CSS tokens, font bindings, and base utility classes.
- `SKILL.md` - agent-usable skill entry for future Open Design projects.
- `assets/` - representative source visual assets copied from the linked local folder.
- `build/` - not present because no runtime build/icon snapshot was captured in evidence.
- `fonts/` - not present because no local font files were captured; `colors_and_type.css` binds source-evidenced font families through a stylesheet import and fallbacks.
- `source_examples/` - substantive copied source components from the evidence snapshots.
- `preview/` - focused review cards for tokens, spacing, components, and assets.
- `ui_kits/app/` - runnable React/Babel app kit that composes role-based product components.
- `context/` - immutable intake evidence and provenance.

## Preview Manifest

- `preview/colors-primary.html` - Inspect the cream-paper foundation, ink outlines, and accent mapping for text, voice, avatar video, and HyperFrames agents. Demonstrates tokens from `colors_and_type.css` and source palette evidence from `context/local-code/vl/files/DESIGN.md`.
- `preview/colors-theme-light.html` - Inspect the source-backed light page composition: oversized editorial lockup, italic serif word, peach dot, rounded gradient hero stage, dotted ink texture, black ribbon band, pill-highlight headline word, one large lower anchor card, smaller companion cards, designed long-text lane, and related small output decks. Demonstrates `--od-light-wash`, `--od-light-hero-stage`, `--od-light-ribbon`, `--od-light-highlight`, `--od-light-reading-lane`, `--od-light-deck-surface`, feature/note color tokens, and the source-backed whitespace posture from `hero.jsx`, `whatis.jsx`, and `features.jsx`.
- `preview/colors-theme-dark.html` - Inspect the source-backed dark-side picker: large rounded ink theater, left menu, butter selected row, muted color stage, dotted texture, glass metadata pills, and click-to-change gradient states. Demonstrates `--od-dark-theater`, `--od-dark-menu`, selected-row behavior, and the dark stage gradients from `colors_and_type.css`.
- `preview/typography-specimens.html` - Inspect Space Grotesk, Instrument Serif italic, and JetBrains Mono roles. Demonstrates display hierarchy, editorial emphasis, body copy, and mono labels.
- `preview/spacing-tokens.html` - Inspect the approved spacing rhythm as a composed light workspace: oversized stage padding, black ribbon break, raw 4px scale, role-based section/lane/module/compact-row tokens, and a three-lane studio sample with smaller decklets. Demonstrates `--od-space-*`, `--od-section-pad`, `--od-section-pad-major`, `--od-lane-gap`, `--od-module-gap`, `--od-compact-row-gap`, responsive gutters, and workspace density.
- `preview/spacing-radius.html` - Inspect the radius hierarchy from small controls to cards, work areas, and content-aware pills. Demonstrates source-backed 14px, 20px, 24px, 32px, 48px, 999px pill shapes, and the shared `--od-pill-*` sizing tokens that keep long labels contained.
- `preview/spacing-shadows.html` - Inspect the hard sticker-shadow vocabulary and the limited soft media shadow. Demonstrates `--od-shadow-sticker`, `--od-shadow-card`, and `--od-shadow-media`.
- `preview/components-buttons.html` - Inspect primary, secondary, agent, and publish action buttons. Demonstrates pill controls, ink borders, mono labels, and hover/lift posture.
- `preview/components-inputs.html` - Inspect the raw-idea composer, format chips, brand-memory controls, and validation states. Demonstrates interactive controls for generation flows.
- `preview/components-agent-cards.html` - Inspect source-backed product modules for Text Agent, Voice Agent, Avatar Agent, and HyperFrames Editor. Demonstrates role-based cards and state labels.
- `preview/brand-assets.html` - Inspect preserved visual files from `assets/`, including logo and moodboard evidence. Demonstrates real copied files with `img` references, not redrawn placeholders.

Keep this manifest synchronized whenever `preview/*.html` changes.

## Reuse Workflow

1. Read `DESIGN.md` for the product posture and rules.
2. Load `colors_and_type.css` before writing previews, prototypes, or UI kits.
3. Inspect `preview/` for focused visual examples.
4. Inspect `ui_kits/app/` when building a content workspace, chat/composer, or agent review surface.
5. Inspect `source_examples/` when you need original source-backed implementation patterns.
6. Use `assets/` for preserved visual references. Do not redraw source assets when an actual file is available.

## Implementation Notes

- Keep the product UI reviewable and interactive. Generation inputs, copy actions, filters, and agent actions should work when the surface includes them.
- Use separate HTML files for distinct user-facing screens unless the user asks for one single page.
- Do not expose design-generation metadata, viewport selectors, or theme knobs inside end-user product UI.
- Do not invent performance metrics or source counts. Use honest placeholders when evidence does not provide a number.

## Provenance

Formalized by Open Design from candidate 1f448a90-1afe-44fd-968e-e734332f3b36.
