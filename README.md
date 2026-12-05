# Daubs Documentation

End-user documentation for Daubs, built with [Mintlify](https://mintlify.com).

## Structure

- `docs.json`: Navigation, Maple v2 theme, dark palette, fonts, and search settings
- `style.css`: Custom dark-mode surface overrides matching the Daubs interface
- `favicon.svg` and `logo/`: Brand assets for light and dark themes
- `index.mdx`, `quickstart.mdx`, `getting-started/`, `daubs/`, `chat/`, `tools/`, `account/`, `troubleshooting.mdx`: User guide pages

## Local Preview & Validation

```bash
npx mint dev
npx mint validate
npx mint broken-links
```