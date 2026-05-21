# Contributing to mink-sheets

Thank you for contributing calculation sheets to **Mink — みんなの計算ひろば**!

## Sheet structure

Each sheet lives in its own directory under `sheets/`:

```
sheets/
  your-sheet-slug/
    sheet.aelm        # AELM DSL source (self-contained, no `use` of private libs)
    meta.json          # Metadata (title, summary, tags, author, license, i18n)
```

## meta.json format

```jsonc
{
  "slug": "your-sheet-slug",         // URL-friendly, matches directory name
  "version": 1,                      // Incremented on each merge by CI
  "title": {
    "ja": "日本語タイトル",
    "en": "English Title"
  },
  "summary": {
    "ja": "日本語の概要（1-2文）",
    "en": "English summary (1-2 sentences)"
  },
  "category": "filter",              // One of the IDs in categories.json
  "tags": ["rc", "lpf", "passive"],  // Normalized tag IDs (see tags.json)
  "author": {
    "provider": "github",
    "id": "your-github-username",
    "handle": "your-github-username",
    "url": "https://github.com/your-github-username"
  },
  "i18n": {
    "source_locale": "en",           // "ja" or "en"
    "ai_translated": [],             // Locales auto-translated by AI
    "human_reviewed": ["en"]         // Locales verified by a human
  },
  "license": "CC-BY-4.0",
  "created_at": "2026-05-21",
  "updated_at": "2026-05-21",
  "renderer_min_version": "0.6.0"
}
```

## Guidelines

1. **Self-contained AELM** — Your `sheet.aelm` must be valid AELM DSL. Use only standard library parts (`passive.alib`, `sources.alib`, `semiconductor.alib`, `measurement.alib`).
2. **Bilingual metadata** — Provide both `ja` and `en` for `title` and `summary` if possible. If you only know one language, set `source_locale` to that language and leave the other empty — AI translation will fill it in.
3. **Category** — Pick one from `categories.json`. If none fits, use `"other"`.
4. **Tags** — Use normalized tag IDs from `tags.json`. You may add new tags.
5. **License** — Default is `CC-BY-4.0`. You may choose another open license.
6. **Original work** — You must own the rights to the content or confirm it is in the public domain.

## Submitting

You can submit sheets in two ways:

- **Via the Mink website** — Use the submit form at [mink.alphaelements.co.jp/submit](https://mink.alphaelements.co.jp/submit). A PR will be created automatically.
- **Via GitHub PR** — Fork this repo, add your sheet directory, and open a pull request.

## Review process

All submissions are reviewed before merging. We check for:
- Valid AELM syntax
- Correct meta.json structure
- Appropriate content and licensing
