This page summarises the project license and the external source licenses used by `FFmpegKitNext`.

This summary is for documentation convenience only and is not legal advice. The full license text in each source package is authoritative.

## Project

| Component | Source version ref | License | Notes |
| :-- | :-- | :-- | :-- |
| [FFmpegKitNext](https://github.com/arthenica/ffmpeg-kit-next) | 9.0.0 | LGPL-3.0-or-later | Applies to the FFmpegKitNext wrapper library itself. Bundled artifacts also include FFmpeg and any enabled external libraries |

## External sources

| Library | Source version ref | License | Notes |
| :-- | :-- | :-- | :-- |
| [GNU config](https://github.com/arthenica/gnu-config) | [`v20210814`](https://github.com/arthenica/gnu-config/tree/v20210814) | GPL-3.0-or-later WITH Autoconf-exception-3.0 | Build support scripts (`config.guess`, `config.sub`), not a linked runtime library |
| [Chromaprint](https://github.com/arthenica/chromaprint) | [`v1.6.0`](https://github.com/arthenica/chromaprint/tree/v1.6.0) | LGPL-2.1 overall; MIT for Chromaprint's own code | Its license file states that bundled FFmpeg-derived code makes the package LGPL-2.1 overall |
| [cpu_features](https://github.com/arthenica/cpu_features) | [`v0.11.0`](https://github.com/arthenica/cpu_features/tree/v0.11.0) | Apache-2.0 |  |
| [dav1d](https://github.com/arthenica/dav1d) | [`1.5.3`](https://github.com/arthenica/dav1d/tree/1.5.3) | BSD-2-Clause |  |
| [Expat](https://github.com/arthenica/libexpat) | [`R_2_8_1`](https://github.com/arthenica/libexpat/tree/R_2_8_1) | MIT |  |
| [FFmpeg](https://github.com/arthenica/FFmpeg) | [`n9.0.1`](https://github.com/arthenica/FFmpeg/tree/n9.0.1) | LGPL-2.1-or-later by default; GPL-2.0-or-later when GPL parts are enabled | `FFmpegKitNext` enables FFmpeg's `--enable-version3`; generated binaries are therefore LGPL-3.0-or-later by default, or GPL-3.0-or-later when GPL components are enabled |
| [fontconfig](https://github.com/arthenica/fontconfig) | [`2.18.1`](https://github.com/arthenica/fontconfig/tree/2.18.1) | MIT-style | Includes Unicode data under the Unicode terms of use |
| [FreeType](https://github.com/arthenica/freetype2) | [`VER-2-14-3`](https://github.com/arthenica/freetype2/tree/VER-2-14-3) | FreeType License or GPL-2.0-or-later | FreeType allows choosing either license |
| [FriBidi](https://github.com/arthenica/fribidi) | [`v1.0.16`](https://github.com/arthenica/fribidi/tree/v1.0.16) | LGPL-2.1-or-later |  |
| [giflib](https://github.com/arthenica/giflib) | [`5.2.2`](https://github.com/arthenica/giflib/tree/5.2.2) | MIT |  |
| [GMP](https://github.com/arthenica/gmp) | [`v6.3.0`](https://github.com/arthenica/gmp/tree/v6.3.0) | LGPL-3.0-or-later or GPL-2.0-or-later | GMP grants either license, or both in parallel |
| [GnuTLS](https://github.com/arthenica/gnutls) | [`3.7.11`](https://github.com/arthenica/gnutls/tree/3.7.11) | LGPL-2.1-or-later | Core library license; bundled applications and `gnutls-openssl` are GPL-3.0 |
| [HarfBuzz](https://github.com/arthenica/harfbuzz) | [`14.2.1`](https://github.com/arthenica/harfbuzz/tree/14.2.1) | Old MIT | Some subdirectories may carry their own notices |
| [libjpeg-turbo](https://github.com/arthenica/libjpeg-turbo) | [`3.1.4.1`](https://github.com/arthenica/libjpeg-turbo/tree/3.1.4.1) | IJG License, BSD-3-Clause, and zlib | Listed as `jpeg` in `scripts/source.sh`; replaces the old separate `libjpeg` / `libjpeg-turbo` rows |
| [Kvazaar](https://github.com/arthenica/kvazaar) | [`v2.3.2`](https://github.com/arthenica/kvazaar/tree/v2.3.2) | BSD-3-Clause | Updated from the old LGPL entry |
| [LAME](https://github.com/arthenica/lame) | [`RELEASE__3_100`](https://github.com/arthenica/lame/tree/RELEASE__3_100) | LGPL-2.0-or-later |  |
| [Leptonica](https://github.com/arthenica/leptonica) | [`1.87.0`](https://github.com/arthenica/leptonica/tree/1.87.0) | BSD-2-Clause |  |
| [libaom](https://github.com/arthenica/libaom) | [`v3.12.1`](https://github.com/arthenica/libaom/tree/v3.12.1) | BSD-2-Clause |  |
| [SVT-AV1](https://github.com/arthenica/svt-av1) | [`v4.1.0`](https://github.com/arthenica/svt-av1/tree/v4.1.0) | BSD-3-Clause-Clear | Listed as `libsvtav1` in `scripts/source.sh` |
| [libass](https://github.com/arthenica/libass) | [`0.17.4`](https://github.com/arthenica/libass/tree/0.17.4) | ISC |  |
| [GNU libiconv](https://github.com/arthenica/libiconv) | [`v1.17`](https://github.com/arthenica/libiconv/tree/v1.17) | LGPL-2.1-or-later | Library license; associated command-line utilities may use GPL terms |
| [libilbc](https://github.com/arthenica/libilbc) | [`v3.0.4`](https://github.com/arthenica/libilbc/tree/v3.0.4) | BSD-3-Clause |  |
| [JPEG XL](https://github.com/arthenica/libjxl) | [`v0.11.2`](https://github.com/arthenica/libjxl/tree/v0.11.2) | BSD-3-Clause | Listed as `libjxl` in `scripts/source.sh` |
| [liblc3](https://github.com/arthenica/liblc3) | [`v1.1.3`](https://github.com/arthenica/liblc3/tree/v1.1.3) | Apache-2.0 |  |
| [libogg](https://github.com/arthenica/ogg) | [`v1.3.6`](https://github.com/arthenica/ogg/tree/v1.3.6) | BSD-3-Clause |  |
| [libpng](https://github.com/arthenica/libpng) | [`v1.6.58`](https://github.com/arthenica/libpng/tree/v1.6.58) | libpng License version 2 |  |
| [libsamplerate](https://github.com/arthenica/libsamplerate) | [`0.2.2`](https://github.com/arthenica/libsamplerate/tree/0.2.2) | BSD-2-Clause |  |
| [libsndfile](https://github.com/arthenica/libsndfile) | [`1.2.2`](https://github.com/arthenica/libsndfile/tree/1.2.2) | LGPL-2.1-or-later |  |
| [Theora](https://github.com/arthenica/theora) | [`v1.1.1`](https://github.com/arthenica/theora/tree/v1.1.1) | BSD-3-Clause | Listed as `libtheora` in `scripts/source.sh` |
| [libuuid](https://github.com/arthenica/libuuid) | [`libuuid-1.0.3`](https://github.com/arthenica/libuuid/tree/libuuid-1.0.3) | BSD-3-Clause | Upstream license file describes this as the Modified BSD License |
| [vid.stab](https://github.com/arthenica/vid.stab) | [`v1.1.1`](https://github.com/arthenica/vid.stab/tree/v1.1.1) | GPL-2.0-or-later | Listed as `libvidstab` in `scripts/source.sh` |
| [Vorbis](https://github.com/arthenica/vorbis) | [`v1.3.7`](https://github.com/arthenica/vorbis/tree/v1.3.7) | BSD-3-Clause | Listed as `libvorbis` in `scripts/source.sh` |
| [libvpx](https://github.com/arthenica/libvpx) | [`v1.16.0`](https://github.com/arthenica/libvpx/tree/v1.16.0) | BSD-3-Clause |  |
| [libwebp](https://github.com/arthenica/libwebp) | [`v1.6.0`](https://github.com/arthenica/libwebp/tree/v1.6.0) | BSD-3-Clause |  |
| [libxml2](https://github.com/arthenica/libxml2) | [`v2.11.4`](https://github.com/arthenica/libxml2/tree/v2.11.4) | MIT |  |
| [Nettle](https://github.com/arthenica/nettle) | [`nettle_3.8.1_release_20220727`](https://github.com/arthenica/nettle/tree/nettle_3.8.1_release_20220727) | LGPL-3.0-or-later or GPL-2.0-or-later |  |
| [OpenCORE AMR](https://github.com/arthenica/opencore-amr) | [`v0.1.6`](https://github.com/arthenica/opencore-amr/tree/v0.1.6) | Apache-2.0 |  |
| [OpenH264](https://github.com/arthenica/openh264) | [`v2.3.1`](https://github.com/arthenica/openh264/tree/v2.3.1) | BSD-2-Clause |  |
| [OpenSSL](https://github.com/arthenica/openssl) | [`openssl-3.5.7`](https://github.com/arthenica/openssl/tree/openssl-3.5.7) | Apache-2.0 |  |
| [Opus](https://github.com/arthenica/opus) | [`v1.5.2`](https://github.com/arthenica/opus/tree/v1.5.2) | BSD-3-Clause | License file also references royalty-free patent grants |
| [RapidJSON](https://github.com/arthenica/rapidjson) | [`24b5e7a8b27f42fa16b96fc70aade9106cf7102f`](https://github.com/arthenica/rapidjson/tree/24b5e7a8b27f42fa16b96fc70aade9106cf7102f) | MIT | License file also lists bundled BSD-licensed `msinttypes` and JSON-license `json.org` / `JSON_checker` components |
| [Rubber Band Library](https://github.com/arthenica/rubberband) | [`v4.0.0`](https://github.com/arthenica/rubberband/tree/v4.0.0) | GPL-2.0-or-later | Commercial licensing is available from the upstream project |
| [SDL](https://github.com/arthenica/SDL) | [`release-2.32.10`](https://github.com/arthenica/SDL/tree/release-2.32.10) | zlib | Listed as `sdl` in `scripts/source.sh` |
| [Shine](https://github.com/arthenica/shine) | [`3.1.1`](https://github.com/arthenica/shine/tree/3.1.1) | LGPL-2.0-or-later |  |
| [Snappy](https://github.com/arthenica/snappy) | [`1.2.2`](https://github.com/arthenica/snappy/tree/1.2.2) | BSD-3-Clause | Benchmark/test data includes separate third-party notices |
| [SoX Resampler](https://github.com/arthenica/soxr) | [`0.1.3`](https://github.com/arthenica/soxr/tree/0.1.3) | LGPL-2.1-or-later | Listed as `soxr` in `scripts/source.sh` |
| [Speex](https://github.com/arthenica/speex) | [`Speex-1.2.1`](https://github.com/arthenica/speex/tree/Speex-1.2.1) | BSD-3-Clause |  |
| [SRT](https://github.com/arthenica/srt) | [`v1.5.5`](https://github.com/arthenica/srt/tree/v1.5.5) | MPL-2.0 |  |
| [Tesseract OCR](https://github.com/arthenica/tesseract) | [`5.4.1`](https://github.com/arthenica/tesseract/tree/5.4.1) | Apache-2.0 | Listed as `tesseract` in `scripts/source.sh` |
| [LibTIFF](https://github.com/arthenica/libtiff) | [`v4.7.1`](https://github.com/arthenica/libtiff/tree/v4.7.1) | libtiff License (BSD-like) | `tif_lzw.c` includes a legacy Berkeley-style notice |
| [TwoLAME](https://github.com/arthenica/twolame) | [`0.4.0`](https://github.com/arthenica/twolame/tree/0.4.0) | LGPL-2.1-or-later |  |
| [VisualOn AMR-WB Encoder](https://github.com/arthenica/vo-amrwbenc) | [`v0.1.3`](https://github.com/arthenica/vo-amrwbenc/tree/v0.1.3) | Apache-2.0 | Listed as `vo-amrwbenc` in `scripts/source.sh` |
| [VVenC](https://github.com/arthenica/vvenc) | [`v1.14.0`](https://github.com/arthenica/vvenc/tree/v1.14.0) | BSD-3-Clause-Clear |  |
| [x264](https://github.com/arthenica/x264) | [`b35605ace3ddf7c1a5d67a2eb553f034aef41d55`](https://github.com/arthenica/x264/tree/b35605ace3ddf7c1a5d67a2eb553f034aef41d55) | GPL-2.0-or-later | Commercial licensing is available from the upstream project |
| [x265](https://github.com/arthenica/x265) | [`4.2`](https://github.com/arthenica/x265/tree/4.2) | GPL-2.0-or-later | Commercial licensing is available from the upstream project |
| [Xvid](https://github.com/arthenica/xvidcore) | [`release-1_3_7`](https://github.com/arthenica/xvidcore/tree/release-1_3_7) | GPL-2.0-or-later | Listed as `xvidcore` in `scripts/source.sh` |
| [zimg](https://github.com/arthenica/zimg) | [`release-3.0.6`](https://github.com/arthenica/zimg/tree/release-3.0.6) | WTFPL-2.0 |  |
| [zlib](https://github.com/arthenica/zlib) | [`v1.3.2`](https://github.com/arthenica/zlib/tree/v1.3.2) | zlib |  |
