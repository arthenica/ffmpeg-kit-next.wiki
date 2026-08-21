`FFmpegKitNext` for Windows is built with the `windows.sh` entrypoint in the project root:

```
./windows.sh [OPTION]... [VAR=VALUE]...
```

Run it from an MSYS2 shell. Specify environment variables as `VARIABLE=VALUE` to override default build options.

By default, the Windows build enables only the native architecture of the host machine: `arm64` on `arm64` hosts and `x86-64` on `x86-64` hosts. No optional external libraries are enabled by default. Only `arm64` is supported for now; `x86-64` is implemented but not yet tested.

### General Options

| Option | Description |
| :---- | :---- |
| `-h`, `--help` | Display help and exit |
| `-v`, `--version` | Display version information and exit |
| `-d`, `--debug` | Build with debug information |
| `-s`, `--speed` | Optimize for speed instead of size |
| `-f`, `--force` | Ignore warnings |
| `--jobs=N` | Number of jobs to run, default is auto |
| `--package-name=name` | Set the `FFmpegKit` package name in the native build |
| `--no-ffmpeg-kit-protocols` | Disable custom `ffkitmem` and `ffkitstream` protocols |
| `--no-static-mingw-runtime` | Ship `libc++` and `libwinpthread` as DLLs in the bundle instead of linking them statically |

### Licensing Options

| Option | Description |
| :---- | :---- |
| `--enable-gpl` | Allow building GPL libraries. Created binaries will be licensed under GPL v3.0 |

### Architectures

| Option | Description |
| :---- | :---- |
| `--disable-arm64` | Do not build `arm64` |
| `--disable-x86-64` | Do not build `x86-64` |

### External Libraries

These options download and build the matching external library source. Dependencies are enabled automatically.

```
--full
--enable-chromaprint
--enable-dav1d
--enable-fontconfig
--enable-freetype
--enable-fribidi
--enable-gmp
--enable-gnutls
--enable-harfbuzz
--enable-kvazaar
--enable-lame
--enable-libaom
--enable-libass
--enable-libiconv
--enable-libilbc
--enable-libjxl
--enable-liblc3
--enable-libsvtav1
--enable-libtheora
--enable-libvorbis
--enable-libvpx
--enable-libwebp
--enable-libxml2
--enable-opencore-amr
--enable-openh264
--enable-openssl
--enable-opus
--enable-sdl
--enable-shine
--enable-snappy
--enable-soxr
--enable-speex
--enable-srt
--enable-tesseract
--enable-twolame
--enable-vo-amrwbenc
--enable-vvenc
--enable-zimg
--enable-zlib
```

`--full` enables all non-GPL external library options. With `--enable-gpl`, it also enables GPL libraries.

### GPL Libraries

These options require `--enable-gpl`.

```
--enable-libvidstab
--enable-rubberband
--enable-x264
--enable-x265
--enable-xvidcore
```

### Custom Libraries

Custom library indexes start at `1` and must be consecutive.

| Option | Description |
| :---- | :---- |
| `--enable-custom-library-[n]-name=value` | Name of the custom library |
| `--enable-custom-library-[n]-repo=value` | Git repository of the source code |
| `--enable-custom-library-[n]-repo-commit=value` | Git commit to download |
| `--enable-custom-library-[n]-repo-tag=value` | Git tag to download |
| `--enable-custom-library-[n]-package-config-file-name=value` | Package config file installed by the custom build script |
| `--enable-custom-library-[n]-ffmpeg-enable-flag=value` | Library name used by FFmpeg configure |
| `--enable-custom-library-[n]-license-file=value` | License file path relative to the library source folder |

### Advanced Options

| Option | Description |
| :---- | :---- |
| `--reconf-LIBRARY` | Run autoreconf before building `LIBRARY` |
| `--redownload-LIBRARY` | Download `LIBRARY` even if it is already downloaded |
| `--rebuild-LIBRARY` | Build `LIBRARY` even if it is already built |
| `--skip-LIBRARY` | Skip `LIBRARY` during the build |
| `--disable-lib-LIBRARY` | Disable `LIBRARY` after enabled-library resolution |
| `--version-LIBRARY=n` | Override default `LIBRARY` version |
| `--no-output-redirection` | Print build output directly instead of redirecting detailed output to `build.log` |
| `--no-workspace-cleanup-LIBRARY` | Keep `LIBRARY` workspace files after the build |
| `--no-link-time-optimization` | Disable link-time optimization |
