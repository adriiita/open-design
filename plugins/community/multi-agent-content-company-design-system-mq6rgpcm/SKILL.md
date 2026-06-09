# multi-agent content company Design System

> Category: Custom  
> Surface: web product, workspace UI, content generation flows  
> Source basis: `context/source-context.md`, bounded local intake at `context/local-code/vl.md`, captured tokens/components under `context/local-code/vl/files/`, preserved assets under `assets/`.

## 1. Product Context

This design system is for a multi-agent content company that turns raw ideas and persistent brand context into publish-ready personal-brand content across text, voice, avatar video, and HyperFrames-edited video.

The primary product surface is a creation workspace: users bring an idea, select or invoke specialist agents, review generated drafts, and ship content packages across formats. The evidence source was a warm, zine-like VibeLife interface with cream paper surfaces, ink outlines, pill navigation, sticker shadows, hand-drawn motifs, and a friendly operating-system mood. This system adapts those real rules to a creator-agent product: approachable, editorial, tactile, and capable, without becoming generic SaaS chrome.

Core surfaces:

- Workspace shell with agent rail, project context, and output preview.
- Prompt/composer flow for raw ideas, brand memory, and generation instructions.
- Multi-agent status modules for text, voice, avatar video, and HyperFrames edits.
- Review cards for drafts, clips, voice takes, and publish-ready packages.
- Marketing/onboarding surfaces that explain persistent brand context and agent collaboration.

## 2. Visual Theme and Atmosphere

The system should feel like a warm editorial studio with a friendly little operating system inside it. It is not dark dev-tool chrome and not pastel AI slop. The canvas is warm paper, the structure comes from firm ink outlines, and content modules feel hand-placed through small rotations, pill labels, flat sticker shadows, and carefully controlled accent fills.

Use tactile evidence from the source:

- Cream-paper world: `#f3ecd9`, `#ece2c9`, `#faf6ec`.
- Near-black ink for text, outlines, inverse panels, and product gravity: `#161513`.
- 1.5px ink borders on light surfaces.
- Flat 2-3px hard shadows, not blurred card shadows.
- Pill navigation, pill chips, rounded cards, and large-radius work areas.
- Italic serif accents for human/editorial emphasis.
- Mono uppercase labels for agent state, timestamps, modes, and metadata.

The product-specific metaphor is "content studio OS": agents are collaborators, brand context is memory, outputs are packages, and each generation state is visible and reviewable.

## 3. Color

Use `colors_and_type.css` as the reusable token source. Do not invent a separate palette.

### Foundation

- `--od-bg / --cream`: `#f3ecd9` primary app canvas.
- `--od-bg-deep / --cream-deep`: `#ece2c9` embedded wells and secondary surfaces.
- `--od-surface / --paper`: `#faf6ec` cards, pills, nav, editors.
- `--od-fg / --ink`: `#161513` primary text, borders, inverse surfaces.
- `--od-muted / --ink-soft`: `#2a2622` secondary copy and dense labels.
- `--od-line / --line`: `#1b1a18` heavy outline and hard shadow color.

### Accents

- `--od-accent / --peach`: `#f0a87a` primary friendly action and editorial warmth.
- `--od-accent-strong / --peach-warm`: `#e88c5a` urgent editorial punctuation, not error.
- `--od-agent-text / --moss`: `#5b7a4a` text agent, calm generation state, confirm action hover.
- `--od-agent-voice / --butter`: `#f0c860` selection, voice agent, active generation highlight.
- `--od-agent-video / --sky`: `#b8c8d8` video/avatar surface and cool preview counterweight.
- `--od-agent-edit / --plum`: `#6b4a7a` HyperFrames edit state and twilight review.

### Semantics

Color is not used alone. Every accent module needs a label, icon/glyph, border, or state text. Avoid default traffic-light semantics unless the copy names the state.

- Success/ready: moss fill or moss text with explicit "Ready".
- Warning/needs review: butter fill with ink text and explicit review copy.
- Error/blocked: peach-warm outline/fill with direct blocked copy.
- In-progress: animated mono label plus pulse dot; no spinner-only states.

### Light Surfaces

Light surfaces should feel intentionally composed, not like empty cream whitespace with cards dropped on top. The source's general surface uses oversized editorial type, one italic serif word, peach/butter pill highlights, a large rounded gradient stage, dotted ink texture, a black ribbon band, asymmetric small decks, long-text reading lanes, and a few saturated note blocks. Carry that posture into product workspaces.

Light color behavior:

