<img src="https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/markdown-importer/thumbnail.svg" alt="Markdown Importer logo" width="120" height="120">

# Markdown Importer

[![CI](https://github.com/hr4fn46ud/publii-markdown-import/actions/workflows/ci.yml/badge.svg)](https://github.com/hr4fn46ud/publii-markdown-import/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Import standard Markdown files into **Publii 0.48.1 or later** as editable draft posts. Markdown source is preserved for further editing in Publii's Markdown editor.

The plugin is called **Markdown Importer**. This repository is named **publii-markdown-import**.

## Download

Download **[Markdown-Importer-1.2.1.zip](https://github.com/hr4fn46ud/publii-markdown-import/releases/latest/download/Markdown-Importer-1.2.1.zip)** from the [latest release](https://github.com/hr4fn46ud/publii-markdown-import/releases/latest).

Use the plugin ZIP for installation. The source archive and GitHub's automatically generated source downloads are not plugin installation packages.

## Screenshots

The English interface is shown below. The plugin automatically follows Publii's interface language. These current previews were captured by the browser test of version 1.1.0 using a simulated Publii connection; apart from the footer version, the interface is identical to 1.2.1.

![English Markdown Importer interface](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/verification/markdown-importer-preview.png)

<details>
<summary>Current German interface preview</summary>

![German Markdown Importer interface](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/verification/markdown-importer-de.png)

</details>

<details>
<summary>Original application screenshots: version 1.0.0 (historical German interface)</summary>

These original screenshots were supplied by the author from the running Publii application. They retain their nominal 144 dpi resolution metadata and document the earlier version; they have not been translated or altered.

![Markdown Importer 1.0.0 options in Publii](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/submission/screenshots/01-options.png)

![Markdown files ready for import](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/submission/screenshots/02-file-selection.png)

![Markdown Importer installed in Publii](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/submission/screenshots/03-installed-plugin.png)

![Successful import of 20 draft posts with no skipped files](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/submission/screenshots/04-import-completed.png)

![Publii post list showing 20 drafts after import](https://raw.githubusercontent.com/hr4fn46ud/publii-markdown-import/main/submission/screenshots/05-imported-drafts.png)

</details>

The [submission materials](https://github.com/hr4fn46ud/publii-markdown-import/tree/main/submission) include the original screenshots, marketplace icon, and a short English description with a feature list.

## Installation

1. Open Publii's application menu, then select **Plugins → Install Plugin**.
2. Select **Markdown-Importer-1.2.1.zip** without extracting it.
3. Open the target website.
4. Find **Markdown Importer** under **Tools & Plugins**, enable it, and open its settings.
5. Select one or more Markdown files, or drag them into the file selection area.
6. Select an existing Publii author and review the detected titles, tags, dates, and warnings.
7. Click a title to preview the Markdown source.
8. Optionally enable removal of the opening main heading when it matches the post title. By default, the heading is preserved.
9. Start the draft import and keep the plugin view open until it finishes.
10. Open the imported posts from Publii's post list, review them, and publish when ready.

**Interface language:** follows Publii's application language automatically. English and German are included, with English as the fallback for unsupported languages and missing translations. Regional variants such as de-DE and de-AT are recognized. Native file-picker controls follow the operating system's language; imported content stays unchanged.

No additional runtime installation is required. Node.js and Python are only needed for development and packaging.

## Language support

The plugin reads Publii's active application language from its Vue I18n locale. Labels, messages, validation errors, warnings, results, and date formatting follow that locale, including changes while the plugin view is open. The website's content language does not control the interface.

Translations are maintained independently in [options/locales](https://github.com/hr4fn46ud/publii-markdown-import/tree/main/markdown-importer/options/locales), one JSON file per language. Additional languages can be added without editing plugin logic; missing messages use English. All catalogs are bundled locally.

See [TRANSLATING.MD](https://github.com/hr4fn46ud/publii-markdown-import/blob/main/TRANSLATING.MD) for the file format, placeholders, validation, and packaging steps. The manifest description and source comments remain English.

## Features

- Automatic matching of Publii's interface language, with English and German catalogs and English fallback.

- Multiple-file selection and drag-and-drop for .md, .markdown, and .mdown files. Dropped folders are searched recursively for Markdown files.
- UTF-8 with or without a byte-order mark; Windows and Unix line endings.
- Optional YAML front matter.
- Markdown source retained in Publii's Markdown editor.
- Post titles taken from front matter, the opening main heading, or the filename.
- Author selection from existing authors on the target website.
- Tags, publication dates, descriptions, and custom slugs from supported front matter.
- Draft-only imports, regardless of any publication status in the source.
- Existing slugs skipped by default, including duplicates within the same batch.
- Per-file validation and import results.
- Local processing with no plugin network requests or telemetry.

The importer creates new posts. It does not update or overwrite existing posts. When duplicate skipping is disabled, Publii adds a suffix to conflicting slugs.

## Supported front matter

Front matter must appear at the beginning of the file, start with a line containing three hyphens, and end with another three-hyphen line or a line containing three dots.

| Field | Imported value |
| --- | --- |
| title | Post title. Falls back to an opening ATX or Setext level-one heading, then the filename. For index.md inside a dropped folder, the folder name is used. |
| slug | Requested URL slug, normalized by Publii. Falls back to the title. |
| date | ISO calendar date or ISO timestamp. The variants 2026-10-25 10:00:00 +0100 (Jekyll, Hugo) are accepted too. |
| published | Alternative date field when date is absent. Boolean values are not treated as dates. |
| description | Post meta description. |
| excerpt | Alternative description when description is absent. |
| tags | YAML list or comma-separated string of tag names. |
| categories | Additional tags, merged with tags. Names that Publii maps to the same tag slug are sent once. |

~~~markdown
---
title: "My first imported post"
slug: my-first-imported-post
date: 2026-10-25T10:00:00+01:00
description: A short description of the post.
tags:
  - Markdown
  - Publii
categories:
  - Tutorials
---

# My first imported post

This **Markdown** remains editable in Publii.

## A section

- First item
- Second item
~~~

A file without front matter works as well:

~~~markdown
# A simple post

The opening heading supplies the title.
~~~

Calendar dates use the YYYY-MM-DD format. For timestamps, include Z or an explicit UTC offset when the time must be unambiguous. A timestamp with a time but no offset uses the system's local timezone. A date-only value is parsed as UTC midnight.

The repository includes [sample files](https://github.com/hr4fn46ud/publii-markdown-import/tree/main/examples).

## Limits and unsupported features

- Maximum 500 files per import list.
- Maximum 10 MiB per file.
- Maximum 64 KiB of YAML front matter.
- Input must be valid UTF-8. Invalid files are marked individually; valid files can still be imported.
- **Local images, attachments, and featured images are not copied.** Relative references remain in the Markdown and must be adjusted in Publii. The importer warns about common relative image and reference paths; this is not a complete Markdown link analysis.
- External image URLs remain unchanged.
- Links to other imported .md files are not rewritten to Publii URLs.
- Posts are supported; hierarchical pages are not.
- No ZIP import. Files inside dropped folders are imported recursively; non-Markdown files and hidden items (names starting with a dot) inside folders are ignored.
- Front-matter author values are replaced by the author selected in the importer.
- Front-matter status and draft values do not control publication. Every imported post is a draft.
- Template, layout, custom fields, and featured-image metadata are not imported.
- TOML and JSON front matter, MDX, Obsidian-specific syntax, and other system-specific extensions are not interpreted.
- The preview shows source text. Rendering support for Markdown extensions is determined by Publii and the active theme.

Each post is saved separately. If an import fails partway through, completed drafts remain available. If Publii does not confirm a save, the importer stops further writes. Check the post list before attempting another import.

## Compatibility and implementation

The custom interface uses Publii's plugin settings mechanism, usePluginSettingsView. Imports use the existing internal app-post-save communication channel and the current website from Publii's Vue store.

Posts are saved through Publii's own post class. The plugin does not directly write SQL or modify the WordPress importer.

**The internal integration may change in future Publii releases.** The reference version and actual backend test target are **Publii 0.48.1 on macOS**. The plugin checks for the required connection before allowing an import. Earlier versions are not advertised as supported.

Public references:

- [Publii plugin developer documentation](https://github.com/GetPublii/Publii/discussions/1359)
- [Publii source code](https://github.com/GetPublii/Publii)
- [Installing Publii plugins](https://getpublii.com/docs/plugins.html)

## Development

### Requirements

- Node.js 18 or later for core tests.
- Python 3.9 or later for packaging.
- Playwright with Chromium for optional browser tests.
- An installed copy of Publii for optional native integration tests.

All plugin runtime files are bundled, including **js-yaml 4.3.3**. No package installation is needed to run the core tests or build the archives.

### Core tests

~~~sh
npm test
~~~

The JavaScript suite covers Markdown preservation, front matter, Unicode, dates, malformed input, duplicate handling, draft payloads, concurrent imports, uncertain save outcomes, locale detection, regional variants, per-key fallback, and language switching.

Translation build validation is tested separately:

~~~sh
python3 -m unittest discover -s tests -p 'test_*.py'
python3 build.py --check-locales
~~~

### Build packages

~~~sh
python3 build.py
~~~

The build creates:

~~~text
dist/
  Markdown-Importer-1.2.1.zip
  Markdown-Importer-1.2.1-Source.zip
  SHA256SUMS.txt
~~~

The installer has exactly one top-level directory, markdown-importer, and includes the manifest, runtime files, documentation, and license notices. Archives use deterministic metadata and are checked for ZIP integrity.

### Optional browser tests

Install Playwright and its Chromium headless browser:

~~~sh
npm install --no-save --package-lock=false playwright
npx playwright install chromium --only-shell
npm run test:browser
~~~

PLAYWRIGHT_MODULE may point to an existing Playwright installation. PLAYWRIGHT_BROWSERS_PATH may specify a browser cache directory. GitHub Actions runs these browser tests on every push and pull request.

The browser test uses a simulated Publii store and communication bridge. It checks English/German detection, live language switching, regional variants, English fallback, translated errors, preserved source content, file selection, draft imports, duplicate handling, invalid UTF-8/YAML, safe display of HTML/script text, and the guard against use outside Publii.

### Optional native Publii integration test

Build the plugin first, then run the test using Publii's bundled Node runtime. On macOS with the default installation path:

~~~sh
python3 build.py
ELECTRON_RUN_AS_NODE=1 /Applications/Publii.app/Contents/MacOS/Publii tests/publii-integration.cjs
~~~

Set PUBLII_ASAR if app.asar is installed elsewhere.

The test uses Publii's actual ZIP extractor, plugin loader, post class, and native SQLite library. It creates a temporary test website, verifies the saved posts and duplicate behavior, then removes that temporary website. It does not modify existing websites.

### Verification status

- 46 JavaScript tests and 13 build-validation tests passed for version 1.2.1.
- Browser interface tests passed for versions 1.1.0 through 1.2.1, including English/German selection, live switching, and fallback; GitHub Actions runs them on every push.
- Native backend and plugin package checks passed for version 1.1.0 against Publii 0.48.1; they have not been repeated inside the application for 1.2.1. The 1.2.1 import path was checked on Linux against the post class from the Publii 0.48.4 source with Node's built-in SQLite instead of Publii's native library.
- Author-supplied screenshots show version 1.0.0 installed and running in Publii, a completed import of 20 drafts with zero skipped files, and the resulting 20 drafts in Publii's post list. This provides application-level evidence for the manual import workflow; the images do not inspect every post's content or subsequent editor save operations.
- Windows and Linux have not been independently tested.

See [the test report](https://github.com/hr4fn46ud/publii-markdown-import/blob/main/verification/TEST-REPORT.md) for the recorded scope and limits.

GitHub Actions runs JavaScript and build-validation tests, checks the version stamps and the generated locale bundle, runs the Playwright browser interface tests, builds the packages, and uploads the resulting artifacts on pushes and pull requests.

## License

The plugin, documentation, examples, and project code are released under the **[MIT License](LICENSE)**.

The bundled js-yaml parser is also MIT-licensed. Its original copyright and permission notice is preserved in [js-yaml.LICENSE](https://github.com/hr4fn46ud/publii-markdown-import/blob/main/markdown-importer/options/vendor/js-yaml.LICENSE).
