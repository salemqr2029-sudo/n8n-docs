# CLAUDE.md

Guidance for AI assistants (Claude Code) working in this repository.

## What this repo is

This repo hosts the documentation for [n8n](https://n8n.io/), published at
[docs.n8n.io](https://docs.n8n.io/). It's built with MkDocs (Material theme)
and contains only documentation content, config, and build tooling — there's
no application code to compile or test in the traditional sense.

## Writing or reviewing docs

**Always follow `skills/n8n-docs-author/SKILL.md`** when writing new pages,
editing existing docs, or reviewing doc content/PRs. That skill is a
distillation of `STYLE_GUIDE.md` for AI use; `STYLE_GUIDE.md` is the source
of truth if they ever disagree.

Key non-negotiables (see the skill file for the full list):

- Microsoft Writing Style Guide as the base.
- Present tense, active voice, second person ("you").
- Sentence case headings, never title case.
- Spell out zero–nine, numerals for 10+.
- **Bold** for UI elements, `code formatting` for user input/file names/paths/
  commands, `<hyphenated-placeholders>` inside code spans.
- Exact brand casing ("GitHub", "n8n" — never "N8n").
- Contractions always on ("don't", not "do not"). No em dashes. No Latin
  abbreviations (e.g./i.e.).
- **Tabs, not spaces, in code blocks** — required by the n8n node linter.
- Admonitions (`note`, `warning`, `danger`, `info`) used sparingly.

## Repository structure

- `docs/` — all published documentation content (Markdown), organized by
  section: `integrations/builtin/{app-nodes,trigger-nodes,credentials,...}`,
  `workflows/`, `flow-logic/`, `code/`, `data/`, `hosting/`, `api/`,
  `user-management/`, `source-control-environments/`, `manage-cloud/`,
  `privacy-security/`, `advanced-ai/`, `courses/`, `release-notes/`,
  `try-it-out/`, `help-community/`, plus `_extra`, `_images`, `_includes`,
  `_macros`, `_video`, `_workflows` for shared assets.
- `_snippets/` — reusable Markdown snippets included across multiple pages
  (organized by topic, mirrors top-level `docs/` sections).
- `document-templates/` — canonical templates for new pages: app node,
  trigger node, core node, cluster node, credentials, feature, tutorial,
  release notes, common issues. Use these as the starting structure when
  writing a new page of that type.
- `skills/n8n-docs-author/` — the AI docs-authoring skill (`SKILL.md` +
  `reference.md` with full MkDocs syntax examples).
- `styles/` — Vale linting config: off-the-shelf style libraries
  (`from-microsoft`, `from-write-good`) plus n8n's own rules
  (`n8n-styles/`) and vocab (`styles/config/vocabularies/default/`,
  notably `accept.txt` for brand names/terms).
- `_yaml/`, `nav.yml` — site navigation structure for MkDocs (`nav.yml` is
  large; check it when adding/moving/removing pages so nav stays in sync).
- `mkdocs.yml` — site config: theme, plugins, markdown extensions.
- `main.py` — Python macros used inside docs pages (e.g. `templatesWidget`,
  `workflowDemo`) via the `mkdocs-macros-plugin`.
- `archive/` — deprecated/retired content kept for reference.
- `docs-site-feature-tests/` — pages used to manually verify MkDocs/theme
  features render correctly.
- `.github/workflows/` — CI: `lint.yml` (Vale), `lexi.yml` (readability
  scoring), `lychee.yml` / `lychee-pr-check.yml` (link checking),
  `auto-handle-on-label.yml`, `support.yml`.

## Local build/preview workflow

```bash
pip install -r requirements.txt
pip install mkdocs-material   # external contributors (no Insiders access)
mkdocs serve --strict
```

- `mkdocs serve --strict --dirty` speeds up rebuilds during iterative editing
  (only changed files rebuild after the first pass).
- `NO_TEMPLATE=true mkdocs serve --strict` skips live-fetching template/
  workflow demo data from n8n's API, which speeds up local builds.
- The `.editorconfig` enforces tabs (not spaces), 4-space-equivalent tab
  width — don't let an editor silently convert tabs to spaces in code
  samples.

## Linting and quality checks

- **Vale** (style/grammar/terminology): `vale --glob="*.md" docs`. Config in
  `.vale.ini`, rules in `styles/`. Currently informational in CI (doesn't
  fail PRs) but should still be addressed.
- **Lexi** (readability scoring): runs in CI, posts a report on the PR.
  Target a combined readability score of 60+ (Flesch Reading Ease 60,
  Gunning Fog ≤8, ARI ≤8, Coleman-Liau ≤8, Dale-Chall ≤6.9).
- **Lychee** (link checking): validates links in changed files on PRs;
  config in `lychee.toml`.

## Conventions for node/credential docs

- App/trigger node docs live in `docs/integrations/builtin/{app-nodes,
  trigger-nodes}/<node-name>/` as `n8n-nodes-base.<node-name>.md`.
- Credential docs live in `docs/integrations/builtin/credentials/` and
  should list OAuth first if multiple auth methods exist, and link out to
  the third-party product's own docs rather than duplicating them.
- Use the matching file in `document-templates/` as the structural starting
  point for any new node/credential/feature/tutorial page.

## PR/contribution norms (relevant when drafting PR descriptions)

- This repo only accepts documentation changes — not product features/bugs
  (those go to `n8n-io/n8n`).
- Low-quality or AI-generated-looking "slop" PRs get closed and can lead to
  account blocks (see `CONTRIBUTING.md`), so doc changes should be accurate,
  tested against the style guide, and have a meaningful PR title/description.
- Commit messages should describe the change; PR descriptions should explain
  what changed and why.
