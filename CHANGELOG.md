# Changelog

Notable changes to `go-tilemask`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3] - 2026-12-15

### Changed

- Go module and CI pin updates; no API change.

## [0.1.2] - 2026-11-21

### Fixed

- `DecodePNG` bounds its input by `MaxPixels`, and fast-path row buffers over the `4×MaxPixels` budget are skipped.
- A mask refuses data after its bits instead of inflating it, returns `ErrTooLarge` when a max-int header overflows the bits slice, and wraps the trailer error.
- Tiled: empty CSV fields no longer shift later GIDs, a non-integer CSV token is left out of the error, and the base64 tile byte budget no longer wraps.

## [0.1.1] - 2026-11-07

### Fixed

- `ReadMask` reads its header line under a 64-byte limit; a header with no newline or a long digit run is `ErrMalformed`, and the error no longer echoes it.
- `DecodeMap` refuses TMX element nesting deeper than 64 levels (`ErrMalformed`) instead of growing memory per level.
- `DecodePNG` holds the `image/png` path (16-bit and interlaced images) to 4 bytes per `MaxPixels`: a 16-bit image may have at most half `MaxPixels` pixels, else `ErrTooLarge`.
- `DecodePNG` no longer panics on 32-bit builds for a chunk length with the high bit set.

## [0.1.0] - 2026-10-29

### Added

- `DecodePNG`: a bounded PNG decoder that returns a one-bit-per-pixel `Mask` of pixels with alpha not zero, with the pixel cap checked before any buffer is allocated.
- `Mask.Cells`: projects a mask region onto a grid of any cell size, row-major with floor division, so cells left of or above the origin are negative.
- `Mask.WriteTo` and `ReadMask`: a gzip mask file format whose reader holds the header to the pixel cap before allocating and verifies the gzip trailer.
- `DecodeMap`: reads Tiled TMX and TMJ maps (CSV, tile lists, base64 with none, zlib or gzip) into each top-level tile layer's occupied tiles, under one tile cap for the whole map, with no layer or chunk allowed more values than it declared.
- `MapSize`: reads a map's size from its root element or top-level object without decoding any layer.

[Unreleased]: https://github.com/Rethunk-Tech/go-tilemask/compare/v0.1.2...HEAD
[0.1.2]: https://github.com/Rethunk-Tech/go-tilemask/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/Rethunk-Tech/go-tilemask/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Rethunk-Tech/go-tilemask/releases/tag/v0.1.0
