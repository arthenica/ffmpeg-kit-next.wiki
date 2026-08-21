If you prefer not to use Nix, run the root `<platform>.sh` scripts directly. These are the same build entry points the Nix wrappers invoke — the difference is that you are responsible for installing the platform-specific dependencies and for providing a compatible toolchain.

### Android

Install the Android SDK and NDK, then set the `ANDROID_SDK_ROOT` and `ANDROID_NDK_ROOT` environment variables before running the script.

```
export ANDROID_SDK_ROOT=<Android SDK Path>
export ANDROID_NDK_ROOT=<Android NDK Path>
./android.sh
```

### iOS / iPadOS

Install `Xcode` (with its command-line tools), then run:

```
./ios.sh
```

### Linux

Install a C/C++ build toolchain and the required build tools (compilers, `Autotools`, `pkg-config`, etc.), then run:

```
./linux.sh
```

### macOS

Install `Xcode` (with its command-line tools), then run:

```
./macos.sh
```

### tvOS

Install `Xcode` (with its command-line tools), then run:

```
./tvos.sh
```

### visionOS

Install `Xcode` (with its command-line tools), then run:

```
./visionos.sh
```

### Web

Install Emscripten, CMake and the required host build tools, then run:

```
./web.sh
```

### Windows

Install MSYS2 and the MinGW-w64 toolchain described in [MinGW Toolchain](MinGW-Toolchain), then run from the matching MSYS2 shell:

```
./windows.sh
```

For platforms with Nix wrappers, the root `<platform>.sh` scripts accept the same build options as the Nix wrappers, minus the `-p`/`--profile` argument. Windows has no Nix wrapper; run `./windows.sh --help` to see its available options.
