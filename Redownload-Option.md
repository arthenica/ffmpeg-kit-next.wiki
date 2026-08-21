The repository does not keep external library sources in tree. Build scripts download `FFmpeg` and enabled external libraries into `src` before building them.

Use `--redownload-lib-LIBRARY` to delete the existing source checkout and download it again.

```
--redownload-lib-LIBRARY
```

Replace `LIBRARY` with the build option name, such as `ffmpeg`, `gnutls`, `dav1d`, `fontconfig`, `xvidcore` or a custom library name.

Examples:

```
./nix-android.sh -p android-r27d --enable-lib-gnutls --redownload-lib-gnutls --rebuild-lib-gnutls
./android.sh --enable-lib-gnutls --redownload-lib-gnutls --rebuild-lib-gnutls
```

`--redownload-lib-LIBRARY` only refreshes the source checkout. It does not enable the library, force installed artifacts to rebuild, or regenerate Autotools files.

- To redownload an optional library, also pass `--enable-lib-LIBRARY` or use `--enable-lib-all`.
- To compile the redownloaded source when `prebuilt` artifacts already exist, also pass `--rebuild-lib-LIBRARY`.
- To regenerate Autotools files after redownloading, also pass `--reconf-lib-LIBRARY`.

Example:

```
./nix-android.sh -p android-r27d --enable-lib-kvazaar --redownload-lib-kvazaar --reconf-lib-kvazaar --rebuild-lib-kvazaar
```

Use this option when a source checkout is corrupted, incomplete, manually changed, or downloaded before the current patch set was applied.

The option works with all platform entry points.
