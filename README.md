# Reusable Neon Portfolio

A static, responsive portfolio template powered by one central configuration file: `Data.json`.

## Two separate pages

- **`index.html`** — the public portfolio homepage. It displays the profile, projects, optional project links and the language selector. It can be reused by anyone: fork or copy the repository and customize `Data.json`.
- **`editor.html`** — a separate editor for the complete `Data.json`. It validates the JSON, applies a browser-local preview, downloads the file and can restore the server version.

The homepage does not contain the editor. Visitors can use the public homepage without opening the editor.

## Configure the site in Data.json

All public content and configuration lives in the repository-root `Data.json`:

- Site name, localized page titles and descriptions
- Profile name, headline, introduction and focus areas
- Project cards, descriptions, categories, statuses and tags
- Optional project links
- Nine language packs: German, English, Spanish, French, Italian, Portuguese, Japanese, Chinese and Russian
- Theme colors and UI scaling configuration

### Optional project links

Each entry in the `projects` array may include a `url` field. If it is present, the homepage displays an **Open project** link on that card. The optional `linkLabel` property can provide a translated label.

Example:

```json
{
  "id": "my-project",
  "name": "My Project",
  "category": { "de": "Tool", "en": "Tool" },
  "status": "development",
  "tags": ["C#", "Web"],
  "description": { "de": "Projektbeschreibung", "en": "Project description" },
  "url": "https://github.com/username/my-project",
  "linkLabel": { "de": "Projekt ansehen", "en": "View project" }
}
```

Links may use `http://`, `https://` or same-site relative paths. Executable schemes such as `javascript:` are rejected.

## UI scaling

The homepage supports two scaling modes in the floating display settings:

- **Automatic:** calculates a scale from the viewport width and the limits in `Data.json`, then updates when the window is resized.
- **Manual:** lets the visitor choose a scale with the slider. The manual value overrides automatic scaling.

The selected mode, scale, compact layout and motion preferences are saved in that visitor's browser. The limits and default mode remain configurable in `Data.json`.

## Using the editor

1. Open `editor.html`.
2. Edit the complete JSON document.
3. Choose **Validate JSON** to check its syntax and required structure.
4. Choose **Apply changes** to preview and save an override in the current browser.
5. Choose **Download Data.json** to export the updated file.
6. Replace the repository-root `Data.json` with that downloaded file to publish the changes.

The editor does not write to GitHub automatically. Browser-local changes are shared with `index.html` on the same origin and browser, but they are not visible to other visitors until the updated file is published.

## Local development and hosting

Serve the repository root with any static web server so both pages can fetch `Data.json`. Opening either HTML file directly as a `file://` URL may block JSON requests in some browsers.

GitHub Pages can serve the site directly from the repository's configured publishing branch.
