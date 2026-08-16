# NUMBOX Web Game

A polished, responsive, offline NUMBOX puzzle game built with React, TypeScript, and Vite.

## Features

- Classic 4×4 2048 gameplay
- Arrow keys, WASD, and touch/swipe controls
- Score and persistent best score
- Undo
- New Game
- Win and game-over states
- Keep playing after reaching 2048
- Sound effects toggle using Web Audio
- Light/dark theme
- Statistics
- Local persistence with localStorage
- Responsive mobile/tablet/desktop UI
- No backend and no external runtime API required

## Run locally

Requirements: Node.js 18+ recommended.

```bash
npm install
npm run dev
```

Then open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

The production files are emitted to `dist/`.

## Notes

This is an original implementation of the general 2048 puzzle mechanics and does not use the source code, branding, or visual assets of the linked website.


## Custom sound
The uploaded `fahhhhh.mp3` is bundled in `public/` and plays on every valid move while sound effects are enabled. The sound can be toggled from the speaker button/settings.
