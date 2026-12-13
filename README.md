# privaku-news-packs

Generated static news packs for the Privaku News SDK (Infinite by Privaku, Privaku Pulse).

- Contents: published as **GitHub Release assets only** (no pack files are committed here).
- Latest: `https://github.com/2020-DEV-096/privaku-news-packs/releases/latest/download/manifest.json`
- Files: `manifest.json` (version, generatedAt, counts, sha256/bytes per file), `core.xz` / `full.xz` (LZMA snapshot packs), `delta-1h.json.gz`, `delta-6h.json.gz`, `delta-24h.json.gz`.
- Rights: link tier only (headline, link, short excerpt, source). Aggregator-sourced and internal-only stories are excluded before publishing, and every payload passes an automated rights and secrets check.
- Cadence: at most one release per hour (max 24 a day); releases older than 24 hours are removed.

Story headlines and excerpts belong to their publishers; each item links to the original article.