- Use `--od-light-wash` as the broad page atmosphere, `--od-light-hero-stage` for large review/hero stages, and `--od-light-stage` for smaller workspace wells.
- Use `--od-light-ribbon` for full-width black editorial rhythm bands and `--od-light-highlight` / `--od-light-highlight-peach` for pill-highlight words inside large headings.
- Use `--od-light-paper-stack`, `--od-light-reading-lane`, and `--od-light-deck-surface` for long reading lanes, notes, and small output decks that need more depth than flat paper.
- Use `--od-light-note-*` for compact notes and `--od-light-feature-peach`, `--od-light-feature-moss`, `--od-light-feature-butter`, `--od-light-feature-sky`, `--od-light-feature-cream`, and `--od-light-feature-mist` for feature/deck blocks. Pair one large anchor card with smaller companion cards; avoid making every lower card huge, all-caps, and equally loud.
- Use `--od-texture-ink-dots` sparingly on large light stages, masked or softened so it reads as material texture, not decoration.
- Shape whitespace with giant type, stage bands, ribbon breaks, stacked cards, rotated notes, compact metadata, and calm reading lanes; avoid three equal panels floating in a blank cream field or bottom sections where labels, headings, and decks all compete at the same scale.

### Dark Surfaces

Use dark ink surfaces sparingly for live generation consoles, output preview theaters, color/gradient pickers, and footers. Dark surfaces should feel like the source's dark-side picker: a large rounded ink theater, an inset dark menu, cream display type, one wide selected butter row, and a broad muted color stage with dotted texture. The color belongs mostly to the selected stage, not scattered decoration, so the result feels rich and calm instead of flat black or generic neon.

Dark color behavior:

- Base: `--od-dark-bg`, `--od-dark-theater`, `--od-dark-menu`, `--od-dark-surface`, `--od-dark-surface-soft`, `--od-dark-fg`, `--od-dark-muted`.
- Borders: `--od-border-dark`, `--od-dark-border-strong`; no mid-gray panels.
- Glow budget: peach, moss, butter, sky, or plum glows may appear inside or behind the selected stage, but keep them soft and localized.
- Gradient stage tokens: `--od-gradient-soft-morning`, `--od-gradient-deep-work`, `--od-gradient-golden`, `--od-gradient-edit`, `--od-gradient-wind-down`, `--od-gradient-paper-only`, `--od-gradient-tiny-joy`, plus the older broad tokens when a preview needs more energy.
- Selection: active color/gradient choices use butter fill with ink text, a hard black shadow, a round swatch, and a concrete state label.

## 4. Typography

The source evidence defines three voices:

- Display/body: `"Space Grotesk", system-ui, sans-serif`.
- Editorial accent: `"Instrument Serif", "Times New Roman", serif`, always italic.
- Metadata/code: `"JetBrains Mono", ui-monospace, monospace`.

If remote fonts are unavailable, fallbacks are acceptable, but keep the three-role split. Never italicize the display sans; italic emphasis must use the serif accent.

### Type Roles

- Hero/title: 72-180px equivalent for marketing or large landing surfaces, tight tracking, short lines.
- Workspace heading: 32-48px, tight tracking, one clear noun phrase.
- Section heading: `clamp(40px, 6vw, 80px)` for reviewable presentation surfaces.
- Card heading: 22-32px, 1.05 leading.
- Body: 15-17px, 1.45-1.6 leading.
- Deck/lead copy: 22px.
- Mono labels: 10-12px, uppercase, 0.12-0.24em tracking.

Use italic serif for one human word in a headline, pull quote, or generated voice note. Do not use it for long body copy or system labels.

## 5. Spacing, Radius, Border, and Shadow

### Spacing

- Container max: 1320px.
- Container gutters: 32px desktop, 20px tablet, 16px mobile.
- Section padding: 96px standard, 120px for major editorial breaks.
- Grid gap: 24px.
- Card padding: 24-28px.
- Compact workspace modules may use 12-16px internal rows but must keep 24px between major regions.
- Prefer role tokens over raw numbers in product work: `--od-section-pad`, `--od-section-pad-major`, `--od-lane-gap`, `--od-module-gap`, and `--od-compact-row-gap`. This keeps the approved light/dark/radius previews consistent: broad editorial stages breathe, workspace lanes stay related, and dense agent rows do not drift apart.

### Radius

- Pills: 999px for nav, chips, buttons, agent tags, and status labels. Treat pills as content-aware horizontal controls: use `--od-pill-min-height`, `--od-pill-pad-x`, and `--od-pill-pad-y`, center the label, and allow long mono labels to wrap inside the capsule instead of overflowing.
- Small controls: 14px.
- Cards/modules: 20-24px.
- Work areas and hero stages: 32px.
- Large CTA/editorial bands: 48px.

### Borders

- Light surfaces: `1.5px solid var(--od-fg)`.
- Dark surfaces: `1px solid rgba(243,236,217,0.18)`.
- Avoid hairline-only light cards; the ink outline is a signature.

### Shadows

- Sticker/nav: `0 2px 0 var(--od-fg)`.
- Cards: `0 3px 0 var(--od-fg)`.
- Soft shadows are only for dimensional content previews, bubbles, media theaters, or generated avatar/video mockups. Do not use soft blur as the default card elevation.

## 6. Layout and Composition

Design as a real product workspace, not a long generated spec page.

### Workspace Layout

- Use a persistent left rail for projects, agents, or brand context.
- Use a central creation lane for prompt, messages, and draft review.
- Use a right output/inspector lane for selected artifacts, channels, and publish readiness.
- Keep each lane visibly bounded with ink borders and rounded shells.
- On mobile, convert the right inspector into a drawer or stacked review section; do not squeeze three columns.

