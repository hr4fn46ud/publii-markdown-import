# Changelog

## 1.2.1 — 2026-12-26

- Send tags that share a Publii slug (such as IT and it, or C and C++) only once. Previously Publii rejected the post, leaving an incomplete draft and stopping the import.
- Leave theme-specific post options on "use global configuration" instead of fixing the current global values on every imported post.
- Skip only the affected file when no URL slug can be created, after trying the filename; the rest of the batch continues.
- Accept Jekyll and Hugo timestamps such as 2026-10-25 10:00:00 +0100, and treat empty dates as absent.
- Keep a trailing hash in headings such as "# Learning C#", and parse headings with long whitespace runs without freezing.
- Treat an opening horizontal rule followed by a blank line as content instead of unclosed front matter.
- Keep files with identical names from different dropped folders, show their relative paths, and use the folder name for index.md files without a title.
- Report dropped folders that exceed 500 files or cannot be read instead of truncating or ignoring them; skip hidden files and folders.
- Stop reporting mailto and tel links as local paths.
- Update js-yaml from 4.1.1 to 4.3.3.
- Check the versions in package.json and README.MD during the build, and keep hidden local files out of the source archive.

## 1.2.0 — 2026-11-21

- Search dropped folders recursively and import the Markdown files inside them; non-Markdown files inside folders are ignored.
- Fail the build when the version in plugin.json, ui.js, and index.html drift apart; add a --check-versions flag and build tests for it.
- Run the Playwright browser interface tests in GitHub Actions and add an npm run test:browser script.
- Declare the required Node.js version in package.json and cover the version checks in CI.

## 1.1.0 — 2026-10-26

- Follow Publii's active interface language automatically and react to live language changes.
- Include independent English and German JSON catalogs with regional-language and per-message English fallback.
- Localize labels, errors, warnings, import results, accessibility labels, and date formatting while preserving imported content.
- Discover and validate additional translation files during the build; bundle all translations locally without runtime downloads.
- Add a translation guide, locale tests, compiler-validation tests, and English/German browser coverage.

## 1.0.1 — 2026-10-25

- Use English throughout the plugin interface, metadata, validation errors, warnings, and status messages.
- Set the interface language and date display locale to English.
- Translate and rename sample files and test fixtures; retain Unicode input coverage.
- Update documentation, submission materials, and browser previews for the English interface.
- Preserve original version 1.0.0 application screenshots as historical evidence.
- Keep all project source comments in English and retain the MIT license notices.

## 1.0.0 — 2026-10-25

- Import standard Markdown files as editable Publii draft posts.
- Read optional YAML front matter for titles, slugs, dates, descriptions, and tags.
- Select multiple files, preview source, choose an author, and skip existing slugs.
- Preserve Markdown source and stop further writes when a save is not confirmed.
- Include English documentation, examples, automated tests, and reproducible packages.
- Release the project under the MIT License; retain the bundled MIT-licensed js-yaml notice.
