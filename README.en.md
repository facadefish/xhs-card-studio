<h1 align="center">XHS Card Studio</h1>

<p align="center"><strong>Markdown in. Designed cards out.</strong><br/>
Import Markdown or plain text, apply one of 20 design templates, and export a full set of high-resolution PNG cards — entirely offline, no account, nothing ever leaves your machine.</p>

<p align="center">
  <a href="README.md">中文</a> ·
  <a href="https://github.com/facadefish/xhs-card-studio/releases/latest">Download the portable bundle</a> ·
  <a href="docs/promo-720p.mp4">41-second demo</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2f6f4e?style=flat-square"></a>
  <a href="#quickstart"><img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4b5563?style=flat-square"></a>
  <a href="#faq"><img alt="Offline" src="https://img.shields.io/badge/offline-100%25-0f766e?style=flat-square"></a>
  <a href="#templates"><img alt="Templates" src="https://img.shields.io/badge/templates-20-c0392b?style=flat-square"></a>
  <a href="#usage"><img alt="Export" src="https://img.shields.io/badge/export-2484%C3%973312%20PNG-6b7280?style=flat-square"></a>
  <a href="https://github.com/facadefish/xhs-card-studio/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/facadefish/xhs-card-studio?style=flat-square&label=release&color=2f6f4e"></a>
</p>

![Workbench](docs/images/workbench.jpg)

**A 41-second product film** (Apple-keynote style; every shot is rendered by the real app):

[![Product film (4× speed preview, click for the full version)](docs/promo-preview.gif)](docs/promo-720p.mp4)

