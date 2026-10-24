All notable changes to this project will be documented in this file.

## [development](https://github.com/arthenica/ffmpeg-kit-next/tree/development)

## [FFmpegKitNext v9.0.2](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.2) - 24-10-2026
- Fixes [#85](https://github.com/arthenica/ffmpeg-kit-next/issues/85)
- Deprecates named pipes in Flutter and React Native in favour of FFmpegKit input/output buffers and streams

## [FFmpegKitNext v9.0.1](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.1) - 18-10-2026
- Updated to FFmpeg v9.0.2
- Adds Windows support (arm64 and x86_64) to Flutter
- Introduces a flat C API for Linux and macOS
- Deprecates named pipes across all native platforms in favour of FFmpegKit input/output buffers and streams
- Adds a shutdown API across all platforms
- Aligns the execute() methods of FFmpegKit and FFprobeKit across all platforms
- Fixes issues [#41](https://github.com/arthenica/ffmpeg-kit-next/issues/41), [#47](https://github.com/arthenica/ffmpeg-kit-next/issues/47), [#62](https://github.com/arthenica/ffmpeg-kit-next/issues/62), [#66](https://github.com/arthenica/ffmpeg-kit-next/issues/66) and [#77](https://github.com/arthenica/ffmpeg-kit-next/issues/77)
- Fixes numerous minor bugs and memory leaks in the APIs

## [FFmpegKitNext v9.0.0](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.0) - 24-08-2026
- Updated to FFmpeg v9.0.1
- Fixed issues [#22](https://github.com/arthenica/ffmpeg-kit-next/issues/22) and [#36](https://github.com/arthenica/ffmpeg-kit-next/issues/36)

## [FFmpegKitNext Windows v8.1.1](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v8.1.1.windows) - 21-08-2026
- Added Windows platform support with MSYS2 / MinGW-w64 builds, Windows DLL packaging and native C/C++ API support
- Direct native build scripts (`android.sh`, `ios.sh`, `linux.sh`, `macos.sh`, `tvos.sh`, `visionos.sh`, `web.sh`) moved to the project root
- Made build-script option names explicit by separating library and architecture flags, e.g. `--enable-lib-*`, `--disable-lib-*`, `--disable-arch-*`

## [FFmpegKitNext v8.1.1](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v8.1.1) - 28-07-2026
- Added Web/WebAssembly support with dynamic and static web linkage modes
- Added visionOS support
- Added Linux `arm64` support
- Added Linux platform support to the Flutter plugin
- Added optional Android Prefab bundle generation
- Added Android-specific `getSupportedCameraIds()` API support to Flutter and React Native
- Added per-url reusable SAF protocol URLs and `unregisterSafProtocolUrl()` support to Flutter and React Native
- Added support for invoking the Flutter API from isolates
- Changed `getPackageName()` to return the custom package name configured at build time
- Added `SessionDeleteListener` to propagate session delete events to high-level listeners such as Flutter and React Native
- Deprecated `isLTSBuild()` across platforms
- Deprecated Android `getCpuAbi()`
- Reimplemented media information extraction with `tw_buffer` on native platforms
- Defined `cachedir` in the generated Fontconfig configuration
- Replaced the external RapidJSON dependency with a locally downloaded source package for Linux
- Removed RapidJSON classes and `Signal.h` from the Linux public API
- Fixes issues [#8](https://github.com/arthenica/ffmpeg-kit-next/issues/8),
  [#9](https://github.com/arthenica/ffmpeg-kit-next/issues/9) and
  [#11](https://github.com/arthenica/ffmpeg-kit-next/issues/11)
- Fixes FFmpegKit issues [#4](https://github.com/arthenica/ffmpeg-kit/issues/4),
  [#238](https://github.com/arthenica/ffmpeg-kit/issues/238),
  [#248](https://github.com/arthenica/ffmpeg-kit/issues/248),
  [#367](https://github.com/arthenica/ffmpeg-kit/issues/367) and
  [#823](https://github.com/arthenica/ffmpeg-kit/issues/823)

## [FFmpegKitNext v8.1.0](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v8.1.0) - 02-07-2026
- Updated to FFmpeg v8.1.2
- Updated harfbuzz and rubberband to newer upstream releases
- Dropped support for 32-bit iOS platforms (`armv7`, `armv7s`, `i386`)

## [FFmpegKitNext v7.1.0](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v7.1.0) - 01-07-2026
- Updated to FFmpeg v7.1.5
- Added 32-bit and tvOS support for OpenSSL and SRT. Both libraries are now available on all supported platforms
- Added support for the following external libraries:
  - `libjxl`
  - `liblc3`
  - `libsvtav1`
  - `vvenc`
- Updated most existing external libraries to newer upstream releases
- Fixes [#1](https://github.com/arthenica/ffmpeg-kit-next/issues/1)

## [FFmpegKitNext v6.1.1](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v6.1.1) - 27-06-2026
- Updated to FFmpeg v6.1.6

## [FFmpegKitNext v6.1.0](https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v6.1.0) - 26-06-2026
- Updated to FFmpeg v6.1.2
- Added support for Android 16 KB page sizes
- Switched the primary build infrastructure to [Nix](https://nixos.org/). Existing platform-specific build scripts continue to be supported
- Migrated the Android API from Java to Kotlin while maintaining full Java compatibility
- Migrated the React Native plugin to Turbo Modules
- Added two new FFmpegKit-specific protocols, available on all platforms
  - `ffkitmem:` for fixed-size in-memory input/output
  - `ffkitstream:` for memory-backed streaming input/output
- Renamed the Android-specific `saf:` protocol to `ffkitsaf:`
- API compatible with FFmpegKit 6.0. Existing applications can be migrated with minimal or no application code changes
- Introduced source-only distribution. Build the libraries locally by following the platform-specific build instructions
