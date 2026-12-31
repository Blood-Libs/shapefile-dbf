# NOTICE

`shapefile_dbf` (`Blood-Libs/shapefile-dbf`) is an independent, clean-room pure Blood
implementation of the ESRI Shapefile (`.shp` + `.shx`) binary GIS format and dBASE III/IV
(`.dbf`) attribute table format.

## Upstream Reference & Specifications Studied

- **Rust Reference Project:** `tmontaigu/shapefile-rs` (`shapefile` crate `0.9.0`, `dbase` `0.8.0`)
  - **Repository:** <https://github.com/tmontaigu/shapefile-rs>
  - **Commit SHA studied:** `646ec58298c8757723dedf6cac122d66de9985da` (2026-07-24)
  - **Original Copyright:** Copyright (c) 2019 Thomas Montaigu
  - **Original License:** MIT License
- **Primary Format Specifications:**
  - *ESRI Shapefile Technical Description — An ESRI White Paper* (July 1998)
  - *dBASE III PLUS / dBASE IV / Visual FoxPro `.dbf` Table File Format Specification*

This repository contains no code copied verbatim from `tmontaigu/shapefile-rs`; all Blood
source files are original implementations written to conform byte-for-byte with the ESRI
Shapefile (1998) and dBASE III/IV specifications and are licensed under the MIT License
(see `LICENSE`).