> ▲ 4× speed preview GIF — [watch the full 41s version (720p)](docs/promo-720p.mp4) ｜ [1080p original in the release](https://github.com/facadefish/xhs-card-studio/releases/tag/v0.0.1)

<a id="toc"></a>
## Contents

| Understand it | Use it | Go deeper |
|---|---|---|
| [Why this tool](#why) | [Quick start](#quickstart) | [The 20 templates](#templates) |
| [What it looks like](#showcase) | [Three steps](#usage) | [Project layout](#structure) |
| [FAQ](#faq) | [Export sizes](#usage) | [Development](#dev) |

<a id="why"></a>
## Why this tool

- **20 design templates**: 6 covers, 11 body layouts, 3 endings — magazine masthead, polaroid, ticket stub, film strip, journal paper, chat log, chalkboard, terminal, quote card and more, each modeled on a real reference design
- **8 color schemes** switch with one click; custom background colors automatically re-derive readable text colors from luminance
- **Automatic pagination that never clips text**: pages are greedily filled while measuring the real DOM, and overflow gets a new page
- **Export in the browser**: the whole set exports at 1× / 2× / 3× (up to 3726×4968), packaged into a single ZIP download
- **A real editor**: undo/redo (40 steps), template locking, autosaved drafts (IndexedDB), template gallery with true thumbnails
- **Drag images straight in**: inline body images and cover art
- **Fully offline**: a static page plus a local static server, zero network requests, data never leaves the machine

<a id="templates"></a>
## The 20 templates

Templates live in `web/templates.js`; adding one means editing that file. The in-app gallery previews each of them, and `web/gallery.html` renders all 20 with the same content for acceptance checks.

| Template | Kind | Best for |
|---|---|---|
| Magazine Masthead | Cover | Opinion essays, columns: masthead weight plus rules |
| Polaroid | Cover | Life logs, travel: photo plus handwritten whitespace |
| Big-type Poster | Cover | Strong takes, quotes: an oversized headline |
| Ticket Stub | Cover | Lists, guides: perforation and numbering |
| Film Strip | Cover | Imagery, mood pieces: sprocket holes and film tones |
| Arched Window | Cover | Architecture, spaces, exhibitions: an arched frame |
| Journal Paper | Body | Daily notes: ruled paper and tape |
| Magazine Two-column | Body | Long reads, interviews: two columns, drop cap |
| Bento Grid | Body | Lists, reviews: information cells |
| Chat Log | Body | Dialogues, Q&A: bubbles and timestamps |
| Sticky Notes | Body | Key points, reminders: stacked notes |
| Chalkboard | Body | Tutorials, explainers: chalk and eraser smudges |
| Terminal | Body | Technical posts, code: a command-line window |
| Letter Paper | Body | Letters, stories: ruled stationery and sign-off |
| Timeline | Body | Retrospectives, histories: nodes and connectors |
| Checklist | Body | Plans, to-dos: checkboxes and progress |
| Quote Card | Body | Citations, opinions: a large centered line |
| Seal Sign-off | Ending | Closure: a seal-style signature |
| Follow Prompt | Ending | Growth: follow button and QR slot |
| Credits Roll | Ending | Series, thanks: end-credit style scroll |

> The six cover/body templates used in the showcase have real screenshots below; every other template can be previewed in the in-app gallery.

<a id="showcase"></a>
## What it looks like

| | | |
|---|---|---|
| ![Magazine masthead](docs/images/card-cover.jpg) | ![Chat log](docs/images/card-chat.jpg) | ![Chalkboard](docs/images/card-chalk.jpg) |
| ![Ticket stub](docs/images/card-ticket.jpg) | ![Quote card](docs/images/card-quote.jpg) | ![Timeline](docs/images/card-timeline.jpg) |

<a id="quickstart"></a>
## Quick start

### Option 1: portable bundle (recommended, zero setup)

1. Download the bundle for your platform from [Releases](https://github.com/facadefish/xhs-card-studio/releases/latest):

   | Platform | File |
   |---|---|
   | Windows | `xhs-card-studio-*-windows.zip` |
   | macOS (Apple Silicon) | `xhs-card-studio-*-macos-arm64.zip` |
   | macOS (Intel) | `xhs-card-studio-*-macos-intel.zip` |
   | Linux | `xhs-card-studio-*-linux.zip` |

2. Unzip anywhere (a USB stick works)
3. **Double-click to launch** (`小红书图文助手.exe` on Windows, `启动工作台.command` on macOS, `./启动工作台.sh` on Linux) — the workbench opens in your browser

> No Python, Node or other dependency required. Close the console window to stop it.
> Antivirus false positives are common with PyInstaller one-file builds; whitelist it, or run from source (option 2) if you prefer.

### Option 2: run from source (developers)

You only need **Python 3.11+**; there are no third-party dependencies:

```bash
python web/serve.py        # or double-click 启动工作台.bat (requires uv)
```

Open `http://127.0.0.1:8321`. If the port is taken it moves to the next free one (8321–8330).

### Option 3: command line (batch use)

```bash
uv run md2xhs sample.md    # Markdown → PNG cards via the Playwright route
```

<a id="usage"></a>
## Three steps

1. **Import**: choose a `.md` / `.txt` file, or paste text directly
2. **Design**: pick a template and color scheme in the left gallery, adjust the type scale; combine cover, body and ending templates freely
3. **Export**: press "Export ZIP" and get the full set of cards ready to post

Supported Markdown: headings (`#`–`####`), lists (including task lists), blockquotes, fenced code, tables, horizontal rules, bold/italic/inline code, images. A `---` forces a page break; otherwise pages fill automatically. See [sample.md](sample.md).

**Export size**: each page is 1242×1656 (Xiaohongshu 3:4). Export scale 1× / 2× / 3× gives 1242×1656 / 2484×3312 / 3726×4968 PNGs.

<a id="structure"></a>
## Project layout

```
web/            the workbench itself (a static single-page app, no build step)
  index.html    editor entry
  templates.js  declarative definitions of the 20 templates (add templates here)
  engine.js     rendering / pagination / export engine
  app.js        UI bindings
  serve.py      local static server (hosting only, no rendering logic)
  gallery.html  all 20 templates rendered with one content set (for acceptance)
md2xhs/         the legacy CLI route (Markdown → PNG via Playwright)
launcher.py     portable launcher (PyInstaller entry point)
scripts/        dev tooling (reference capture, screenshot diffing, E2E tests)
references/     template reference images and provenance
docs/           documentation and README assets
```

<a id="dev"></a>
## Development

```bash
uv sync                                              # dev dependencies (needed by the CLI route)
uv run md2xhs sample.md                              # convert via CLI
uv run python scripts/e2e_studio.py                  # E2E tests (start serve.py first)
uv run python scripts/e2e_gallery.py                 # screenshot all 20 templates
```

Architecture rules and hard constraints for changes are in [AGENTS.md](AGENTS.md) — read it before touching `templates.js` / `engine.js`.

<a id="faq"></a>
## FAQ

**Q: Does it upload my data?**
No. The app is a static page plus a local static server with no network requests (the only third-party library, markdown-it, is vendored under `web/vendor/`). Drafts live in your browser's IndexedDB.

**Q: Why does antivirus flag the portable build?**
PyInstaller one-file executables are commonly flagged. Whitelist it, or run from source (`python web/serve.py`) — the behavior is identical.

**Q: macOS says the developer cannot be verified?**
The bundle is not Apple-notarized. Right-click the app → Open, or run `xattr -dr com.apple.quarantine <unzipped-dir>`.

**Q: What size are the exported cards?**
1242×1656 (Xiaohongshu 3:4). Export scale 1× / 2× / 3× gives 1242×1656 / 2484×3312 / 3726×4968 PNGs.

<a id="roadmap"></a>
## Roadmap

- [ ] More templates and color schemes (contributions welcome)
- [ ] Custom font upload
- [x] macOS / Linux portable bundles (CI builds all three platforms)
- [ ] Long-image stitching export

<a id="license"></a>
## License

[MIT](LICENSE) — free to use, modify and distribute with the copyright notice retained.