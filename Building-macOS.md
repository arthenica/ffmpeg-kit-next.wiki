`FFmpegKitNext` for macOS can be built in two ways. The default, recommended and supported workflow uses the [Nix package manager](Nix) through `./nix-macos.sh`. Building without Nix is also supported by installing the required Apple toolchain yourself and running `./macos.sh` directly.

Before building, review [macOS Prerequisites](macOS-Prerequisites). For the full macOS option reference, see [macos.sh](macos.sh).

### Build With Nix

Use the Nix workflow for normal builds, CI builds and reproducible host environments.

```
./nix-macos.sh --list-profiles
./nix-macos.sh -p xcode26 -x --spm
```

The Nix wrapper enters the selected profile and then calls `./macos.sh` inside that environment.

Use `-x` or `--xcframework` to build `xcframework` bundles. Use `--spm` with `-x` to create a local `Package.swift` next to the generated `xcframeworks`. Omit both options if you want framework bundles instead.

### Build Without Nix

To build without Nix, install and maintain Xcode and the host tools yourself, then call the direct script from the project root:

```
./macos.sh -x --spm
```

The direct script uses the environment described in [macOS Prerequisites](macOS-Prerequisites).

### Build Options

The same macOS build options can be passed to both commands. For example:

```
./nix-macos.sh -p xcode26 -x --spm --enable-lib-freetype --enable-lib-macos-avfoundation --disable-arch-arm64
./macos.sh -x --spm --enable-lib-freetype --enable-lib-macos-avfoundation --disable-arch-arm64
```

Use `--enable-gpl` when enabling GPL-licensed libraries such as `x264`, `x265`, `xvidcore`, `libvidstab` or `rubberband`.

The complete option list is documented in [macos.sh](macos.sh).

### Build Flow

The macOS build has two phases:

1. Build `FFmpeg`, `FFmpegKitNext` and enabled external libraries for the enabled macOS architectures.
2. Package the generated binaries into framework bundles or `xcframework` bundles, and optionally create a local Swift package manifest.

### Build Output

Build outputs are written under `prebuilt`.

Common output folders are:

```
prebuilt/bundle-apple-xcframework-macos-10.15/
prebuilt/bundle-apple-framework-macos-10.15/
```

When `--spm` is used, `Package.swift` is created in the generated `xcframework` folder.
