# SRT Editor

A browser-based SRT subtitle editor with visual timeline manipulation.

## Features

- **Visual Timeline** — drag and resize subtitle blocks on a timeline
- **Real-time Sync** — changes in timeline instantly reflect in text editor and vice versa
- **CPS Indicator** — color-coded characters-per-second display (green/yellow/red)
- **Block Snapping** — blocks snap to edges of adjacent blocks
- **Time Offset** — shift all subtitles by a specified time (+/−)
- **Renumber** — sort and renumber all blocks sequentially
- **Auto-save** — content persists in localStorage
- **Zoom** — adjustable timeline scale

## Quick Start

```bash
npm run dev
```

Open http://localhost:3000

Or just open `index.html` directly in your browser.

## Usage

1. Paste your SRT content into the text editor (top panel)
2. Wait 3 seconds for auto-apply, or changes sync automatically
3. Use the timeline (bottom panel) to:
   - **Drag blocks** — move subtitles in time
   - **Resize edges** — adjust start/end times
   - **Click blocks** — select and highlight in editor
4. Use toolbar utilities:
   - **+/−** zoom buttons to scale timeline
   - **Time input + −/+** to offset all blocks (e.g., `2:14,900`)
   - **1,2,3** button to renumber blocks

## CPS Color Coding

| Color  | CPS Value |
|--------|-----------|
| Green  | ≤ 14      |
| Yellow | > 14, < 15|
| Red    | ≥ 15      |

## Time Input Format

For the time offset utility:
- `2:14,900` — 2 min 14 sec 900 ms
- `2:14.900` — same (dot instead of comma)
- `14,500` — 14 sec 500 ms
- `30` — 30 seconds

## Tech Stack

- Vanilla HTML/CSS/JavaScript
- No dependencies
- Single HTML file architecture
- Node.js static server (optional)

## License

MIT
