# AGENTS.md: test-site

## Repository

A static single-page site served straight from the repository root under the
custom domain named in CNAME. There is no package manifest, Makefile or CI
workflow here, so no install, build, test or lint command is available; preview
changes by opening index.html in a browser.

## How to navigate this codebase

- `index.html` — the whole site: the single page's markup plus any inline styles
  or scripts.
- `CNAME` — the published custom domain, read by the static host at deploy time.
- `README.md` — contains only the `# test-site` heading; no setup or usage notes.

## Conventions

- Content is hand-written static files at the root: no bundler, framework,
  generated assets or build output to regenerate.
- CNAME stays one bare domain line: no protocol, path or trailing comment.
- Markup and CSS edits are Low-tier; adding a build tool, test framework or CI
  workflow is High-tier and should update this file in the same PR (SC-MAT-001).
- Keep this file under 60 lines and every command in it runnable as written
  (SC-REPO-001).
- No `catalog-info.yaml` exists yet; add one with owner, lifecycle and
  dependencies when the repository is brought under catalog management
  (SC-REPO-003).

## Boundaries

- Do not delete, empty or repoint CNAME: it sets the live hostname, so a change
  moves or breaks the published site.
- Do not commit secrets, tokens or credentials to index.html or any other file;
  everything here is served publicly (SC-SEC-001).
- Do not invent install/build/test/lint commands or report tests passing; none
  are configured. Verify by loading index.html locally.
- Do not add a package manager, framework or CI workflow as a side effect of a
  content edit; that is a High-tier decision, not a cleanup.

## Dependencies

Depends on: none recorded.
Depended on by: none recorded.
