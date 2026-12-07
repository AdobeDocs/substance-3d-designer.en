# AGENTS.md

This file is the shared source of repository guidance for AI agents and code assistants.

## Substance 3D Designer documentation

This repository contains the documentation for Substance 3D Designer, written in Markdown and published on [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en). There is no application build step. Small Python authoring utilities and their unit tests are included alongside the content.

## Repository structure

* `help/` — documentation pages, reusable includes, and media.
* `help/guide/TOC.md` — the table of contents. Page entries use repository-root-relative links (`/help/...`); grouping entries may be plain labels with section anchors. `TOC.md` also carries page-tree metadata (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/` — shared assets, including icons and templates, plus legacy images. Put new page-specific media in the using page's `.resources` folder, not here; preserve shared assets and their references.
* `help/learning-tutorials/essentials/glossary/glossary.md` — the glossary, organized alphabetically with letter-heading anchors such as `#a` and `#m`.
* `help/_includes/snippets.md` — reusable snippets, including sample catalogue rows referenced with `{{sample-<slug>}}`.
* `metadata.md` — repo-level front matter (cloud/solution/product IDs, `git-repo`, etc.) that is inherited by every `TOC.md`. Only edit this for repo-wide metadata changes; page-specific metadata belongs in the page's own front matter.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` — publishing-pipeline configuration (redirects, link-check exceptions, lint rule overrides, pipeline options).
* `.agents/skills/` — repository-local authoring skills for Experience League Markdown and node-reference pages.
* `scripts/generate-sample.py` — Python utility that adds or replaces a sample snippet, inserts its catalogue reference, and copies its download and illustration into the catalogue's resources folder.
* `tests/test_generate_sample.py` — unit tests for the sample generator.
* `fix-image-names.py` — one-off utility that renames `help/assets` images with parenthesized suffixes (e.g. `foo(1).png` → `foo_1.png`) and rewrites every Markdown reference to match. Not part of any regular workflow; run manually only when such filenames reappear.

## Folder/TOC convention

Follow the existing section's folder layout rather than deriving paths from TOC labels. Some existing directories use shortened or historical names, and some pages live directly inside a section folder.

* New standalone pages normally use `<page-name>/<page-name>.md`, with kebab-case names.
* Node-reference pages use the stricter per-node folder convention described below.
* Page-specific media (images, GIFs, videos) lives beside the Markdown file in `<md-file-name>.resources/`.

When adding or moving a navigable page, update `help/guide/TOC.md` and affected internal links together. Reusable includes are not navigation pages. Check `redirects.csv` when changing an existing published page's path.

## Node reference pages

The node-library trees (e.g. `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) are a distinct page type with their own consistent layout: an icon/description HTML table, followed by anchored `## Inputs` / `## Outputs` / `## Parameters` tables (`#inputs`/`#outputs`/`#parameters`) and an `## Examples` gallery. They use the **minimal** front matter (only `title` + `description`), not the regular content-page block below — modeled on `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`. Embedded media (icon, example images/GIFs) live in a sibling `<node-name>.resources/` folder next to the page, referenced relatively. Use the `generate-node-documentation` skill (if present) for the full authoring template.

## Page front matter

Preserve the front matter of existing pages unless the task requires a metadata change. Newer pages may use only `title` and `description`; many regular content pages retain this legacy block:

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

Keep `description` accurate and concise — it is used for SEO/search snippets.

## Content authoring rules

* English is the source of truth; all other languages are translated from it.
* All links to other documentation pages must be **relative** links; all links to external resources must be **absolute** links.
* Content is written in GitHub-flavored Markdown with Experience League's custom extensions/gotchas, documented [here](https://experienceleague.adobe.com/en/docs/contributor/contributor-guide/writing-essentials/markdown). Read `.agents/skills/write-experience-league-markdown/SKILL.md` before editing pages under `help/`; also read `.agents/skills/generate-node-documentation/SKILL.md` for node-reference changes.
* Every submitted change goes through automated lint checks and link validation in CI (see below) — check `markdownlint_custom.json` and `linkcheckexclude.json` before assuming a rule applies or a link needs fixing.

## Validation / CI

* `.github/workflows/validate-articles.yml` runs on PRs targeting `main`, pushes to `main`, manual dispatch, and PR comments containing `retest`, calling the shared `Adobe-Enterprise-Docs/workflows` reusable workflow to lint Markdown and validate links. There is no local equivalent script for publishing validation in this repo — CI is the source of truth for those checks.
* For changes to the sample generator, run `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` from the repository root. The generator and its tests require PyYAML (`import yaml`); there is no dependency manifest. These tests are separate from the article-validation workflow.
* `.github/workflows/mirror.yml` mirrors `main` to the public repo on push; it is infrastructure, not something content changes need to touch.
* `markdownlint_custom.json` extends the shared `markdownlint.json` ruleset and disables several rules (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040) that conflict with Experience League's custom Markdown extensions (e.g. inline HTML, non-standard emphasis). Don't "fix" content to satisfy these disabled rules.
* `linkcheckexclude.json` whitelists link patterns (currently `example.com`/`example-end.com`) that the link checker should skip.

## Working conventions

* This is release-note-heavy documentation — release notes live under `help/release-notes/`, one folder per version (e.g. `version-16-0`), plus `all-changes` and `old-versions` aggregation pages. Follow the existing version folder as a template when adding a new release.
* To add a sample with the utility, run `python3 scripts/generate-sample.py <sample.yml>`. The YAML requires non-empty string fields `Title`, `File` (`.sbs` or `.zip`), `Description`, `Illustration` (`.png`, `.jpg`, or `.jpeg`), and `Minimum version` (`<int>.<int>.<int>`). Asset paths are resolved relative to the YAML file. The utility prompts before replacing existing samples or assets.
* Keep sample definitions in `help/_includes/snippets.md`, references in `help/learning-tutorials/all-samples/all-samples.md`, and assets in its `all-samples.resources/` directory in sync. Preserve the `<!-- sample-item -->` insertion marker.
