`FFmpegKitNext` uses these iOS entrypoints:

- Recommended Nix wrapper: `./nix-ios.sh -p PROFILE [OPTION]... [VAR=VALUE]...`
- Direct script: `./ios.sh [OPTION]... [VAR=VALUE]...`

The build options are the same for both entrypoints. The Nix wrapper also supports `-p`, `--profile` and `--list-profiles`.

By default, the iOS build enables `arm64`, `arm64-mac-catalyst`, `arm64-simulator`, `arm64e`, `x86-64` and `x86-64-mac-catalyst`. No optional external libraries are enabled by default.

Usage with Nix:

```
./nix-ios.sh -p xcode26 [OPTION]... [VAR=VALUE]...
```

Usage without Nix:

```
./ios.sh [OPTION]... [VAR=VALUE]...
```

Specify environment variables as `VARIABLE=VALUE` to override default build options.

### General Options

| Option | Description |
| :---- | :---- |
| `-h`, `--help` | Display help and exit |
| `-v`, `--version` | Display version information and exit |
| `-d`, `--debug` | Build with debug information |
| `-s`, `--speed` | Optimize for speed instead of size |
| `-f`, `--force` | Ignore warnings |
| `-x`, `--xcframework` | Build `xcframework` bundles instead of framework bundles |
| `--spm` | Create a local `Package.swift` next to `xcframeworks`; requires `-x` |
| `--jobs=N` | Number of jobs to run, default is auto |
| `--target=version` | Override minimum iOS/iPadOS deployment target; defaults to `12.1` with SDK 26, or `15.0` with SDK 27+ |
| `--mac-catalyst-target=version` | Override minimum Mac Catalyst deployment target; defaults to `14.0` with SDK 26, or `15.0` with SDK 27+ |
| `--no-ffmpeg-kit-protocols` | Disable custom `ffkitmem` and `ffkitstream` protocols |

### Nix Wrapper Options

| Option | Description |
| :---- | :---- |
| `-p PROFILE`, `--profile PROFILE` | Nix develop profile to use |
| `--list-profiles` | List local Nix develop profiles |

### Licensing Options

| Option | Description |
| :---- | :---- |
| `--enable-gpl` | Allow building GPL libraries. Created binaries will be licensed under GPL v3.0 |

### Architectures

| Option | Description |
| :---- | :---- |
| `--disable-arch-arm64` | Do not build `arm64` |
| `--disable-arch-arm64-mac-catalyst` | Do not build `arm64-mac-catalyst` |
| `--disable-arch-arm64-simulator` | Do not build `arm64-simulator` |
| `--disable-arch-arm64e` | Do not build `arm64e` |
| `--disable-arch-x86-64` | Do not build `x86-64` |
| `--disable-arch-x86-64-mac-catalyst` | Do not build `x86-64-mac-catalyst` |

### Platform Libraries

```
--enable-lib-ios-audiotoolbox
--enable-lib-ios-avfoundation
--enable-lib-ios-bzip2
--enable-lib-ios-videotoolbox
--enable-lib-ios-zlib
--enable-lib-ios-libiconv
```

### Common External Libraries

Each option enables the matching external library.

```
--enable-lib-all
--enable-lib-chromaprint
--enable-lib-dav1d
--enable-lib-fontconfig
--enable-lib-freetype
--enable-lib-fribidi
--enable-lib-gmp
--enable-lib-gnutls
--enable-lib-harfbuzz
--enable-lib-kvazaar
--enable-lib-lame
--enable-lib-libaom
--enable-lib-libass
--enable-lib-libjxl
--enable-lib-liblc3
--enable-lib-libsvtav1
--enable-lib-libilbc
--enable-lib-libtheora
--enable-lib-libvorbis
--enable-lib-libvpx
--enable-lib-libwebp
--enable-lib-libxml2
--enable-lib-opencore-amr
--enable-lib-openh264
--enable-lib-openssl
--enable-lib-opus
--enable-lib-sdl
--enable-lib-shine
--enable-lib-snappy
--enable-lib-soxr
--enable-lib-speex
--enable-lib-srt
--enable-lib-tesseract
--enable-lib-twolame
--enable-lib-vo-amrwbenc
--enable-lib-vvenc
--enable-lib-zimg
```

`--enable-lib-all` enables all non-GPL external libraries. With `--enable-gpl`, it also enables GPL libraries.

### GPL Libraries

These options require `--enable-gpl`.

```
--enable-lib-libvidstab
--enable-lib-rubberband
--enable-lib-x264
--enable-lib-x265
--enable-lib-xvidcore
```

### Custom Libraries

Custom library indexes start at `1` and must be consecutive.

| Option | Description |
| :---- | :---- |
| `--enable-lib-custom-[n]-name=value` | Name of the custom library |
| `--enable-lib-custom-[n]-repo=value` | Git repository of the source code |
| `--enable-lib-custom-[n]-repo-commit=value` | Git commit to download |
| `--enable-lib-custom-[n]-repo-tag=value` | Git tag to download |
| `--enable-lib-custom-[n]-package-config-file-name=value` | Package config file installed by the custom build script |
| `--enable-lib-custom-[n]-ffmpeg-enable-flag=value` | Library name used by FFmpeg configure |
| `--enable-lib-custom-[n]-license-file=value` | License file path relative to the library source folder |

### Advanced Options

| Option | Description |
| :---- | :---- |
| `--reconf-lib-LIBRARY` | Run autoreconf before building `LIBRARY` |
| `--redownload-lib-LIBRARY` | Download `LIBRARY` even if it is already downloaded |
| `--rebuild-lib-LIBRARY` | Build `LIBRARY` even if it is already built |
| `--disable-lib-LIBRARY` | Disable `LIBRARY` without disabling its dependencies |
| `--disable-lib-with-deps-LIBRARY` | Disable `LIBRARY` and its dependencies |
| `--lib-version-LIBRARY=n` | Override default `LIBRARY` version |
| `--no-framework` | Do not build framework or `xcframework` bundles |
| `--no-bitcode` | Do not embed bitcode in bundles |
| `--no-output-redirection` | Print build output directly instead of redirecting detailed output to `build.log` |
| `--no-workspace-cleanup-LIBRARY` | Keep `LIBRARY` workspace files after the build |
| `--extra-cflags=value` | Append extra C compiler flags |
| `--extra-cxxflags=value` | Append extra C++ compiler flags |
| `--extra-ldflags=value` | Append extra linker flags |
