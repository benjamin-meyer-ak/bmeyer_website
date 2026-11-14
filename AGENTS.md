# bmeyer_website: Project Memory

Personal research website for Benjamin Meyer (salmon habitat, thermal imagery, Kenai River watershed). Live at https://www.benjamin-meyer.net/ (Hugo + Wowchemy on `master`, deployed on Netlify). A Quarto rebuild is in progress on branch `quarto-migration` (pushed to `origin/quarto-migration`, upstream tracked). Detailed history, content inventory, newsletter/Brevo notes, hosting plan, legacy Hugo setup and planned posts are in `_archive/session_log.md` (not auto-loaded; read it when a task needs it).

**Deployment safety:** never merge `quarto-migration` into `master` or make it Netlify's production branch until the Quarto site is ready for public viewing. Netlify branch deploys should be enabled for `quarto-migration` only (not "All").

Style: avoid em dashes and AI writing tropes, use the base pipe `|>`, minimal code comments. Run git pushes from the RStudio Terminal (credential prompts).

## Quarto site (branch `quarto-migration`)

- Render: `quarto render` (Quarto 1.6.40) from the root, output to `_site`. For test renders use `--output-dir` in the scratch folder. `_site/` is still tracked in git (to untrack).
- Uncommitted work to commit: this memory reorganization, `_archive/session_log.md`, the `_metadata.yml` files ('Updated' label), project deletions/additions, climate-change and kwf-news edits.
- `_quarto.yml`: navbar, footer, theme, `site-url`, explicit `render:` list (only listed paths render), `resources: uploads/**`.
- Landing page `index.qmd`; posts, projects, talks and publications are `<section>/<name>/index.qmd`; listing pages only set layout. Uploads in `uploads/`. Unported Hugo material in `_archive/` (not rendered).
- `projects/_metadata.yml` and `blog/posts/_metadata.yml` set the left TOC and the "Updated" date label. A post's `date:` is meant to be set by hand to the last update date.
- Preview: `quarto preview --port 4666` in an RStudio terminal; restart it after moving, renaming or deleting content.
- Research projects (Nov 14, 2026): `as-local-streams-warm`, `scientific-collaboration` and `stream-by-stream-volunteers-map` were deleted (uncommitted); `freshwater-fish-habitat-mapping` is new. Current: `chena-juv-salmon-wildfire`, `climate-change-and-juvenile-salmon`, `freshwater-fish-habitat-mapping`, `kwf-news`. Stale `_site/` copies of deleted posts still show in git.
- Memory is kept slim; put detail in `_archive/session_log.md`, not here. No built-in Quarto command makes a new post; idea: `scripts/new_post.R` helper (not yet written).
- Some files use CRLF line endings, which can break `edit` matches; strip `` first.

## Open items

1. Brevo form: background to white/transparent in Brevo, then tune iframe height (340 px in `_includes/subscribe.html`).
2. Netlify: verify branch deploy for `quarto-migration` only; optional `noindex`. Netlify is interim (see hosting plan in the log).
3. Redirects: Hugo publication and event URLs are not covered by `aliases:`.
4. Cutover: untrack `_site/`, decide on `LICENSE.md`, clean old Wowchemy notes in `To Do list`, check `projects/projects_list`, merge to `master` only when ready.
5. Content: check inbound links/aliases for the deleted research posts (`as-local-streams-warm`, `scientific-collaboration`, `stream-by-stream-volunteers-map`), delete placeholder posts (`welcome`, `example-post-*`), full author lists for publications, thin descriptions, verify `chena-juv-salmon-wildfire` alias.
6. Performance: resize Skilak photos to about 1600 px; compress publication PDFs.
7. Later priority: archive KWF news posts (WordPress REST API, `scripts/` R script, GitHub Action). Plan in the log.
8. Hosting: move to GitHub Pages via Actions and pick a custom domain (undecided). Plan in the log.
