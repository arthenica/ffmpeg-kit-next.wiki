`FFmpegKitNext` for visionOS can be built with the recommended Nix wrapper or by calling the direct visionOS build script.

Before building, review [visionOS Prerequisites](visionOS-Prerequisites). For the full visionOS option reference, see [nix‐visionos.sh](nix‐visionos.sh).

### Build With Nix

Use the Nix wrapper for normal builds, CI builds and reproducible host environments.

```
./nix-visionos.sh --list-profiles
./nix-visionos.sh -p xcode26 -x --spm
```

The wrapper enters the selected Nix profile and then calls `scripts/start-visionos.sh` inside that environment.

Use `-x` or `--xcframework` to build `xcframework` bundles. Use `--spm` with `-x` to create a local `Package.swift` next to the generated `xcframeworks`. Omit both options if you want framework bundles instead.

### Build Without Nix

If you maintain Xcode and the host tools yourself, call the direct script from the project root:

```
./scripts/start-visionos.sh -x --spm
```

The direct script uses the environment described in [visionOS Prerequisites](visionOS-Prerequisites).

### Build Options

The same visionOS build options can be passed to both commands. For example:

```
./nix-visionos.sh -p xcode26 -x --spm --enable-visionos-videotoolbox --disable-arm64-simulator
./scripts/start-visionos.sh -x --spm --enable-visionos-videotoolbox --disable-arm64-simulator
```

Use `--enable-gpl` when enabling GPL-licensed libraries such as `x264`, `x265`, `xvidcore`, `libvidstab` or `rubberband`.

The complete option list is documented in [nix‐visionos.sh](nix‐visionos.sh).

### Build Flow

The visionOS build has two phases:

1. Build `FFmpeg`, `FFmpegKitNext` and enabled external libraries for the enabled visionOS and simulator architectures.
2. Package the generated binaries into framework bundles or `xcframework` bundles, and optionally create a local Swift package manifest.

### Build Output

Build outputs are written under `prebuilt`.

Common output folders are:

```
prebuilt/bundle-apple-xcframework-visionos-1.0/
prebuilt/bundle-apple-framework-visionos-1.0/
prebuilt/bundle-apple-framework-xros-1.0/
prebuilt/bundle-apple-framework-xrsimulator-1.0/
```

When `--spm` is used, `Package.swift` is created in the generated `xcframework` folder.
