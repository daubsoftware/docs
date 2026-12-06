# Daubs Documentation

End-user documentation for Daubs, built with [Mintlify](https://mintlify.com)

## Structure

- `docs.json`: navigation, Mint theme, colors, Raleway and search
- `style.css`: the Daubs look on top of the theme, with the same oklch tokens as `marketing/` in light and dark
- `favicon.png` and `logo/`: the same logo as www.daubs.app, for light and dark
- `index.mdx`, `quickstart.mdx`, `getting-started/`, `daubs/`, `chat/`, `tools/`, `account/`, `troubleshooting.mdx`: the guide

## Local preview and checks

```bash
npx mint dev
npx mint validate
npx mint broken-links
```