# Cove Viewer

**Visualize your Cove.ai exports — no server, no setup.**

Cove.ai shut down after being acquired by Microsoft. If you exported your spaces, Cove Viewer lets you browse them again — full content canvas, search, dark mode — all in a single HTML file.

![Cove Viewer Demo](cove-viewer-demo.gif)

---

## Quick Start

1. **Download** `index.html` and `jszip.min.js` (keep them in the same folder)
2. **Open** `index.html` in any modern browser
3. **Drop** your Cove export `.zip` file onto the page

That's it. No install, no server, no dependencies.

---

## Features

| Feature | Description |
|---|---|
| **Canvas View** | Pannable, zoomable infinite canvas with full card content — just like Cove |
| **Grid View** | Clean card grid for organized reading with click-to-expand modal |
| **Zoom-to-Focus** | Click any card on canvas to zoom in and read it. Press `Escape` to zoom back out |
| **Full-Text Search** | Real-time search across all cards in the current space |
| **Dark Mode** | Toggle between light and dark themes (persists across sessions) |
| **Space Sidebar** | Browse all your exported spaces with card counts |
| **Image Support** | Embedded images from your export render correctly |
| **Works Offline** | Your data never leaves your browser. No network requests after page load |

---

## How It Works

1. You drop a Cove export `.zip` file onto the page
2. [JSZip](https://stuk.github.io/jszip/) parses the zip client-side in your browser
3. Each folder in the zip becomes a **space** in the sidebar
4. Each `.html` file becomes a **card** rendered via Shadow DOM for CSS isolation
5. Images are loaded as blob URLs — no files are written to disk
6. Cards are arranged in a **clustered masonry layout** on the canvas

**Tech stack:** Vanilla HTML/CSS/JS + JSZip. No framework, no build step.

---

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `Escape` | Unfocus card (canvas) / Close modal (grid) |
| `Left` / `Right` | Navigate cards in modal |
| `Ctrl+F` | Focus search bar |
| `1` | Switch to Canvas view |
| `2` | Switch to Grid view |

---

## How to Export from Cove

> **Note:** Cove.ai has shut down. If you already exported your spaces before the shutdown, this tool is for you.

If you still have access to Cove before the final shutdown:
1. Open any space on [cove.ai](https://cove.ai)
2. Click the **Export** button in the top-right corner
3. Download the `.zip` file
4. Repeat for each space, or use the bulk export option

The exported zip contains folders (one per space) with HTML files (one per card) and any embedded images.

---

## Browser Support

Works in any modern browser:
- Chrome / Edge (recommended)
- Firefox
- Safari

No IE11 support (uses Shadow DOM, CSS custom properties, async/await).

---

## Privacy

Your data stays in your browser. Cove Viewer:
- Makes **zero network requests** after page load
- Processes everything **client-side** using the FileReader API
- Never uploads, transmits, or stores your data anywhere
- Works fully offline once the page is loaded

---

## File Structure

```
cove-viewer/
  index.html          # The viewer (all CSS + JS inline)
  jszip.min.js         # JSZip library for zip parsing
  README.md
  cove-viewer-demo.gif # Demo recording
  LICENSE
```

---

## Contributing

Issues and PRs welcome. The entire app is a single `index.html` file (~1200 lines) — easy to read and modify.

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

Built with Claude Code.
