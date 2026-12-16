# Titus Kibet: AI Internal Tools & Automation

Portfolio site for Titus Kibet: internal automations, multi-agent systems, MCP servers, and dashboards that are built to run and documented well enough to hand to someone else.

This is a static site. There is no build step, no framework, and no dependency installation.

## Pages

| File | What it covers |
|---|---|
| `index.html` | Landing page: selected work, capabilities, how I work, stack, and next step |
| `gallery.html` | Screenshot gallery: 14 selected views from the FX Trading System, OSINT Operation Center, AfroPredict, and Deriv Fleet |
| `n8n-library.html` | 80 documented workflows (81 exported), 46 with AI, 1,369 nodes, grouped by business category |
| `mcp-servers.html` | Five MCP servers: AFFiNE, Laya, Nylas (38 tools), Red Team Agent (READONLY), and Stalwart Mail |
| `osint-center.html` | Twelve OSINT agents, shared memory, FastAPI/HTMX dashboard, and a common API contract |
| `deriv-agent.html` | FX trading system: 21-agent pipeline, 13-stage decision funnel, paper trading only, live execution disabled |
| `afropredict.html` | Eight-league football analytics SaaS: ensemble models, live odds, EV/Kelly staking, four tiers, M-Pesa integration |
| `deriv-fleet.html` | Eight-bot Deriv fleet: risk engine, SSE board, cron watchdog, and the measured no-positive-edge verdict |
| `theme.css` | Shared design system, responsive layout, focus and reduced-motion rules |
| `favicon.svg` | Site icon |
| `images/` | 14 optimized full-size WebP screenshots plus 14 small 640x360 thumbnails used by the gallery |
| `.nojekyll` | GitHub Pages configuration: disables Jekyll processing |

## Run locally

From this folder:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>.

No build command is needed. The pages load directly from the folder and use relative links.

## Publish on GitHub Pages

### Option A: GitHub web UI

1. Create a new public repository, for example `titus-kibet-portfolio`.
2. In the repo, use **Add file > Upload files** and upload the contents of this folder: `index.html`, `gallery.html`, the six project pages, `images/`, `theme.css`, `favicon.svg`, `README.md`, `.gitignore`, and `.nojekyll`.
   Do not upload the parent folder itself and do not upload the source project files or backup folder.
3. Commit the files.
4. Go to **Settings > Pages**.
5. Under **Source**, choose **Deploy from a branch**.
6. Choose branch `main` and folder `/ (root)`, then save.
7. Wait for the Pages build to finish. The site will be at `https://<username>.github.io/<repo>/`.

If the repository is named `<username>.github.io`, the site is published at `https://<username>.github.io/` instead.

### Option B: Git

From this folder:

```bash
git init
git add .
git commit -m "Initial portfolio site"
git branch -M main
git remote add origin https://github.com/<username>/titus-kibet-portfolio.git
git push -u origin main
```

Then enable Pages as described in Option A, steps 4 through 7.

After the first publish, later updates are a normal commit and push. GitHub Pages rebuilds automatically.

## Customize

- `index.html` controls the landing page, selected-work summary, capabilities, and contact section.
- `gallery.html` and `images/` (including `images/thumbs/`) control the screenshot gallery.
- `theme.css` controls colors, typography, spacing, layout, and responsive rules.
- The Email me buttons open a dialog with the contact email and a copy action; no mailto popup is used.
- Each project page controls its own architecture, metrics, and limits.
- Keep the filenames and relative links unchanged so navigation and GitHub Pages continue to work.
- The site loads fonts from Google Fonts. If that is unavailable, it falls back to system fonts.

## Notes

- No build step, package manager, or API keys are required to run or publish this site.
- The gallery contains 14 full-size WebP screenshots and 14 small 640x360 thumbnails from four projects. The gallery displays the thumbnails; each link opens the full-size image. Deriv Fleet views show demo account balances only; no real money was involved.
- No credentials, private tokens, or local machine paths are included.
- The contact email and WhatsApp number are intentional portfolio details.
- The working project files behind this site, such as the n8n catalog, system maps, and runbooks, are not part of this deployable folder.

## License

Copyright 2026 Titus Kibet. All rights reserved.