# MX Bilingual SEL Extension for AIOStreams

An AIOStreams template extension designed to run **alongside [Tamtaro Complete SEL Setup](https://github.com/Tam-Taro/SEL-Filtering-and-Sorting)** for Mexican Spanish (`es-mx` / Latino), Castellano Spanish (`es`), English, and Anime watchers.

It leaves your existing **addons, debrid services, API keys, regexes, and variants untouched**, and can be **re-run anytime** to tweak language order, toggle bilingual priority, or change stream counts per quality.

## Features

- **Reorderable Language Priority**:
  - `Latino (es-mx) → Spanish (es) → English` *(default)*
  - `Spanish (es) → Latino (es-mx) → English`
  - `Latino (es-mx) → English → Spanish (es)`
- **Bilingual Priority Toggle**:
  - **ON** *(default)*: Pushes Dual Spanish/Latino + English streams to the top of each language tier.
  - **OFF**: Keeps bilingual streams, but sorts purely by language → resolution → quality (so a 4K Spanish-only stream beats a 1080p Dual stream, and a 4K Dual stream beats a 1080p Spanish-only stream).
- **Latino `.mp4` Safeguard**: Detects Latino releases using both language tags and filename keywords (`lat`, `latino`, `dual lat`, `es-mx`, `es-419`, `es-la`, `latam`, `cinecalidad`, excluding `Latvian`), and excludes them from pure Castellano/Spanish so Media Info's generic `spa` tag never misclassifies them.
- **Configurable Stream Counts & Spillover**:
  - Set `4K / 2K Streams Per Language` (default `3`) and `1080p Streams Per Language` (default `3`) — total `6` per bucket, `18` total.
  - Unused 4K slots roll into 1080p; unused primary-language slots spill into secondary Spanish & English.
  - Lower resolutions (`720p` and below) are dropped whenever 4K/1080p exist for that language; otherwise falls back to `720p`, then lower resolutions.
- **Unreleased Movies Fallback**: Keeps `CAM`/`TS`/`TC`/`SCR` (primary language first) when ≤ 3 real cached HD releases exist, and hides them once HD releases appear. Can also be disabled entirely.
- **Spanish Tracker Year Support**: Optionally disables strict year matching so releases missing years (`NewPCT1`, `AtomoHD`, `DonTorrent`, `MicroHD`) aren't dropped while wrong years outside ±1 are still filtered.
- **Anime Priority**:
  - `Original+EN Dual → Original Subbed → Dual+EN → EN Dub → Latino Dub → Spanish Dub` *(default)*
  - `Latino Dub → Original+EN Dual → Original Subbed → Dual+EN → EN Dub → Spanish Dub`
  - `Dual Audio / Multi` always requires English so non-native dubs (e.g. Tamil/Hindi) never rank ahead of English.
- **Optional Tamtaro Formatter**: Preserves Tamtaro's live formatter (`✓`, `⛿`, and all icons) with evenly-spaced language flags.

## Setup

### 1. Apply Tamtaro Complete SEL Setup first
Import Tamtaro's template as usual to set up your debrid services, addons, regexes, and API keys.

### 2. Add this extension template
**Option A — Auto-updating via `TEMPLATE_URLS` (recommended for self-hosters):**

Add the raw template URL to your AIOStreams `.env` `TEMPLATE_URLS`:

```env
TEMPLATE_URLS=["https://raw.githubusercontent.com/Tam-Taro/SEL-Filtering-and-Sorting/refs/heads/main/Tamtaro-All-Templates-for-AIOStreams.json", "https://raw.githubusercontent.com/Vidhin05/Releases-Regex/refs/heads/main/all-templates.json", "https://raw.githubusercontent.com/HSlightsteel/mx-bilingual-setup/main/mx-bilingual-template.json"]
```

**Option B — Import directly in AIOStreams UI:**
1. Open AIOStreams → **Templates** → **Import from URL**.
2. Paste:
   ```
   https://raw.githubusercontent.com/HSlightsteel/mx-bilingual-setup/main/mx-bilingual-template.json
   ```
3. Run the setup wizard, choose your options, and save.

## Re-running Anytime
Because this template skips the Services step and cleanly overrides all filtering/sorting fields (`preferredLanguages`, `requiredLanguages`, `excludedLanguages`, `includedLanguages`, `preferredSubtitles`, `excludedQualities`, `excludedResolutions`, `sortCriteria` including `uncached`/`series`/`anime`/`cachedMovies`, `preferredStreamExpressions`, `excludedStreamExpressions` including the TorBox `200GB` uncached guard, `includedStreamExpressions` keeping `ISE.json`, `requiredStreamExpressions`, `resultLimits`, `selOverrides`, `enableSeadex`, `digitalReleaseFilter`, `excludeUncached*`, `yearMatching`, and optionally `formatter`), you can re-run it whenever you want to adjust stream counts, reorder Spanish variants, or toggle bilingual priority without losing your addons, API keys, or conflicting with Tamtaro's defaults.

## Credits
- Built as a companion extension for [Tamtaro's SEL-Filtering-and-Sorting](https://github.com/Tam-Taro/SEL-Filtering-and-Sorting).
