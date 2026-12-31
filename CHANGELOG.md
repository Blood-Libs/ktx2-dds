# Changelog

All notable changes to `ktx2_dds` (`Blood-Libs/ktx2-dds`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Checked Binary Utilities (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `TextureError` covering KTX2 and DDS/DX10 validation,
    bounds/overflow checks, DFD/KVD integrity, and writer constraints.
  - Checked `u64` arithmetic (`checked_add_u64`, `checked_mul_u64`, `checked_add_opt`,
    `checked_mul_opt`), overflow-safe ceiling division, alignment/LCM helpers, and zero-alloc byte
    slice comparison.
- **Khronos KTX2 Codec (`ktx2.blood`):**
  - 12-byte magic & 80-byte `Ktx2Header` parser/serializer, `SupercompressionScheme` (`None`,
    `BasisLz`, `Zstandard`, `Zlib`, `Vendor`), Vulkan `VK_FORMAT_*` constants, `vk_format_info`,
    and `ktx2_level_byte_size` (uncompressed, BC1–BC7, ETC2/EAC, ASTC `4×4`..`12×12`).
  - Zero-allocation `@derive(Copy)` `Ktx2View`, `LevelIter`/`LevelView`, `DfdBlockIter`/`DfdBlockView`,
    `BasicDfdView`/`BasicDfdHeader`, `DfdSampleIter`/`DfdSample`, `KvdIter`/`KvdEntryView`,
    `find_kvd`, and `sgd_bytes`.
  - Canonical `Ktx2Writer` over `std.bytes.Bytes` emitting KTX2 v2.0 containers with auto or custom
    Basic DFD, UTF-8 sorted KVD with 4-byte zero padding, 8-byte aligned SGD, and aligned mip levels
    stored smallest-to-largest.
- **Microsoft DDS / DX10 Codec (`dds.blood`):**
  - `"DDS "` magic, 124-byte `DdsHeader`, 32-byte `DdsPixelFormat` (FourCC `DXT1`–`DXT5`,
    `ATI1`/`ATI2`/`BC4U`/`BC4S`/`BC5U`/`BC5S`/`DX10`, D3D float/packed FourCCs, RGB/alpha/luminance
    bitmasks), and 20-byte `DdsHeaderDx10` (`DxgiFormat`, `D3D10ResourceDimension`, `AlphaMode`).
  - Complete `DxgiFormat` (`0..=115`, `130..=132`, NVIDIA ASTC `4×4`..`12×12`) and `D3DFormat`
    (37 formats) tables with exact `pitch`, `mip_byte_size`, and `dds_array_stride` math down to `1×1`.
  - Zero-allocation `@derive(Copy)` `DdsView` with `layer_data(layer_idx)` and
    `mip_data(layer_idx, mip_idx)` slicing.
  - Canonical `DdsWriter` (`new_d3d`, `new_dxgi`) over `std.bytes.Bytes`.
- **Verification Suite (`ktx2_tests.blood`, `dds_tests.blood`, `property_tests.blood`):**
  - 38 tests covering KTX2 (1D/2D/3D/cubemap/array, DFD v1.3, multi-block DFD, KVD sort/padding,
    SGD, `level_count=0`, errors/overflow), DDS/DX10 (legacy DXT1–DXT5, ATI1/2/BC4/5, bitmasks,
    float/packed FourCCs, DX10 BC7/RGBA16F/RGBA32F/ASTC/Arrays/Cubemaps/Volumes, errors/bounds),
    `@budget(max_heap_allocs: 0)` proofs on both `Ktx2View` and `DdsView`, `std.Tape` round-trip
    property tests, and zero-trap fuzzing.
