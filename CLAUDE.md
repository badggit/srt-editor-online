# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Online SRT subtitle editor - a single-page web application for editing SRT subtitle files with visual timeline manipulation.

## Architecture

Minimal framework approach with vanilla HTML/CSS/JS:

- **index.html** - main application (markup, styles, logic in one file)
- **server.js** - Node.js static file server
- **package.json** - npm scripts

### Core Components

1. **Text Editor Panel** (top section)
   - Textarea for raw SRT file editing
   - Auto-apply changes after 3 seconds of inactivity (debounced)
   - Bi-directional sync with timeline
   - Error label for parsing errors
   - Cursor moves to block start during drag/resize

2. **Timeline Panel** (bottom section)
   - Horizontal scrollable timeline (20 minutes total)
   - Visual blocks for each SRT subtitle segment
   - Block displays: text (truncated), CPS with color indicator
   - Horizontal scroll via mouse wheel
   - Zoom +/− buttons

3. **Toolbar Utilities** (timeline controls bar)
   - **Time Offset** — shift all blocks by specified time (+/−), format: `2:14,900`
   - **Renumber** — sort blocks by time and renumber sequentially (1, 2, 3...)

### Timeline Block Interactions

- **Drag** — move block left/right (preserves duration)
- **Resize left edge** — change start time
- **Resize right edge** — change end time
- **Click** — select block, highlight in editor
- **Snapping** — blocks snap to edges of other blocks
- Editor text updates in real-time during manipulation
- Overlapping blocks allowed

### CPS (Characters Per Second) Color Coding

| Color  | Condition |
|--------|-----------|
| Green  | ≤14 CPS   |
| Yellow | >14, <15  |
| Red    | ≥15 CPS   |

### Data Persistence

Auto-saves to localStorage (`srt-editor-content`) on every change.

## Configuration

All settings in `CONFIG` object (index.html, line ~267):

```javascript
CONFIG = {
    timelineDuration: 20 * 60,  // seconds
    basePixelsPerSecond: 20,
    minZoom: 0.25,
    maxZoom: 4,
    zoomStep: 0.25,
    cpsGreen: 14,               // ≤ green
    cpsRed: 15,                 // ≥ red
    debounceTimeout: 3000,      // ms
    minBlockDuration: 0.1,      // seconds
    snapThreshold: 0.2,         // seconds
}
```

## Development

```bash
npm run dev    # with file watcher (Node 18+)
npm start      # without watcher
```

Server runs at http://localhost:3000 (configurable via `PORT` env).

Alternative: open `index.html` directly in browser.

## SRT Format Reference

```
1
00:00:01,000 --> 00:00:04,000
First subtitle text

2
00:00:05,500 --> 00:00:08,200
Second subtitle text
```

## Technical Constraints

- No external frameworks (vanilla HTML/CSS/JS)
- Single HTML file architecture
- Native DOM events for drag/resize
- Node.js server without dependencies
