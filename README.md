# `shapefile_dbf` (`Blood-Libs/shapefile-dbf`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/shapefile-dbf/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/shapefile-dbf/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/shapefile-dbf@v0.1.0 --name shapefile_dbf`
> **Docs & Benchmarks:** [blood-libs.github.io/shapefile-dbf/](https://blood-libs.github.io/shapefile-dbf/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.024 ms | 0.045 ms | **Blood 1.86× faster** |
| WASM32 `Oz` gz | 6.8 KiB | 16.5 KiB | -59% |
| Native ELF / RSS | 159.4 KiB / 1932 KiB | 330.4 KiB / 2140 KiB | -52% ELF |
| LLVM Tests | 21/21 passed (0.86s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) reader and writer for the **ESRI Shapefile (`.shp` + `.shx` spatial index)** binary GIS format and **dBASE III/IV / Visual FoxPro (`.dbf`)** attribute tables.

- **100% Pure:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), zero disk/network I/O (operates purely over `[u8]`).
- **Targets:** Native LLVM (`x86_64`, `aarch64`), Blood BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- **Zero-Allocation Hot Paths:** `@derive(Copy)` readers (`ShpReader`, `ShxIndex`, `ShpRecordRef`) verified with `@budget(max_heap_allocs: 0)` for header parsing, `.shx` O(1) lookups, `Point`/`PointM`/`PointZ` streaming, and zero-copy polygon ring area calculation.
- **Anti-DoS Hardened:** Upfront record-bounds validation, overflow-safe 16-bit word-length math, monotonic part-index checks, and configurable `Limits`.

## Format Coverage

### ESRI Shapefile (`.shp` + `.shx`)
| Feature | Code / Spec | Read | Write | Zero-Copy View |
|---|---|---|---|---|
| Main Header (100B mixed BE/LE) | File code `9994`, version `1000`, 8×`f64` bbox | Yes | Yes | Yes (`0` allocs) |
| `NullShape` | `0` (including mixed inside typed files) | Yes | Yes | Yes |
| `Point` / `PointM` / `PointZ` | `1` / `21` / `11` (32B & 24B M-omitted `PointZ`) | Yes | Yes | Yes (`0` allocs) |
| `MultiPoint` / `MultiPointM` / `MultiPointZ` | `8` / `28` / `18` (optional M, `NO_DATA` clamp) | Yes | Yes | Yes |
| `PolyLine` / `PolyLineM` / `PolyLineZ` | `3` / `23` / `13` (flat-packed `parts` + `points`) | Yes | Yes | Yes |
| `Polygon` / `PolygonM` / `PolygonZ` | `5` / `25` / `15` (ESRI CW outer / CCW hole) | Yes | Yes | Yes |
| `MultiPatch` (all 6 `PatchType`s) | `31` (`TriangleStrip`, `TriangleFan`, `OuterRing`, `InnerRing`, `FirstRing`, `Ring`) | Yes | Yes | Yes |
| Spatial Index `.shx` | 100B header + 8B BE `(offset_words, content_length_words)` | Yes | Yes | Yes (`0` allocs) |
| Geometry Helpers | `ring_signed_area`, `is_outer_ring`, `normalize_ring`, `point_in_ring`, `point_in_polygon` | — | — | Yes |

