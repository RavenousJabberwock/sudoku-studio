# Sudoku Studio PWA

A dependency-free HTML5 Sudoku progressive web app.

## Play Online

Visit [https://github.com/RavenousJabberwock/sudoku-studio/](https://ravenousjabberwock.github.io/sudoku-studio/)

## Run locally (requires Python or another locally installed web server)

Service workers require HTTP rather than opening `index.html` directly.

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Features

- Easy through Minimal (17-clue) difficulty
- Unique-solution puzzle generation; curated unique 17-clue puzzle with randomized symmetry/digit transformations
- Manual notes, auto candidates, and automatic candidate cleanup
- Undo/redo, hints, checking, pause, timer, mistake count
- Peer, box, and matching-number highlights
- Light, dark, system themes and four color palettes
- Optional ripple, placement glow, confetti, and sound
- Keyboard support and ARIA labels
- Autosave, local statistics, streak, best time
- Offline PWA installability via manifest and service worker

## Keyboard shortcuts

- 1–9: enter number or note
- N or Space: toggle notes
- Backspace/Delete/0: erase
- Arrow keys: move selection
- P: pause/resume
- Ctrl/Cmd+Z: undo; Shift+Ctrl/Cmd+Z: redo
