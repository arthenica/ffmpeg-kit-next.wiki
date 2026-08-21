Use `--reconf-lib-LIBRARY` when a library's generated Autotools files need to be recreated before building.

```
--reconf-lib-LIBRARY
```

Replace `LIBRARY` with the build option name, such as `gnutls`, `kvazaar`, `fontconfig`, `libass`, `x264` or a custom library name.

Typical symptoms are Automake/Autoconf version mismatch errors, missing `configure`, missing `Makefile.in`, or stale `aclocal.m4` files.

Examples:

```
./nix-android.sh -p android-r27d --enable-lib-kvazaar --reconf-lib-kvazaar --rebuild-lib-kvazaar
./android.sh --enable-lib-kvazaar --reconf-lib-kvazaar --rebuild-lib-kvazaar
```

`--reconf-lib-LIBRARY` only regenerates build files when that library is built. It does not enable the library, force an already installed library to rebuild, or download sources again.

- To enable an optional library, also pass `--enable-lib-LIBRARY` or use `--enable-lib-all`.
- To force an installed library to build again, also pass `--rebuild-lib-LIBRARY`.
- To download source code again, also pass `--redownload-lib-LIBRARY`.

Example:

```
./nix-android.sh -p android-r27d --enable-lib-gnutls --redownload-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
```

Use `--reconf-lib-LIBRARY` only for libraries that regenerate Autotools-style files. It is not useful for Meson, CMake, or non-Autotools make/configure builds such as `dav1d`, `harfbuzz`, `liblc3`, `rubberband`, `chromaprint`, `jpeg`, `libaom`, `libjxl`, `snappy`, `soxr`, `srt`, `vvenc`, `x265`, `libvpx` and `openh264`.

Nix wrappers provide the required Autotools and `gettext` environment. When using `<target>.sh` directly, install and expose host tools yourself. On Windows, use the MSYS2 packages listed in [MinGW Toolchain](MinGW-Toolchain). For Homebrew `gettext`:

```
export PATH="$(brew --prefix gettext)/bin:$PATH"
export ACLOCAL_PATH="$(brew --prefix gettext)/share/aclocal:$ACLOCAL_PATH"
./ios.sh --enable-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
```

`FFmpeg` and `FFmpegKit` are part of the main build flow and are not useful targets for `--reconf-lib-LIBRARY` in normal builds.
