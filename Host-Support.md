Host support means the machine that runs the build scripts. It is separate from the platforms where the generated library can run.

In this documentation, **Nix** means the [Nix package manager](Nix), not the NixOS operating system. NixOS is not required and is not a supported build host.

## Recommended Nix hosts

The Nix package manager is the safest and recommended build path. The Nix wrappers enter a pinned `nix develop` profile and then call the matching direct script, such as `./android.sh` or `./ios.sh`. This keeps build tools, `pkg-config`, Autotools, Android SDK/NDK/CMake and other host inputs consistent across supported machines.

Nix does not make unsupported host combinations valid. Apple platform builds still require macOS with the required Xcode and SDKs installed.

The documented Linux build hosts are conventional Linux distributions with a standard glibc/FHS-compatible runtime. Stock NixOS uses a different runtime layout, so it is not a supported build host for this project.

WSL2 with a normal Linux distribution and the Nix package manager should be technically capable of running the Android, Linux and Web Nix wrappers, because those wrappers use the same Linux flake profiles. However, WSL is not part of the project's tested host matrix, so treat WSL build results as unverified.

The project flake currently provides local Nix profiles for `aarch64-darwin`, `aarch64-linux`, `x86_64-darwin` and `x86_64-linux`.

| FFmpegKitNext library / output | Safe and recommended Nix host | Nix wrapper | Profile |
| :---- | :---- | :---- | :---- |
| Android | macOS or conventional x86_64 Linux | `./nix-android.sh` | `android-r27d` |
| iOS / iPadOS | macOS | `./nix-ios.sh` | `xcode26` |
| macOS | macOS | `./nix-macos.sh` | `xcode26` |
| tvOS | macOS | `./nix-tvos.sh` | `xcode26` |
| visionOS | macOS | `./nix-visionos.sh` | `xcode26` |
| Apple umbrella xcframework | macOS | `./nix-apple.sh` | `xcode26` |
| Linux | conventional x86_64 or arm64 Linux | `./nix-linux.sh` | Use the profile printed by `--list-profiles` e.g. `linux-arm64-glibc-2_40` |
| Web | macOS or conventional Linux | `./nix-web.sh` | `web-wasm32-emscripten` |

Use `--list-profiles` to see the profiles available on the current host:

```bash
./nix-android.sh --list-profiles
./nix-linux.sh --list-profiles
```

Then pass the selected profile with `-p` or `--profile`:

```bash
./nix-android.sh -p android-r27d
./nix-ios.sh -p xcode26 -x
./nix-linux.sh -p <profile-from-list>
./nix-web.sh -p web-wasm32-emscripten
```

Build options are passed after the profile in the same way as the direct scripts:

```bash
./nix-android.sh -p android-r27d --enable-lib-libwebp
./nix-macos.sh -p xcode26 --enable-lib-openssl
```

Use Nix for normal builds, CI builds and when you are diagnosing host tool errors. Use direct scripts only when you intentionally want to use a manually maintained build environment.

## Non-Nix host support

The direct scripts remain supported. They are useful when the host already has a known-good toolchain or when you need to debug outside Nix. They are also more sensitive to local `PATH`, package manager, Android SDK/NDK, Xcode, compiler, `pkg-config` and Autotools differences.

| FFmpegKitNext library / output | Direct script | Supported non-Nix host |
| :---- | :---- | :---- |
| Android | `./android.sh` | Linux, macOS |
| iOS / iPadOS | `./ios.sh` | macOS |
| macOS | `./macos.sh` | macOS |
| tvOS | `./tvos.sh` | macOS |
| visionOS | `./visionos.sh` | macOS |
| Apple umbrella xcframework | `./apple.sh` | macOS <sup>1</sup> |
| Linux | `./linux.sh` | Linux |
| Web | `./web.sh` | Linux, macOS |
| Windows | `./windows.sh` | native Windows with MSYS2 / MinGW-w64 <sup>2</sup> |

Other direct-script host combinations should be treated as unsupported.

<sup>1</sup> `apple.sh` and `nix-apple.sh` package existing Apple platform frameworks into an umbrella xcframework. They do not compile iOS, tvOS, macOS or visionOS libraries again. Build the platform-specific Apple frameworks first.

<sup>2</sup> Windows builds target the native architecture of the Windows host. Use `CLANG64` on an `x86-64` host or `CLANGARM64` on an `arm64` (`aarch64`) host. Both architectures are supported; cross-compilation between them is not supported.
