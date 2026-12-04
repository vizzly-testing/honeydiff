# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.19.0] - 2026-12-04

### Changed

- ✨ Group regions into changes with drawable outlines (#45)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.18.0...v0.19.0

## [0.18.0] - 2026-11-11

### Added

- You know when one small tweak to a shared nav or footer shows up as a diff in every single
  screenshot? Honeydiff can now spot those repeats for you. Pass `changeBlocks: true` to `compare`
  and you'll get `difference.changeBlocks` back.

  Each block groups nearby changed regions into what a person would call one change, then gives it
  a `signature` based on its pixels instead of where it sits on the page. So the same change gets the
  same signature on a short page, a tall page, or below a banner that pushed everything down. Group
  by signature and you can review a repeated change once instead of fifty times.

  Matching is exact on purpose. Two blocks only share a signature when every pixel in them is the
  same, because a fuzzy match can't tell a one-letter edit apart from text that moved half a pixel.
  The same edit on a different background, or right next to another change, gets its own signature.

  It's off by default, since hashing a big changed area takes real time on full-page diffs. On a real
  build with 148 changed screenshots it added about 4%, and leaving it off costs nothing at all.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.17.0...v0.18.0

## [0.17.0] - 2026-09-06

### Added

- Added `HONEYDIFF_THREADS` and `configureThreads()` for one process-wide
  Honeydiff compute budget.

### Changed

- Reduced `analyze` CPU and temporary memory by sharing luminance and structural
  metric work, with an exact-content fast path.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.16.0...v0.17.0

## [0.16.0] - 2026-08-03

### Added

- Added complete, data-only comparison results with reconciled pixel counts, exact retained regions, Delta E summaries, and explicit height-change data.
- Added `analyze` for SSIM, MS-SSIM, and GMSD across Rust, Node, and the CLI.
- Added optional diff, mask, and side-by-side artifacts without putting image data in the result.

### Changed

- Replaced metric include flags with four comparison settings: threshold, antialiasing, minimum region size, and height alignment.
- Node and CLI now return the same nested analysis shape serialized by Rust.
- Small suppressed regions now use bounded aggregate statistics instead of one object per region.
- `images_differ` and fingerprints now derive from the same comparison result.

### Removed

- Removed early-exit results, public diff-pixel coordinates, packed mask payloads, and encoded image data from comparison results.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.15.0...v0.16.0

## [0.15.0] - 2026-08-03

### Changed

- ✨ Improve diffs for single-block height shifts (#39)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.14.0...v0.15.0

## [0.14.0] - 2026-07-24

### Added
- Added opt-in, versioned `diffMaskEvidence` with a native analysis
  identity, bitmap dimensions, completeness, and exact 8-connected component
  facts derived from the retained pixels used by mask artifacts.

### Changed
- Named retained mask facts consistently around Honeydiff's diff-mask artifact:
  `diffMaskPixels`, `diffMaskComplete`, `diffMaskEvidence`, and
  `includeDiffMaskEvidence`.
- Diff-mask artifact generation reuses requested native evidence instead
  of repeating the comparison to recover filtered coordinates.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.13.1...v0.14.0

## [0.13.1] - 2026-07-23

### Changed

- 🐛 Bound antialiasing checks to shared image area

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.13.0...v0.13.1

## [0.13.0] - 2026-07-23

### Added
- Exposed retained mask pixel count, completeness, semantics version, and the
  installed package version for auditable mask consumers.

### Fixed
- Kept binary mask alpha opaque even when a transparent display diff color is
  requested.
- Kept requested pixel and cluster diagnostics from changing the diff mask
  or variable-height classification.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.12.0...v0.13.0

## [0.12.0] - 2026-07-19

### Fixed
- Prevented AA filtering from hiding thin border and divider recoloring by
  requiring cross-image raster displacement.
- Compared rendered RGBA appearance, including opacity changes, while ignoring
  hidden RGB under full transparency.
- Kept zero-threshold results and artifact masks consistent for low-alpha RGBA.
- Kept optional metrics independent from threshold and AA-filtered diff counts.
- Corrected small-image SSIM/MS-SSIM, GMSD boundaries, and exact artifact masks.
- Matched the authors' MS-SSIM pyramid, pooling, and direct weight semantics,
  plus GMSD's exact normalized constant and sample-deviation pooling.
- Made capped comparisons classify from observed pixel evidence regardless of
  cluster policy, preventing early exit from reporting false identity.
- Kept diff pixels and clusters null unless callers request them.
- Added Node boundary coverage for transparency, evidence privacy, exact RGBA,
  and metric independence.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.11.1...v0.12.0

## [0.11.1] - 2026-06-20

## What's Changed

### Fixed
- Recovered hot-path performance after the 0.11.0 metric correctness update:
  - Anti-aliasing now gathers sibling and edge context in one neighbor pass and skips Delta E work for exact RGB neighbor matches.
  - Exact/no-AA count-only comparisons scan raw RGB rows directly.
  - SSIM keeps the Gaussian-weighted 0.11 semantics while using a separable blur path for larger images and a direct small-image path where allocation overhead would dominate.
- Local Criterion runs on Apple Silicon now show the tall screenshot fixture faster than 0.10.3 (`~192ms` default and `~4.1ms` exact/no-AA), while synthetic full-surface gradient stress cases remain slower because stricter AA checks do more work.
- Documented the real benchmark tradeoff for the 0.11 metric changes instead of leaving the release note at “metric values can change.”

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.11.0...v0.11.1

## [0.11.0] - 2026-06-20

## What's Changed

### Changed
- SSIM, MS-SSIM, GMSD, and color vision deficiency simulation now align with the studies and standards cited in the docs. Metric values can change as a result.
- Screenshot contrast analysis is described as screening, and the default reports every detected WCAG color-pair failure unless callers opt into a max-contrast filter.
- Variable-height comparisons report GMSD for the overlapping image region.

### Fixed
- Anti-aliasing detection no longer hides flat full-surface color regressions.
- Variable-height comparisons keep a height-difference cluster visible even when `maxDiffs` caps the reported output below `minClusterSize`.
- `clusterMerge.maxHeightRatio` and `clusterMerge.maxWidthRatio` now reject `0`, while `maxContrastThreshold: 0` remains valid.
- Release packaging keeps npm assets included with the published package.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.10.3...v0.11.0

## [0.10.3] - 2026-05-19

## What's Changed

- ⚡ Speed up image comparison hot paths (#31)
- 🛠️ Resume current npm release

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.10.2...v0.10.3

## [0.10.2] - 2026-05-19

## What's Changed

- 🛠️ Remove release npm self-upgrade (#30)
- 🛠️ Harden release workflows (#29)
- 🧪 Give coverage tests more time (#28)
- 🛡️ Harden honeydiff production contracts (#27)
- 🐛 Fix honeydiff-core clippy warnings
- 🧪 Add diff contract test suite

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.10.1...v0.10.2

## [0.10.1] - 2026-03-11

## What's Changed

### Fixed
- Variable-height image comparisons now correctly return diff clusters for the height-difference region. Previously, when a baseline and current screenshot had different heights, `diffClusters` was empty even though `isDifferent` was `true` and `diffPixels` was non-zero — meaning callers had no bounding box to highlight. A synthetic cluster covering the full-width region at the height boundary is now included in `diffClusters`.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.10.0...v0.10.1

## [0.10.0] - 2026-02-03

## What's Changed

### Added
- **GMSD (Gradient Magnitude Similarity Deviation)** - New `includeGMSD` option for fast, edge-sensitive perceptual comparison
  - Returns `gmsdScore` in results (0.0 = identical, higher = more different)
  - Very fast compared to SSIM, ideal for detecting border/outline changes
  - Based on Xue et al. 2014 research paper
  - **Note:** In v0.10.0, GMSD required identical dimensions. Current releases calculate `gmsdScore` on the overlapping region for variable-height comparisons.
- **Cluster Merging** - New `clusterMerge` option to consolidate fragmented text regions
  - Simple API: `clusterMerge: true` enables with sensible defaults
  - Advanced API: Pass an object with `horizontalDistance`, `yBandTolerance`, `maxHeightRatio`, `maxWidthRatio`
  - Solves the "59 clusters for one date string" problem by intelligently merging nearby character-level changes into logical text regions
  - Uses SWT-inspired heuristics (Epshtein et al. 2010) for horizontal-biased text detection

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.9.0...v0.10.0

## [0.9.0] - 2026-01-26

## What's Changed

### Added
- **Diff Fingerprinting API** - New functionality for grouping similar diffs across different image comparisons. This enables batch-approving the same visual change that appears on multiple pages (e.g., header/footer updates).
  - `computeFingerprintSync()` - Generate a compact fingerprint from a diff result
  - `fingerprintSimilaritySync()` - Compare two fingerprints with a similarity score (0.0-1.0)
  - `fingerprintHashSync()` - Get a coarse hash for fast O(1) grouping
  - `DiffFingerprint` interface with rich metadata:
    - `zoneMask` - 4x4 spatial grid showing which regions are affected
    - `clusterCount`, `clusterPositions`, `clusterSizes` - Spatial distribution data
    - `diffMagnitude` - Bucketed size categories (tiny/small/medium/large/massive)
    - `avgIntensity`, `avgDensity` - Change characteristics
    - `hash` - Pre-computed coarse hash for grouping

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.8.1...v0.9.0

## [0.8.1] - 2026-01-09

## What's Changed

### Changed
- **Performance**: SSIM calculation is now 5x faster using integral images and parallel processing (#21)
  - Full HD (1920×1080) images: 239ms → 51ms (4.7× speedup)
  - 640×480 images: 35ms → 8.3ms (4.2× speedup)
- **Performance**: Skip SSIM calculation for identical images, saving ~250M operations per comparison (#20)
  - When images have no differences (or only anti-aliasing artifacts), SSIM returns 1.0 immediately
  - Particularly beneficial for visual regression test suites where most screenshots match their baselines

### Fixed
- Clean up duplicate entries in package.json files list

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.8.0...v0.8.1

## [0.8.0] - 2026-01-03

## What's Changed

### Added
- **Custom diff mask colors**: New `diffMaskColor` option allows customizing the highlight color in generated mask images. Supports both hex strings (`"ff0000"`, `"#ff0000"`, with optional alpha `"ff0000ff"`) and RGBA arrays (`[255, 0, 0]` or `[255, 0, 0, 255]`). This brings feature parity with the CLI's `--diff-color` flag.

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.7.1...v0.8.0

## [0.7.1] - 2025-12-11

## What's Changed

### Fixed
- Add missing JavaScript exports for image metadata functions (`getImageMetadata`, `getImageMetadataSync`, `getImageMetadataFromFile`, `getImageMetadataFromFileSync`) that were added in v0.7.0 but not properly exported

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.7.0...v0.7.1

## [0.7.0] - 2025-12-11

## What's Changed

### Added
- **Image Metadata API** - New functions to extract image dimensions, file size, and format without performing comparison
  - `getImageMetadata(buffer)` / `getImageMetadataSync(buffer)` - Extract metadata from Buffer
  - `getImageMetadataFromFile(path)` / `getImageMetadataFromFileSync(path)` - Extract metadata from file path
  - Returns `ImageMetadata` with `width`, `height`, `fileSizeBytes`, and `format` properties
  - Useful for storage tracking and billing purposes without needing to scan cloud storage buckets

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.6.0...v0.7.0

## [0.6.0] - 2025-12-10

## What's Changed

### Added
- **Noise filtering with `minClusterSize` option** - New option to filter out single-pixel rendering variance while catching real visual changes. Defaults to `2` (filters isolated pixels), can be set to `1` for exact matching or `3+` for more permissive detection. Clustering is automatically enabled when `minClusterSize > 1`.

### Changed
- **`isDifferent` now respects noise filtering** - When `minClusterSize` is set, small clusters below the threshold are filtered out, meaning `isDifferent` may be `false` even when `diffPixels > 0` (those pixels were classified as noise)
- **`diffPixels` reports raw count** - The raw pixel count is now unaffected by `minClusterSize` filtering, showing all differing pixels including those filtered as noise
- **Documentation improvements** - Added comprehensive documentation for the `minClusterSize` option in TypeScript types and README, including a behavior table and usage examples

### Fixed
- Height differences now always count regardless of clustering (structural changes are never filtered as noise)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.5.0...v0.6.0

## [0.5.0] - 2025-12-04

## What's Changed

### Changed

**⚠️ BREAKING CHANGE: Switched from YIQ to CIEDE2000 for perceptual color comparison**

The image comparison algorithm has been upgraded to use the industry-standard CIEDE2000 (Delta E) metric, providing superior perceptual accuracy compared to the previous YIQ approach.

**API Changes:**
- **Removed:** `colorThreshold` option (0.0-1.0 scale)
- **Removed:** `pixelTolerance` option (0-255 scale)
- **Removed:** `ignoreColors` option
- **Added:** `threshold` option using CIEDE2000 Delta E units with intuitive perceptual scale:
  - `0.0` = Exact pixel matching (strictest)
  - `1.0` = Just Noticeable Difference (JND) - barely perceptible to trained observers
  - `2.0` = **Recommended default** - ignores sub-pixel rendering variance, catches real differences
  - `3.0+` = Permissive - high tolerance for rendering variations

**Migration Guide:**
```typescript
// Before (v0.4.x)
const result = await compare('baseline.png', 'current.png', {
  pixelTolerance: 10,      // ❌ Removed
  colorThreshold: 0.1,     // ❌ Removed
  ignoreColors: false      // ❌ Removed
});

// After (v0.5.0)
const result = await compare('baseline.png', 'current.png', {
  threshold: 2.0           // ✅ CIEDE2000 Delta E units (new default)
});
```

**Benefits:**
- More accurate perceptual color difference detection
- Aligns with CIE standards used in color science
- Better handling of subtle color variations
- Improved anti-aliasing detection accuracy

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.4.3...v0.5.0

## [0.4.3] - 2025-12-01

## What's Changed

### Fixed
- Fixed ESM module loading error by renaming platform loader to `.cjs` extension. The package uses `"type": "module"` in package.json, which caused Node.js to incorrectly treat the CommonJS platform loader as ESM, resulting in import errors. The loader now uses the correct `.cjs` extension.

### Changed
- Updated Windows build infrastructure to use Blacksmith runners for improved performance

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.4.2...v0.4.3

## [0.4.2] - 2025-12-01

## What's Changed

### Fixed
- **ESM exports now work correctly in published package** - Fixed critical bug where ESM imports were broken in consuming projects (e.g., `import { compare } from '@vizzly-testing/honeydiff'` threw `SyntaxError: The requested module does not provide an export named 'compare'`). The package loader now auto-detects whether to use platform-specific binaries (published package) or the local development build. (#14)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.4.1...v0.4.2

## [0.4.1] - 2025-11-30

## What's Changed

### Changed
- CHANGELOG.md is now included in the npm package, providing version history for offline reference

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.4.0...v0.4.1

## [0.4.0] - 2025-11-30

### Breaking Changes
- **ESM-only package**: Switched from CommonJS (`module.exports`) to native ES modules (`export`). If you're using CommonJS, you'll need to use dynamic `import()` or update your project to ESM.

### Added
- Color blindness simulation API for accessibility testing:
  - `simulateColorBlindness` / `simulateColorBlindnessSync` - Simulate how images appear to users with color vision deficiencies
  - `saveColorBlindnessSimulation` / `saveColorBlindnessSimulationSync` - Save simulated images to disk
  - `saveAllColorBlindnessSimulations` / `saveAllColorBlindnessSimulationsSync` - Generate all CVD type simulations at once
  - `analyzeWcagForCvd` / `analyzeWcagForCvdSync` - Analyze WCAG contrast for a specific color blindness type
  - `analyzeWcagAllCvd` / `analyzeWcagAllCvdSync` - Analyze WCAG contrast across all color blindness types
  - `getColorBlindnessTypes` - Get list of supported color blindness types (protanopia, deuteranopia, tritanopia, achromatopsia)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.3.1...v0.4.0

## [0.3.1] - 2025-11-15

### Fixed
- Fixed release workflow to properly export WCAG functions (`analyzeWcagContrast`, `analyzeWcagContrastSync`, `saveWcagOverlay`, `saveWcagOverlaySync`)

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.3.0...v0.3.1

## [0.3.0] - 2025-11-15

### Added
- Screenshot contrast screening API using WCAG color-pair math
- `analyzeWcagContrast` / `analyzeWcagContrastSync` - Screen images for detected contrast warnings
- `saveWcagOverlay` / `saveWcagOverlaySync` - Generate visual overlays highlighting contrast issues

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.2.1...v0.3.0

## [0.2.1] - 2025-11-11

### Changed
- Improved README documentation for better user experience

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.2.0...v0.2.1

## [0.2.0] - 2025-11-10

### Added
- Node.js bindings for accessibility features (ignore colors mode, anti-aliasing detection settings)
- Comprehensive accessibility features for visual regression testing

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.1.1...v0.2.0

## [0.1.1] - 2025-10-25

### Added
- `getDimensions` / `getDimensionsSync` API to retrieve image dimensions without loading full image into memory

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/compare/v0.1.0...v0.1.1

## [0.1.0] - 2025-10-21

### Added
- Initial release of `@vizzly-testing/honeydiff` Node.js bindings
- Native Rust bindings via Neon for high-performance image diffing
- `compare` / `compareSync` - Full image comparison with all options
- `quickCompare` / `quickCompareSync` - Fast comparison returning only diff count and match status
- Support for macOS ARM64, Linux x64/ARM64, and Windows x64
- Async and sync variants of all APIs
- TypeScript definitions included
- 1.1B pixels/sec throughput for Full HD images

**Full Changelog**: https://github.com/vizzly-testing/honeydiff/releases/tag/v0.1.0
