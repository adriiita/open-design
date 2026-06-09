---
name: vibe-life
description: Use Vibe Life for personal-brand content products that turn raw ideas and brand memory into publish-ready text, voice, avatar video, and HyperFrames-edited video.
user-invocable: true
---

# Vibe Life

## What's inside

- `README.md` - package guide, product overview, source references, preview manifest, and reuse workflow.
- `DESIGN.md` - canonical visual and product rules.
- `colors_and_type.css` - reusable color, typography, spacing, radius, border, shadow, and utility tokens.
- `preview/` - focused review cards for color, typography, spacing, components, and preserved assets.
- `assets/` - representative source visual assets copied from the linked evidence folder.
- `source_examples/` - copied high-signal source components from the evidence snapshots.
- `ui_kits/app/` - runnable app kit for a content-agent workspace.
- `context/` - source intake notes and immutable captured evidence.

No source `build/` runtime icon evidence was captured. If a future intake adds runtime icons, preserve them under root `build/` and update this skill and README.

## Source context

The package is based on `context/source-context.md` and the bounded local-code intake at `context/local-code/vl.md`. The source folder was `/Users/agniiiva/Adrita/open-design/vibe-life-design/vl`.

Primary evidence:

- `context/local-code/vl/files/DESIGN.md`
- `context/local-code/vl/files/styles.css`
- `context/local-code/vl/files/nav.jsx`
- `context/local-code/vl/files/hero.jsx`
- `context/local-code/vl/files/features.jsx`
- `context/local-code/vl/files/vibe-picker.jsx`
- `context/local-code/vl/files/whatis.jsx`

## When to use this skill

Use this skill when generating:

- Multi-agent content studio interfaces.
- Brand-memory and raw-idea composer flows.
- Text/voice/avatar/HyperFrames generation dashboards.
- Draft review, publish queue, and content package surfaces.
- Marketing or onboarding pages for a personal-brand content company.

Do not use it for generic enterprise dashboards, unrelated ecommerce, or products that require a stark monochrome/technical brand.

## How to use

1. Read `README.md` for the package overview and preview manifest.
2. Read `DESIGN.md` for the canonical rules.
3. Load `colors_and_type.css` into the artifact before writing product UI.
4. Review the focused cards in `preview/`.
5. Inspect `ui_kits/app/` for a runnable workspace shell and role-based components.
6. Inspect `assets/` and `source_examples/` before inventing brand marks, motifs, or component patterns.
7. Build real product modules: agent cards, brand memory, composer, output preview, review actions, and publish queue.
8. Keep the warm paper/ink/sticker visual language intact while adapting content to the user brief.

## Design Highlights

- Warm cream-paper canvas with near-black ink text and 1.5px outlines.
- Space Grotesk display/body, Instrument Serif italic accents, JetBrains Mono labels.
- Hard 2-3px sticker shadows instead of generic soft card shadows.
- Pill navigation, pill chips, rounded content cards, and large-radius work areas. Use the shared `--od-pill-*` sizing tokens for 999px pills so long mono labels stay inside the capsule instead of escaping.
- Agent color roles: moss for text, butter for voice, sky for avatar/video, plum for HyperFrames edit.
- Light workspaces use a source-backed page composition: oversized editorial lockups, one italic serif word, peach/butter pill highlights, rounded gradient stages, dotted ink texture, black ribbon breaks, one large lower anchor card, quieter companion cards, asymmetric small decks, and designed long-text lanes so whitespace feels authored rather than empty.
- Spacing should use semantic roles before raw scale values: `--od-section-pad` for authored stage breathing, `--od-lane-gap` for major workspace columns, `--od-module-gap` for related cards, and `--od-compact-row-gap` for dense agent rows.
- Dark preview theaters use the source-backed picker pattern: rounded ink theater, inset dark menu, butter active selection, muted color stage, dotted texture, and sanctioned gradient tokens for calm selected output states.
- Calm live motion: pulse dots, gentle agent bars, slow preview transitions.
- Product vocabulary: Brand Memory, Raw Idea, Draft Package, Voice Take, Avatar Scene, HyperFrames Cut, Publish Queue.

## Guardrails

- Do not emit generic AI gradient pages.
- Do not use emoji rows as icons.
- Do not remove ink outlines from light cards.
- Do not invent metrics or content counts.
- Do not expose design controls in end-user artifacts.
- Do not replace preserved assets with inline placeholder drawings when files exist.
