# Video Tutorials

This page lists official video tutorials for selected `FFmpegKitNext` build workflows and project features.

## Building

### Build FFmpegKitNext with Nix Package Manager

A walkthrough showing how to install the `Nix` package manager, list available Nix profiles, build `FFmpegKitNext` for iOS, enable external libraries, inspect `build.log` and review the generated artifacts under `prebuilt`.

- Video: [Build FFmpegKitNext with Nix Package Manager](https://youtu.be/c_XT40PE1Lw)
- Related pages: [Building](Building), [Building with Nix](Building-with-Nix), [Building iOS](Building-iOS), [Nix](Nix), [Logs](Logs)
- Commands covered:

```sh
./nix-ios.sh --list-profiles
./nix-ios.sh -p xcode26 --enable-lib-libvpx
./nix-ios.sh -p xcode26 --enable-lib-libvpx -x --spm --arch=arm64,arm64-simulator
```
