# Changelog

All notable changes to `shapefile_dbf` are documented in this file.

## v0.1.0 (2026-12-31)

- Initial clean-room pure Blood (`v0.0.26`) implementation (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- **ESRI `.shp` codec (`shp.blood`, `types.blood`):**
  - Zero-allocation 100-byte mixed-endian `parse_shp_header` and compact `@derive(Copy)` `ShpReader` / `ShpRecordRef`.
  - Complete read & write support for all 14 official ESRI `ShapeType`s (`NullShape`, `Point`, `PolyLine`, `Polygon`, `MultiPoint`, `PointZ`, `PolyLineZ`, `PolygonZ`, `MultiPointZ`, `PointM`, `PolyLineM`, `PolygonM`, `MultiPointM`, `MultiPatch` with all 6 `PatchType`s).
  - Single-pass decoding into flat-packed `parts: Vec<u32>` + `points: Vec<Point*>` structures.
  - Planar polygon ring helpers: `ring_signed_area`, `is_outer_ring`, `normalize_ring`, `point_in_ring`, `point_in_polygon`.
  - Simultaneous `.shp` + `.shx` `ShpWriter` with automatic global 4D bounding box and 16-bit word-length patching.
- **ESRI `.shx` spatial index (`shx.blood`):**
  - Zero-allocation `ShxIndex.parse`, O(1) `entry(i)`, `read_record_ref_at`, and `read_shape_at`.
- **dBASE III/IV / Visual FoxPro `.dbf` codec (`dbf.blood`):**
  - Zero-allocation `parse_dbf_header`, streaming O(1) `DbfReader` (`record_at`, `read_field`, `raw_field_bytes`, `is_deleted`), and round-trip `DbfWriter`.
  - Full support for `Character`, `Numeric`, `Float`, `Logical`, `Date`, `Integer`, `Double` (`'B'`/`'O'`), `Currency`, `DateTime` (with Gregorian <-> Julian Day Number conversion), and active/deleted record flags.
- **Unified bundle (`bundle.blood`):**
  - `ShapefileBundle` combining `.shp` + optional `.shx` + `.dbf` with record-count validation.
- **Verification:**
  - Upstream byte-for-byte golden tests (`point.shp`/`shx`, `line.shp`/`shx`, `multipatch.dbf`), anti-DoS regression suite, `@budget(max_heap_allocs: 0)` tests, and `std.Tape` property/fuzz tests.
