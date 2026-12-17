# Smapifan Portfolio

A responsive personal portfolio powered by one central configuration file.

## Data.json

All site content and configuration lives in the repository-root `Data.json`:

- Profile name, headline, introduction and focus areas
- Project names, descriptions, categories, statuses and tags
- Nine language packs: German, English, Spanish, French, Italian, Portuguese, Japanese, Chinese and Russian
- UI translations, language names and flags
- Theme colors and browser-editor settings

The website loads this file at runtime. There are no separate translation JSON files and project cards do not contain external links.

## Built-in Data.json editor

Open **Data editor** in the page header to edit the complete JSON file.

1. Edit the JSON in the built-in editor.
2. Select **Validate JSON** to check its syntax and required structure.
3. Select **Apply changes** to preview and save the override in the current browser.
4. Select **Download Data.json** to export the updated file.
5. Replace the repository's root `Data.json` with the downloaded file to publish your changes.

The editor is client-side only. It never writes to GitHub or changes the repository automatically. **Load server version** discards the browser-local override and reloads the committed configuration.

## Local development

Serve the repository root with any static web server so the browser can fetch `Data.json`. Opening `index.html` directly as a `file://` URL may block the JSON fetch in some browsers.

GitHub Pages can serve the site directly from the repository's configured publishing branch.