### dBASE III/IV / Visual FoxPro (`.dbf`)
| Field Type | Wire Byte | Read | Write | Notes |
|---|---|---|---|---|
| `Character` | `'C'` (`0x43`) | Yes | Yes | Fixed-width right-padded UTF-8 (`raw_field_bytes` for legacy codepages) |
| `Numeric` | `'N'` (`0x4E`) | Yes | Yes | ASCII decimal, blank / `*` overflow -> `.None` |
| `Float` | `'F'` (`0x46`) | Yes | Yes | ASCII floating-point, blank / `*` overflow -> `.None` |
| `Logical` | `'L'` (`0x4C`) | Yes | Yes | `T/t/Y/y`, `F/f/N/n`, `?/space/NUL` |
| `Date` | `'D'` (`0x44`) | Yes | Yes | `YYYYMMDD`, blank / `00000000` -> `.None` |
| `Integer` | `'I'` (`0x49`) | Yes | Yes | 4-byte `i32` little-endian |
| `Double` | `'B'` / `'O'` | Yes | Yes | 8-byte IEEE-754 `f64` little-endian (VFP & dBASE VII) |
| `Currency` | `'Y'` (`0x59`) | Yes | Yes | 8-byte `i64` LE exact ten-thousandths (`currency_to_f64`) |
| `DateTime` | `'T'` (`0x54`) | Yes | Yes | 8-byte JDN + ms LE with Gregorian `from_civil` / `to_civil` |
| Deletion Flags | `0x20` / `0x2A` | Yes | Yes | Preserved on `DbfRecord.deleted` and filterable via `include_deleted` |

### Unified Bundle (`ShapefileBundle`)
- Cross-validates `.shp` + optional `.shx` + `.dbf` record counts (`RecordCountMismatch`).
- Supports sequential `read_all` (with optional active-only filtering) and O(1) `.shx`-indexed `read_at`.

## Quick Example

```blood
// Write a .shp + .shx pair
let sw: shapefile_dbf.ShpWriter = shapefile_dbf.ShpWriter.new(.PointZ)
sw.write_shape(.PointZ(shapefile_dbf.PointZ.new(-46.633, -23.550, 760.0, 1.0)))?
let out: shapefile_dbf.ShpOutput = sw.finish()

// Stream with zero heap allocations
let r: shapefile_dbf.ShpReader = shapefile_dbf.ShpReader.new(out.shp.view_of())?
let .Some(pt) = r.next_point_z()? else { fail .UnexpectedEof { offset: 100u64, needed: 44u64 } }

// O(1) random access via .shx
let shape0: shapefile_dbf.Shape = shapefile_dbf.read_shape_at(out.shp.view_of(), out.shx.view_of(), 0u64)?
```

## Parity & Known Limitations

- **Byte-for-byte parity:** Tested against real upstream ESRI fixtures (`point.shp`, `point.shx`, `line.shp`, `line.shx`, `multipatch.dbf`) from `tmontaigu/shapefile-rs` (`v0.9.0`).
- **Known phase-2 scope:** Legacy `.dbt`/`.fpt` external memo sidecar files (`Memo` `'M'` fields) and non-UTF-8 codepage transcoding (e.g. GBK/CP936, Shift-JIS) are not bundled to keep `caps: []` and zero external dependencies; raw bytes remain directly accessible via `DbfReader.raw_field_bytes`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `shapefile` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`18244107686356356991`), ABBA interleaving, and `5×` liveness gates. Full harness and all 124 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 118-shapefile-dbf Benchmark Workload (ESRI Shapefile Binary Parse & IEEE-754 Geometry Fold)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.024 ms/call | 0.045 ms/call | **Blood 1.86× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1932 KiB | 2140 KiB | -10% |
| **Native ELF binary** (stripped release) | 159.4 KiB | 330.4 KiB | -52% |
| **Release build time** (cold) | 2.0s | 6.9s | 3.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.055 ms/call | 0.095 ms/call | **Blood 1.74× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 24.5 KiB / **8.4 KiB** | 58.9 KiB / 19.1 KiB | -56% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.5 KiB / **6.8 KiB** | 44.4 KiB / 16.5 KiB | -59% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=21 executed=21 passed=21 failed=0 skipped=0 refused=0` (0.86s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.86× faster natively** (`0.024 ms` vs `0.045 ms`) and **Blood is 1.74× faster in WASM32** (-59% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -10% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream credits to `tmontaigu/shapefile-rs` and the ESRI Shapefile Technical Description (July 1998).
