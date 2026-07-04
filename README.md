# Project Dashboard

A single-file PWA that lists my active Claude Code projects and shows, for each:
**Status**, **Roadmap**, and **Recent history** — with links straight out to the repo
and live site. No project data is baked into the app; everything is fetched live.

## How it works

- **Registry** (`PROJECTS` in `index.html`) lists `owner/repo` only.
- On load it fetches each repo's `CLAUDE.md` from `raw.githubusercontent.com` and reads:
  - a **frontmatter** block (`project`, `status`, `last_updated`, `next_milestone`, `repo`, `live_url`)
  - the `## Status` paragraph
  - the `## Roadmap` checklist (`- [ ]` / `- [x]`)
- **Recent history** comes from the GitHub commits API (`api.github.com/repos/.../commits`),
  never a hand-kept changelog.
- **Network-first** service worker: always fetches fresh, falls back to cache only offline.

## The CLAUDE.md contract

Each project repo must start its `CLAUDE.md` with:

```markdown
---
project: My Project
status: active            # active | paused | shipped | archived
last_updated: 2026-07-04
next_milestone: The next thing
repo: https://github.com/owner/repo
live_url: https://owner.github.io/repo/
---

## Status
One paragraph on where it is now.

## Roadmap
- [ ] Next thing
- [x] Done thing
```

Everything else in `CLAUDE.md` is ignored by the dashboard.

## Login

The dashboard is gated behind **Supabase email/password auth**, reusing the shared
`realestate` project (same login as the Investing app). The anon key in `index.html`
is public-safe. Note: this login gates the **UI** — on a static public site showing
public-repo data it cannot hide the underlying data or page source. It exists as a
casual curtain now and as the auth a Worker proxy would verify once any repo goes private.

## Public vs private repos

Works directly for **public** repos (raw + API allow anonymous CORS requests).
For **private** repos, set `PROXY` in `index.html` to a Cloudflare Worker that holds a
GitHub token server-side and forwards `/raw/<owner>/<repo>/<branch>/<path>` and
`/commits/<owner>/<repo>`. Never embed a token in this client.

## Deploy

Static — push to GitHub Pages. Keep asset paths relative so it resolves under a
`/<repo>/` subpath. PNG icons (`icon-192.png`, `icon-512.png`) are referenced by the
manifest but optional; `icon.svg` covers the favicon and most installs.
