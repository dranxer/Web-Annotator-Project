<div align="center">
  <img src="icon192.png" width="88" alt="Web Annotator icon">
  <h1>Web Annotator</h1>
  <p><b>Highlight text and attach notes on any web page — and they persist across refreshes and restarts.</b></p>

  ![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
  ![License](https://img.shields.io/badge/License-MIT-green)
</div>

---

A **Chrome extension** (Manifest V3) that turns any page into an annotatable surface. Select
text, highlight it in the colour of your choice, and pin notes to it. Everything is saved with
`chrome.storage`, so your highlights and notes are still there when you refresh the page or
reopen the browser.

## Features

- 🖍️ **Highlight** selected text in multiple colours
- 🗒️ **Attach notes** to any highlight
- 💾 **Persistent** — highlights and notes survive refresh *and* browser restart (`chrome.storage`)
- ⌨️ **Keyboard shortcuts** for fast, mouse-free annotating
- 🧹 **Clear all** highlights on a page with one click
- 🎨 Simple, friendly popup UI

## Keyboard shortcuts

| Action | Windows / Linux | macOS |
|--------|-----------------|-------|
| Toggle highlighting | `Ctrl + Shift + H` | `Cmd + Shift + H` |
| Remove highlight | `Ctrl + Shift + X` | `Cmd + Shift + X` |

## Install (load unpacked)

1. Clone or download this repository.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode** (top-right).
4. Click **Load unpacked** and select this project folder.
5. Pin the **Web Annotator** icon and open any page to start highlighting.

## How it works

| Piece | Role |
|-------|------|
| `manifest.json` | MV3 config — permissions, content scripts, commands, service worker |
| `background.js` | Service worker: command routing + storage coordination |
| `highlighter.js`, `highlighter-util.js` | Create highlights over the current text selection |
| `dispatch-highlighter.js` | Wires user actions/commands to the highlighter |
| `render-highlights.js` | Re-applies saved highlights when a page loads |
| `highlighter.html`, `highlightpopup.js`, `popup-style.css` | The popup UI |

Highlights are keyed to the page and restored on load by `render-highlights.js`, which is what
makes them persist.

## Roadmap

- [ ] Export highlights + notes to PDF (the `jspdf` / `html2pdf` wiring is present but the
      export button is not yet functional)
- [ ] Search across saved notes
- [ ] Sync via `chrome.storage.sync`

## License

MIT — see [LICENSE](LICENSE).
