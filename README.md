# mink-sheets

Calculation sheets for [**Mink — みんなの計算ひろば**](https://mink.alphaelements.co.jp).

This repository is the **single source of truth** for all sheet content on the Mink site. Sheets are written in [AELM DSL](https://github.com/alphaelements/aelm) and rendered in the browser via the aelm-renderer (WASM).

## Structure

```
sheets/
  <slug>/
    sheet.aelm          # Calculation sheet source
    meta.json            # Metadata (title, summary, tags, i18n, license)
categories.json          # Category master data (id / ja / en / icon)
tags.json                # Tag normalization dictionary
```

## How sheets reach the site

1. Sheets are merged into `main` in this repo
2. A GitHub webhook notifies Amplify Hosting
3. Amplify clones this repo and rebuilds the site (SSG)
4. New/updated sheets go live

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for submission guidelines.

## License

Sheets are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by default. Individual sheets may specify a different license in their `meta.json`.
