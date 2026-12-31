# NOTICE

`ktx2_dds` (`Blood-Libs/ktx2-dds`) is an independent, clean-room pure Blood implementation of
Khronos KTX2 (`KTX 20`) and Microsoft DirectDraw Surface (DDS / DX10) GPU texture container codecs,
featuring zero-allocation streaming views and canonical round-trip writers.

## Upstream References Studied

- **Project:** `BVE-Reborn/ktx2` (crate `ktx2` `0.5.0`)
  - **Repository:** <https://github.com/BVE-Reborn/ktx2>
  - **Commit SHA studied:** `6aa319515064caa7518402183057044f1ff7ffeb` (tag `v0.5.0`; trunk `d18d65f` also inspected for the texel block dimension `255` overflow guard)
  - **Original Authors:** Benjamin Saunders, Connor Fitzgerald, f3kilo
  - **Original License:** `Apache-2.0`
- **Project:** `cwfitzgerald/ddsfile` (crate `ddsfile` `0.6.0`)
  - **Repository:** <https://github.com/cwfitzgerald/ddsfile>
  - **Commit SHA studied:** `5cfa6730ce05ae6bac5271e9e4bf2bcf4b25bb7d` (tag `v0.6.0`)
  - **Original Authors:** Mike Dilger, Connor Fitzgerald
  - **Original License:** `MIT`

## Specifications Implemented

- **Khronos KTX File Format Specification v2.0** — 12-byte magic identifier, 80-byte header,
  24-byte Level Index, Khronos Data Format Specification v1.3 (DFD blocks, Basic DFD header,
  16-byte sample descriptors), Key/Value Data (KVD) with 4-byte zero padding and UTF-8 key ordering,
  Supercompression Global Data (SGD, 8-byte aligned), and Vulkan `VkFormat` block/texel layout math.
- **Microsoft DirectDraw Surface (DDS) & DirectX 10 DXGI Extension** — `"DDS "` magic, 124-byte
  `DDS_HEADER`, 32-byte `DDS_PIXELFORMAT` (FourCC `DXT1`–`DXT5`, `ATI1`/`ATI2`, `BC4U`/`BC4S`,
  `BC5U`/`BC5S`, `DX10`, D3D float/packed FourCCs, and RGB/alpha/luminance bitmasks), 20-byte
  `DDS_HEADER_DXT10`, and exact pitch/block/mipmap sizing for BC1–BC7, NVIDIA ASTC (`4×4`..`12×12`),
  and uncompressed formats.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood source
files are original implementations written in Blood `v0.0.26` and licensed under the Apache
License, Version 2.0 (see `LICENSE`).
