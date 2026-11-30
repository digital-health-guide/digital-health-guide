---
name: digital-health-guide-maintainer-skill
description: Maintain the Digital Health Guide repository itself, a spec-driven Markdown book (73 topics plus preface, 59 locale directories) with a SvelteKit site folder that deploys to GitHub Pages. Use when writing, translating, renumbering, or reviewing topics, editing the spec, changing the site (sync, build, search, llms, sitemaps), or touching the deploy workflow. Trigger on "write topic", "add locale", "renumber", "pnpm run sync", "deploy-site", or any reference to spec/index.md or AGENTS.md. For merely reading the book, see digital-health-guide-skill.
---

# digital-health-guide-maintainer-skill

`spec/index.md` is the source of truth; where AGENTS.md, a guide, or this file
disagrees, the spec wins. Change the spec deliberately, then bring artifacts
into line. `CLAUDE.md` is just `@AGENTS.md`. Read `AGENTS.md`, then the task
guide in `AGENTS/` (index: `AGENTS/README.md`).

## Layout

| Path | Role |
|---|---|
| `spec/index.md` | The book spec: 13-section topic template (s3), manifest of 73 topics in 10 parts (s4), citation rules, definition of done (s8), gates (s10), renumbering (s11). |
| `spec/{oxford-spelling.md, maturity-models-and-maturity-levels.md}` | Spelling contract (en-gb uses British, en-gb-oxendict Oxford `-ize`, en-us American); shared maturity scale. |
| `spec/{search,sitemap,contents-for-global-sharing-with-svelte,locales-for-global-sharing-with-svelte,licenses,github-discussions-for-organization-repository}` | Site and sharing specs; `locales.tsv` lists locales. |
| `AGENTS/` | Guides: `authoring-topics`, `translating-locales`, `renumbering-topics`, `site-development`, `verification`, `release-and-deploy`. |
| `locales/<locale>/` | `index.md` (home and contents; `README.md` symlink), `.locale-peer-id`, and the topics dir with `PP-CC-slug/{index.md, README.md -> index.md}`. |
| `GLOSSARY.md`, `INDEX.md`, `STYLE_GUIDE.md`, `_sources/` | Shared English reference matter; unpublished grounding material. |
| `llms.txt`, `llms.json` | Committed copies, generated; refresh with `pnpm run llms` in the site dir. |
| `tools/gen_sitemap.py`, `sitemap.xml`, `sitemaps/` | Sitemap index and per-locale hreflang sitemaps; generated. |
| `digital-health-guide.github.io/` | SvelteKit + adapter-static + Lily Design System site, pnpm. |
| `.github/workflows/deploy-site.yml` | Syncs, builds, and publishes `build/` to the site repo's `gh-pages` branch. |

There is no `bin/` directory and no `plan.md` or `tasks.md` in this repo, and no scripted
content gate: verification is by the checklist in `AGENTS/verification.md` plus a clean site build.

## Commands

```sh
cd digital-health-guide.github.io
pnpm install
pnpm run dev
BOOK=.. pnpm run sync     # re-vendor the book into content/ (never hand-edit content/)
pnpm run build            # vite build + search index + llms + locale sitemaps -> build/ ; expect "done", no prerender_http_error
pnpm run llms             # refresh the root llms.txt / llms.json
pnpm run sync:lily        # re-vendor Lily (reads a sibling lily-design-system checkout); never edit src/lib/lily or static/themes
pnpm run check            # svelte-kit sync
python3 tools/gen_sitemap.py   # from the repo root
```

## Rules

1. Cite only real, verifiable sources; never invent citations, URLs, statistics, or Wikipedia slugs; link key concepts to English Wikipedia on first mention and list them in `## References`.
2. Template: 13 sections in order, bold thesis, six discussion questions, four sector lenses, five-level maturity table, checklist.
3. Units are called topics (parts `N Title`, topics `N.M Title`), not chapters; contents are a nested list, no tiles, tables, grid or flexbox.
4. Edit a locale's files only for that locale; keep headings, numbering, structure identical across locales; keep proper names, external titles, URLs untranslated.
5. Adding or renaming a topic: change every locale in one pass, follow spec s11 (manifest first, back up, one remap, `git mv`).
6. `README.md` symlinks must stay symlinks to `index.md`; edit `index.md`. `.locale-peer-id` is shared per page across locales; never regenerate.
7. Verify with a full site build and check built locale home pages' internal links, `llms.*` match, sitemap parses (see `AGENTS/verification.md`).

## Git and release

- Commits are SSH-signed; if signing hangs, ask the user to commit; never disable signing. Commit only when asked, one concern per commit.
- `origin` has four push URLs (GitHub, GitLab, Codeberg, CodeFloe); a push sends `main` to all. Push only when asked.
- Pushes to `main` touching `locales/`, `assets/`, shared docs, the site, or the workflow trigger deploy; it needs the `SITE_DEPLOY_KEY` secret and the site repo's Pages source set to `gh-pages`.
- After deploy, check `/search-index.json`, `/llms.txt`, `/sitemap.xml`, and a topic page in two locales return 200.

## Drift to fix when touching these files

- AGENTS.md and README say 54 locales; `locales/` has 59 directories (incl. `ar-dz`, `bn-bd`, `bn-in`, `cy-ar`, `de-at`, `de-de`, `es-es`, `es-mx`, `fr-ca`, ... ). AGENTS.md's locale list is also behind.
- README links to `locales/en-gb/` while `en-gb-oxendict` also exists; AGENTS.md calls `en-gb` the source edition.
- The checkout may be on a non-main branch from another session; check `git branch` first.
