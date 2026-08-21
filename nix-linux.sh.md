`FFmpegKitNext` uses these Linux entrypoints:

- Recommended Nix wrapper: `./nix-linux.sh -p PROFILE [OPTION]... [VAR=VALUE]...`
- Direct script: `./linux.sh [OPTION]... [VAR=VALUE]...`

The build options are the same for both entrypoints. The Nix wrapper also supports `-p`, `--profile` and `--list-profiles`.

By default, the Linux build enables only the native architecture of the host machine: `x86-64` on `x86_64` hosts and `arm64` on `arm64` hosts. No optional external libraries are enabled by default.

Usage with Nix:

```
./nix-linux.sh -p <linux-profile> [OPTION]... [VAR=VALUE]...
```

Usage without Nix:

```
./linux.sh [OPTION]... [VAR=VALUE]...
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
| `--jobs=N` | Number of jobs to run, default is auto |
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
| `--disable-arch-x86-64` | Do not build `x86-64` |

### Linux System Libraries

These options use system development packages found by `pkg-config`.

```
--enable-lib-linux-alsa
--enable-lib-linux-fontconfig
--enable-lib-linux-freetype
--enable-lib-linux-fribidi
--enable-lib-linux-gmp
--enable-lib-linux-gnutls
--enable-lib-linux-harfbuzz
--enable-lib-linux-lame
--enable-lib-linux-libass
--enable-lib-linux-libiconv
--enable-lib-linux-libtheora
--enable-lib-linux-libvorbis
--enable-lib-linux-libvpx
--enable-lib-linux-libwebp
--enable-lib-linux-libxml2
--enable-lib-linux-opencl
--enable-lib-linux-opencore-amr
--enable-lib-linux-opus
--enable-lib-linux-sdl
--enable-lib-linux-shine
--enable-lib-linux-snappy
--enable-lib-linux-soxr
--enable-lib-linux-speex
--enable-lib-linux-tesseract
--enable-lib-linux-twolame
--enable-lib-linux-vaapi
--enable-lib-linux-v4l2
--enable-lib-linux-vo-amrwbenc
--enable-lib-linux-zlib
```

### Source-Built External Libraries

These options download and build the matching external library source.

```
--enable-lib-all
--enable-lib-chromaprint
--enable-lib-dav1d
--enable-lib-kvazaar
--enable-lib-libaom
--enable-lib-libjxl
--enable-lib-liblc3
--enable-lib-libsvtav1
--enable-lib-libilbc
--enable-lib-openh264
--enable-lib-openssl
--enable-lib-srt
--enable-lib-vvenc
--enable-lib-zimg
```

`--enable-lib-all` enables all non-GPL Linux and external library options. With `--enable-gpl`, it also enables GPL libraries.

### GPL Libraries

These options require `--enable-gpl`.

```
--enable-lib-linux-libvidstab
--enable-lib-linux-rubberband
--enable-lib-linux-x265
--enable-lib-linux-xvidcore
--enable-lib-x264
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
| `--no-output-redirection` | Print build output directly instead of redirecting detailed output to `build.log` |
| `--no-workspace-cleanup-LIBRARY` | Keep `LIBRARY` workspace files after the build |
| `--no-link-time-optimization` | Disable link-time optimization |
| `--extra-cflags=value` | Append extra C compiler flags |
| `--extra-cxxflags=value` | Append extra C++ compiler flags |
| `--extra-ldflags=value` | Append extra linker flags |
