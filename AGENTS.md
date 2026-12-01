# AGENTS.md

Community-maintained pinball rulesheets. All content is Markdown under `docs/`, published as a Jekyll site (github-pages gem, `jekyll-theme-slate`) to https://pinballrulesheets.com via GitHub Pages. No build/test/lint step is required; pushes to `main` deploy automatically.

## Layout

- Rulesheets live in `docs/<manufacturer-dir>/<hyphenated-name>.md` (e.g. `docs/stern/jaws-rulesheet.md`).
- Each rulesheet needs Jekyll front matter with `title` and `manufacturer` (and conventionally `opdb_id`).
- The `manufacturer` value must exactly match a key in `MANUFACTURER_ANCHORS`/`MANUFACTURER_DIRS` in `scripts/update_master_list.py` (e.g. `"Stern Pinball"`, `"Jersey Jack Pinball"`), and the file must sit in the mapped directory (e.g. `stern`, `jersey-jack`) — otherwise master-list automation silently skips it.

## Master list is CI-managed — do not add rows by hand

`.github/workflows/update-master-list.yml` runs `scripts/update_master_list.py` and `scripts/fix_table_spacing.py` on every push to `main` touching `docs/**/*.md`, then auto-commits as `github-actions[bot]`.

- Adding a new rulesheet file is enough; the bot inserts the row into `docs/rulesheet-master-list.md`. Released/Designer/Rules columns are intentionally left blank for humans.
- Gotcha: the script only inspects the most recent commit (`git diff HEAD~1 HEAD`). If a new rulesheet reaches `main` in an older commit (e.g. squashed/reverted after the bot ran), it never appears in the master list — fix by adding the row manually or re-adding the file.
- Master-list links are root-relative without extension: `/{manufacturer-dir}/{filename-stem}`.

## Markdown conventions (kramdown)

- Tables render only with a blank line immediately above and below them. `scripts/fix_table_spacing.py` fixes this automatically in CI and is idempotent; run `python scripts/fix_table_spacing.py` locally to pre-empt the bot commit.
- Rulesheets contain a table of contents linking to `#heading--xxx` anchors declared on headings as `## Section {#heading--xxx}`. Never strip these heading anchor IDs — history shows repeated breakage from lost TOC links. The master list's own section anchors (`{#heading--stern}` etc.) are parsed by the update script; don't rename them.

## Linting / pre-commit

- `.pre-commit-config.yaml` runs `typos` (config: `.typos.toml`), end-of-file-fixer, LF line endings, trailing-whitespace, and `no-commit-to-branch main` (so commit on a branch, not locally to `main`).
- When `typos` flags legitimate game-specific proper nouns, add a per-file override in `.typos.toml` (`[type.<name>-overrides]` with `extend-glob` + `extend-words`) rather than changing the text.
