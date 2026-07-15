Build scripts skip an external library when it is already installed under `prebuilt` for the current platform, architecture and API/target. This keeps repeated builds fast.

Use `--rebuild-LIBRARY` when you want to force one of those libraries to be built again even though the installed headers and library files already exist.

```
--rebuild-LIBRARY
```

Replace `LIBRARY` with the build option name, for example `gnutls`, `fontconfig`, `dav1d`, `xvidcore` or a custom library name.

### Examples

With the recommended Nix wrapper:

```
./nix-android.sh -p android-r27d --enable-gnutls --rebuild-gnutls
```

With host tools and the platform start script:

```
./scripts/start-android.sh --enable-gnutls --rebuild-gnutls
```

For Apple platforms, use the matching wrapper or start script:

```
./nix-ios.sh -p xcode26 --enable-fontconfig --rebuild-fontconfig
./scripts/start-ios.sh --enable-fontconfig --rebuild-fontconfig
```

The option is available through all platform entry points:

- `nix-android.sh` and `scripts/start-android.sh`
- `nix-ios.sh` and `scripts/start-ios.sh`
- `nix-macos.sh` and `scripts/start-macos.sh`
- `nix-tvos.sh` and `scripts/start-tvos.sh`
- `nix-visionos.sh` and `scripts/start-visionos.sh`
- `nix-linux.sh` and `scripts/start-linux.sh`

### What it does

When a library is enabled, the build checks whether it is already installed under that platform's `prebuilt` directory. A library is treated as installed when its installation directory contains both headers and library files.

Without `--rebuild-LIBRARY`, an installed library is reported as `already built` and skipped. With `--rebuild-LIBRARY`, the build runs that library's build script again.

If the rebuilt library is a dependency of another enabled library, the dependent library may also be rebuilt in the same run. For example, rebuilding `libuuid` can cause enabled `fontconfig` and `libass` builds to run again because they depend on `libuuid`.

### What it does not do

`--rebuild-LIBRARY` does not enable a library. If the library is optional, keep the corresponding `--enable-LIBRARY` option in the same command, or use `--full` when that is the intended package set.

```
./nix-android.sh -p android-r27d --enable-dav1d --rebuild-dav1d
```

This option does not download source code again. Use `--redownload-LIBRARY` when the source checkout is missing, stale or corrupted.

This option does not regenerate Autotools files. Use `--reconf-LIBRARY` together with `--rebuild-LIBRARY` when `configure`, `Makefile.in`, `aclocal.m4` or similar generated files need to be recreated.

```
./nix-android.sh -p android-r27d --enable-kvazaar --reconf-kvazaar --rebuild-kvazaar
```

`FFmpeg` and `FFmpegKit` are part of the main build flow. They are not skipped by the external-library installation check, so `--rebuild-ffmpeg` and `--rebuild-ffmpeg-kit` are not useful rebuild controls. Use `--skip-ffmpeg` or `--skip-ffmpeg-kit` only when you intentionally want to skip those main build steps.

### When to use it

Use `--rebuild-LIBRARY` when:

- an installed external library was built with different options;
- a dependency was rebuilt and you want to rebuild a consumer explicitly;
- a previous build produced incomplete or incompatible artifacts under `prebuilt`;
- you are testing changes in a library build script;
- you are rebuilding a custom library without deleting its installed files manually.

For source-download problems, prefer `--redownload-LIBRARY`. For Autotools generation problems, prefer `--reconf-LIBRARY --rebuild-LIBRARY`.