### Content Rhythm

- Lead with one clear state: "Brand memory loaded", "Draft package ready", or "Agents composing".
- Use 2-4 agent cards at once, not a generic grid of capabilities.
- Each agent card needs role, state, current artifact, and next action.
- Output previews should look like content objects: post draft, voice take, avatar scene, HyperFrames cut, caption set.

### Responsive Behavior

- Desktop: three-lane workspace is allowed from 1180px upward.
- Tablet: two-lane layout, with agent rail collapsed into horizontal chips.
- Mobile: single column with sticky composer and collapsible agent states.
- Hit targets: 44px minimum.

## 7. Components

### Navigation

Use a sticky pill nav or app rail. Light nav surfaces use paper fill, ink border, and `0 2px 0` hard shadow. Active items invert to ink fill with cream text. Product navigation labels should be real user areas: Studio, Brand Memory, Agents, Library, Publish.

### Buttons

Primary buttons are ink-filled pills with cream text, uppercase mono label, and a leading bauble or dot when useful. Hover lifts by 2px. Secondary buttons are outlined pills that fill with paper or cream-deep on hover.

### Cards and Modules

Cards use paper or accent fills, 1.5px ink border, 20-24px radius, and flat hard shadow. Modules should be named by purpose: Brand Memory, Text Agent, Voice Agent, Avatar Agent, HyperFrames Editor, Draft Package, Publish Checklist.

### Inputs and Composer

Composer surfaces are rounded paper panels with a strong border and clear mode chips. Support multi-line prompts, brand context toggles, format chips, attach/reference actions, and a visible generate action. Placeholder copy should be specific to the product, not generic "Type something".

### Agent Status Cards

Each agent card includes:

- Agent name and format.
- Current state label: Listening, Drafting, Rendering, Reviewing, Ready, Blocked.
- One artifact-specific detail.
- One next action.

Use accent mapping consistently:

- Text Agent: moss.
- Voice Agent: butter.
- Avatar Agent: sky.
- HyperFrames Editor: plum.

### Output Review

Review modules should show real content structure: caption text, voice waveform-like bars, avatar scene card, edit timeline, publish checklist. Use honest placeholders only when a value is not known.

### Brand Assets

When source assets exist, load preserved files from `assets/`. Do not redraw source logos as inline placeholders. If no runtime `build/` folder exists in evidence, do not fabricate one.

## 8. Motion and Interaction

Motion should feel alive but calm.

- Hover lift: 200-250ms, `cubic-bezier(0.23, 1, 0.32, 1)` preferred for UI.
- Ambient pulse: 1.6s for live status dots.
- Output preview transitions: 600-1200ms for background/media state changes.
- Agent activity bars: 1-1.8s loops, gentle and asynchronous.
- Marquee/ribbon motion: slow, 30-40s if used.

Avoid anxious AI loading loops. Show named progress stages and visible outputs. Respect reduced motion by stopping ambient loops and preserving state changes.

## 9. Voice and Brand

Voice is clear, editorial, and product-specific. It should sound like a studio assistant with taste, not an enterprise dashboard.

Use terms:

- Brand Memory
- Raw Idea
- Draft Package
- Voice Take
- Avatar Scene
- HyperFrames Cut
- Publish Queue
- Agent Handoff
- Review Pass

Copy should be direct and concrete:

- "Brand memory loaded from 18 prior posts" only if such a number is sourced.
- "Brand memory loaded" if no number is known.
- "Voice agent is shaping a take" rather than "Generating audio".
- "Review the caption set" rather than "Optimize content".

Do not invent metrics, follower counts, conversion claims, or completion percentages.

## 10. Anti-patterns

- Do not use generic purple AI gradients.
- Do not use beige/peach washes unless grounded in the captured cream-paper palette.
- Do not use emoji feature icons.
- Do not use raw Lucide/Feather icon rows as the main visual language.
- Do not remove ink outlines from light cards.
- Do not use soft blurred shadows on every module.
- Do not make anonymous "Feature One" cards.
- Do not expose design-process controls, viewport switchers, or theme knobs in product UI.
- Do not collapse all agents into one generic assistant bubble.
- Do not ship monochrome gray SaaS pages.
- Do not use generated fake metrics.
- Do not combine every surface into one long page when separate screens are expected.

## 11. Source Evidence Map

- `context/local-code/vl/files/DESIGN.md`: original warm zine design notes, tokens, component rules, motion, iconography.
- `context/local-code/vl/files/styles.css`: concrete CSS implementation for nav, hero, cards, picker, buttons, and texture.
- `context/local-code/vl/files/nav.jsx`, `hero.jsx`, `features.jsx`, `vibe-picker.jsx`, `whatis.jsx`: source-backed component patterns.
- `source_examples/`: reusable copied source examples for future inspection.
- `assets/`: preserved representative visual assets from the linked source folder.
- `colors_and_type.css`: normalized package tokens for previews and UI kits.

## Provenance

Formalized by Open Design from candidate 0d25732a-8393-4e52-96f8-0a54a6953a6c.
