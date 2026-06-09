# App UI Kit

Runnable interface kit for Vibe Life.

## Structure

- `index.html` - browser entry that loads React, ReactDOM, Babel, `../../colors_and_type.css`, each component file, and renders `window.App`.
- `components/App.jsx` - app shell that composes the rail, assistant list, chat/workspace, messages, and composer.
- `components/Sidebar.jsx` - product navigation and brand-memory summary.
- `components/AssistantsList.jsx` - role-based text, voice, avatar, and HyperFrames agent cards.
- `components/ChatArea.jsx` - central workspace with brief header, message stream, and output preview.
- `components/MessageBubble.jsx` - reusable user/agent/review message module.
- `components/InputBar.jsx` - raw-idea composer with format chips and interactive draft action.

## Usage Workflow

1. Open `ui_kits/app/index.html` in the Design Files preview.
2. Use it as the reference shell for content-agent product screens.
3. Copy components into new prototypes when the user asks for a studio, dashboard, review queue, or generation workspace.
4. Keep `../../colors_and_type.css` loaded so tokens stay tied to the canonical design system.

## Design Notes

The kit translates the captured VibeLife evidence into a content-studio product:

- Cream paper canvas, paper cards, ink outlines, and hard sticker shadows.
- Space Grotesk UI copy with Instrument Serif human emphasis.
- JetBrains Mono for agent states, chips, and timestamps.
- Source-backed light composition: large hero stage, dotted texture, pill-highlight heading words, and color blocks that shape whitespace.
- Four agent roles mapped to system accents: Text Agent (moss), Voice Agent (butter), Avatar Agent (sky), HyperFrames Editor (plum).
- Real product modules: Brand Memory, Raw Idea, Draft Package, Output Preview, Publish Queue.

## Source Basis

Source evidence came from:

- `../../context/local-code/vl/files/DESIGN.md`
- `../../context/local-code/vl/files/styles.css`
- `../../context/local-code/vl/files/nav.jsx`
- `../../context/local-code/vl/files/features.jsx`
- `../../context/local-code/vl/files/vibe-picker.jsx`
- `../../source_examples/`

The component names are adapted to the requested multi-agent content product rather than copied from the original VibeLife app content.
