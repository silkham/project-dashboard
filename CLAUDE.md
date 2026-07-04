---
project: Project Dashboard
status: active
last_updated: 2026-07-04
next_milestone: Confirm login + graphical render in-browser on the live URL
repo: https://github.com/silkham/project-dashboard
live_url: https://silkham.github.io/project-dashboard/
---

# Project Dashboard — project conventions

<!-- The Status and Roadmap sections below are read by THIS dashboard's own parser.
     Keep them current: Status = where it is now, Roadmap = what's planned.
     Changelog is pulled live from git commit history — don't maintain one here. -->

## Status
Live single-file PWA that lists the owner's active Claude Code projects. On load it
fetches each project's `CLAUDE.md` from raw.githubusercontent.com + its commit history
from the GitHub API, and renders per-project cards with a roadmap progress ring, a
12-week commit sparkline, status, roadmap checklist and recent history — plus an
overview band with aggregate stats and a 12-week activity area chart. Gated behind a
Supabase email/password login. Deployed on GitHub Pages. Currently tracks four repos:
Investing, Fitnesstracker (Stride), lexie-and-me, realestate (Partner Tracker).

## Roadmap
- [ ] Confirm login + charts render in-browser on the live URL (only unverified piece)
- [ ] Add real roadmaps to Stride + Partner Tracker CLAUDE.md (their rings show 0/0)
- [ ] Optional: add project-dashboard to its own PROJECTS registry so it self-lists
- [ ] Optional: GitHub-style contribution heatmap alongside/instead of sparklines

## What this is
A single `index.html` (vanilla JS, no build step, no framework), same pattern as the
owner's other apps (Investing, Stride, Lexie & Me, Partner Tracker). No project data is
baked in — the only hardcoded thing is the `PROJECTS` registry (`owner/repo` list).
Status, roadmap, changelog, links and charts are all fetched live.

## The CLAUDE.md contract (how the dashboard reads a project)
Each tracked repo's `CLAUDE.md` must start with YAML frontmatter and carry two sections:

    ---
    project: Name
    status: active            # active | paused | shipped | archived
    last_updated: 2026-07-04
    next_milestone: The next thing
    repo: https://github.com/owner/repo
    live_url: https://owner.github.io/repo/
    ---
    ## Status
    One paragraph on where it is now.
    ## Roadmap
    - [ ] planned
    - [x] done

Parser rules (in `index.html`): frontmatter = `key: value` lines between the leading
`--- ... ---`. `## Status` = text up to the next `##`, comments stripped, collapsed to
one paragraph. `## Roadmap` = leading `- [ ]`/`- [x]` list items ONLY — parsing stops at
the first non-list prose line (so a Roadmap section followed by prose+bullets, as in
Stride, doesn't swallow the stray bullets). Everything else in the file is ignored.
**Changelog is NEVER hand-maintained** — it comes from the commits API.

## Architecture / conventions
- `<script type="module">`. No `onclick=` attributes anywhere — wire everything with
  `addEventListener`. (This app has no global-handler landmine; keep it that way.)
- SVG charts are hand-rolled (`donutSVG`, `sparkSVG`, `areaSVG`) — no chart library.
- Commit history: `api.github.com/repos/.../commits?per_page=100`; bucket by week for
  the sparkline/area chart, show 5 most recent in the list. Unauthenticated GitHub API
  is **60 req/hr** shared across all repos — fine for personal use; don't add polling.
- Keep asset paths RELATIVE (`manifest.webmanifest`, `sw.js`, `icon.svg`) so they
  resolve under the `/project-dashboard/` Pages subpath.
- Service worker is **network-first** by design (staleness defeats the point): always
  fetch fresh, fall back to cache only when offline. Bump `VERSION` in `sw.js` on change.

## Auth
- Supabase email/password, reusing the shared **`realestate`** project
  (ref `wqkhjbmsciuhwdqsdsni`) — SAME login as the Investing app. The anon key in
  `index.html` is public-safe (not a secret). Login gates the UI only; on a static
  public site it cannot hide public-repo data or page source.
- Email/password needs NO redirect-URL allow-listing (unlike OAuth) — works from any
  origin. If a repo ever goes private, set the `PROXY` const to a Cloudflare Worker that
  holds a GitHub token server-side AND verifies this Supabase JWT before returning data.

## Deploy
- Public repo on GitHub Pages, `main`/root; a push to `main` auto-deploys.
- **`.nojekyll` at repo root is REQUIRED** (Pages `build_type: legacy` / Jekyll) — without
  it builds fail intermittently. Landmine carried over from the Stride repo.
- First-ever Pages build for a new repo can sit in `building` for several minutes with
  `duration:0`; a `POST repos/<r>/pages/builds` nudge + patience clears it. Check
  `gh api repos/silkham/project-dashboard/pages/builds/latest` for status/errored.

## Testing (no Node/npm/deno on this machine)
- Live browser preview is environmentally blocked (sandbox 404s the static server) —
  same as Stride/Investing. Verify parser + chart logic with JavaScriptCore:
  `/System/Library/Frameworks/JavaScriptCore.framework/Versions/Current/Helpers/jsc`
  (has `readFile`/`print`). jsc proves JS runs, not that it looks right — flag a manual
  click-through on the live URL as the visual safety net after deploy.
