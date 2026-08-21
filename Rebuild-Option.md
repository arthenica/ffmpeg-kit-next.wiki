Build scripts skip an external library when it is already installed under `prebuilt` for the current platform, architecture and API/target. Use `--rebuild-lib-LIBRARY` to force that library to build again.

```
--rebuild-lib-LIBRARY
```

Replace `LIBRARY` with the build option name, such as `gnutls`, `fontconfig`, `dav1d`, `xvidcore` or a custom library name.

Examples:

```
./nix-android.sh -p android-r27d --enable-lib-gnutls --rebuild-lib-gnutls
./android.sh --enable-lib-gnutls --rebuild-lib-gnutls
```

The option works with all platform entry points: `nix-android.sh`, `nix-ios.sh`, `nix-linux.sh`, `nix-macos.sh`, `nix-tvos.sh`, `nix-visionos.sh`, `nix-web.sh`, their matching root `<target>.sh` scripts and `windows.sh`.

`--rebuild-lib-LIBRARY` only affects the build skip check. It does not enable a library, download sources again or regenerate build files.

- To enable an optional library, also pass `--enable-lib-LIBRARY` or use `--enable-lib-all`.
- To download source code again, use `--redownload-lib-LIBRARY`.
- To regenerate Autotools files, use `--reconf-lib-LIBRARY --rebuild-lib-LIBRARY`.

Example:

```
./nix-android.sh -p android-r27d --enable-lib-kvazaar --reconf-lib-kvazaar --rebuild-lib-kvazaar
```

If the rebuilt library is a dependency of another enabled library, the dependent library may also be rebuilt in the same run. For example, rebuilding `libuuid` can trigger enabled `fontconfig` and `libass` rebuilds.

`FFmpeg` and `FFmpegKit` are part of the main build flow and are not controlled by `--rebuild-lib-LIBRARY`.
