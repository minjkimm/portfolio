# Portfolio — Minji Kim

**Live site → [minjkimm.github.io/portfolio](https://minjkimm.github.io/portfolio/)**

A single-page portfolio of tools I designed and shipped solo, AI-first, with no engineering team. Selected work covers an operations control tower for developer-ecosystem teams, a shop-floor AI assistant built on Claude tool-use, a live operations wall running on a Raspberry Pi kiosk, and a backcountry-ski decision tool.

---

## What's in here

| Path | What it is |
|---|---|
| `index.html` | The whole site. Self-contained: HTML, CSS and copy in one file, no build step, no dependencies. |
| `demo/wall.html` | The rotating TV wall, embedded live in the page. Cycles through the dashboards below. |
| `demo/milestones.html` | Cross-team dependency tracker (the dining-hall TV view). |
| `demo/modules-aet.html` | Shop-floor build pipeline, units placed across an 8-step process. |
| `demo/bom.html` | Bill-of-materials and battery cost view. |
| `demo/burn-rate.html` | Daily burn rate. |

Two projects are embedded from elsewhere: the [developer-ecosystem operations prototype](https://developer-ecosystem-ops-prototype.minji391.chatgpt.site/) and [Powder Lines](https://minjkimm.github.io/powder-lines/).

## Data

**Every figure on this site is synthetic or clearly marked as such.** The dashboards are real tools that run against a live manufacturing system at work; the versions published here have had real production and cost figures replaced. Nothing confidential is in this repo.

## Running it locally

No build step. Open `index.html` in a browser, or serve the folder if you want the relative `demo/` iframes to load cleanly:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

GitHub Pages serves `main` from the repo root. Committing to `main` publishes within a minute or two. To edit, change `index.html` and commit; there is nothing to compile.

## Built with

**Under the hood:** vanilla JavaScript and SVG throughout, a Node/Express proxy holding the API key server-side for the AI assistant, Python for the scheduled data collectors, and cron plus systemd on a Raspberry Pi kiosk for the deployed wall. No frameworks and no build step anywhere, which is the reason one person can keep all of it running.

**Built with AI, tool-agnostically:** Claude, Claude Code and Cursor for the assistant, the dashboards and this page; ChatGPT for the developer-ecosystem operations prototype.

---

Minji Kim · [minji391@gmail.com](mailto:minji391@gmail.com) · [LinkedIn](https://www.linkedin.com/in/minjikim7)
