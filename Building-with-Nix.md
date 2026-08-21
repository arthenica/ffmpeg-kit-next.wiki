1. Install the `Nix` package manager by following the **Nix** section at [nixos.org/download](https://nixos.org/download/). Do not install NixOS; the scripts require Nix, not the NixOS operating system. See [Nix](Nix) and [Host Support](Host-Support) before choosing a host or CI image.
2. From the project root, invoke the `nix-<platform>.sh` wrapper for your target platform. Each wrapper prepares the Nix environment and then runs the build for you

Every wrapper requires a Nix profile, passed with `-p`/`--profile`. Run `--list-profiles` to see the profiles available on your supported host (they differ per operating system).

The scripts require the Nix package manager on a supported host. Installing Nix inside an unsupported runtime does not make that runtime supported.

Windows builds do not use Nix. Use [Building Windows](Building-Windows) with the [MinGW Toolchain](MinGW-Toolchain) instead.

```
./nix-android.sh --list-profiles
```

### Android

```
./nix-android.sh -p android-r27d
```

### iOS / iPadOS

```
./nix-ios.sh -p xcode26
```

### Linux

```
./nix-linux.sh -p default
```

### macOS

```
./nix-macos.sh -p xcode26
```

### tvOS

```
./nix-tvos.sh -p xcode26
```

### visionOS

```
./nix-visionos.sh -p xcode26
```

### Web

```
./nix-web.sh -p web-wasm32-emscripten
```

All wrappers support additional options to enable/disable specific external libraries and/or architectures. Run any wrapper with `--help` to see the full list of options for that platform, for example:

```
./nix-android.sh --help
```
