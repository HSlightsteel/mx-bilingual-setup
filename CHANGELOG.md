# Changelog

## [1.0.0] - 2026-12-20

### Added
- Initial release of **MX Bilingual SEL Extension** for AIOStreams, designed to layer cleanly on top of **Tamtaro Complete SEL Setup** without touching addons, services, API keys, regexes, or variants.
- **Language Priority Order** selector (`Latino (es-mx) → Spanish (es) → English`, `Spanish (es) → Latino (es-mx) → English`, and `Latino (es-mx) → English → Spanish (es)`).
- **Bilingual Priority toggle**: prioritize Dual Spanish/Latino + English streams within each tier, or rank purely by language → resolution → quality (e.g. 4K Spanish-only beats 1080p Dual).
- **Latino `.mp4` protection**: distinguishes Latino releases by filename keywords (`lat`, `latino`, `dual lat`, `es-mx`, `es-419`, `es-la`, `latam`, `cinecalidad`, excluding `Latvian`) and excludes them from pure Castellano/Spanish so Media Info `spa` tags never demote or misclassify them.
- **Configurable stream counts** (`streams4kPerLang`, `streams1080pPerLang`, `animeMaxStreams`) with dynamic cross-resolution and cross-language spillover plus lower-resolution cutoffs whenever 4K/1080p exist.
- **Filtering & Quality Options**: exclude uncached streams (resetting uncached sub-filters), allow unknown-year movie releases for Spanish trackers (`NewPCT1`, `AtomoHD`, `DonTorrent`, `MicroHD`), keep unreleased `CAM`/`TS`/`TC`/`SCR` fallback (primary language first) when ≤ 3 real cached HD releases exist, keep `enableSeadex: true` and `digitalReleaseFilter.enabled: false`, keep TorBox `200GB` uncached download guard, and exempt Latino/Spanish encodes from `TRaSH Low Bitrate`.
- **Full Tamtaro override parity**: clears any conflicting Tamtaro `requiredLanguages`, `excludedLanguages`, `includedLanguages`, `excludedQualities`, `excludedResolutions`, `requiredStreamExpressions`, `resultLimits`, and `includedStreamExpressions` (retaining `ISE.json`), and sets complete `sortCriteria` (`global`, `series`, `anime`, `cached`, `uncached`, `cachedMovies`).
- **Anime Audio Priority** options with English-required Dual Audio/Multi (prevents non-native dubs like Tamil/Hindi from ranking ahead of English).
- **Optional Tamtaro Formatter** with cleanly-spaced language flags preserving all icons (`✓`, `⛿`, etc.).
