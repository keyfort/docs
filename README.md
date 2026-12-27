# Keyden Documentation

Documentation for [Keyden](https://github.com/keyfort/keyden), served at [docs.keyden.io](https://docs.keyden.io). When behavior changes in that repository, update the matching page here.

## Local Preview

```bash
npx mint@latest dev
```

Open `http://localhost:3000` to preview changes live.

## Validation

Every pull request automatically runs:

```bash
npx mint@latest validate
```

## Structure

- `docs.json` — Mintlify v2 (`aspen`) configuration, Docket 02 palette, navigation, and footer
- `docs/` — Public `.mdx` guides, API reference, CLI/SDK docs, `style.css`, and vector brand assets
