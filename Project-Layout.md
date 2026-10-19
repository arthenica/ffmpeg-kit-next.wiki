Files in this project are organised according to the layout below.
```
ffmpeg-kit-next/
├── .tmp/
├── android.sh
├── apple.sh
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── ios.sh
├── LICENSE
├── linux.sh
├── macos.sh
├── README.md
├── android/
│   ├── ffmpeg-kit-next-android-lib/
│   └── jni/
├── apple/
│   └── src/
├── docs/
├── flutter/
├── linux/
│   └── src/
├── nix-android.sh
├── nix-apple.sh
├── nix-ios.sh
├── nix-linux.sh
├── nix-macos.sh
├── nix-tvos.sh
├── nix-visionos.sh
├── nix-web.sh
├── prebuilt/
├── react-native/
├── scripts/
│   ├── android/
│   ├── apple/
│   ├── linux/
│   ├── web/
│   └── windows/
├── src/
├── tools/
├── tvos.sh
├── visionos.sh
├── web/
│   ├── js/
│   └── src/
├── web.sh
├── windows/
│   └── src/
└── windows.sh
```

The project root includes platform directories, direct build scripts (`android.sh`, `ios.sh`, `linux.sh`, `macos.sh`, `tvos.sh`, `visionos.sh`, `web.sh`, `windows.sh` and `apple.sh`), Nix wrapper scripts (`nix-android.sh`, `nix-ios.sh`, `nix-linux.sh`, `nix-macos.sh`, `nix-tvos.sh`, `nix-visionos.sh`, `nix-web.sh` and `nix-apple.sh`), one `LICENSE` file and three markdown files (`README.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md`).

- The `android` folder contains the files necessary to build the `FFmpegKitNext` Android library. These files are:
    - Configuration files required by `gradle`
    - A documentation configuration file for `doxygen`
    - The library source code inside the `ffmpeg-kit-next-android-lib` folder
    - NDK build files under the `jni` folder
    - A `README.md` file

- The `apple` directory includes the files necessary to build the `FFmpegKitNext` Objective-C library for iOS, macOS, iPadOS, tvOS and visionOS, together with the C API exported by macOS builds. They are:
    - Configuration files required by `Autotools`
    - A documentation configuration for `doxygen`
    - The library source code inside the `src` folder
    - A `README.md` file

- The `docs` folder contains the documentation and digital assets.

- The `flutter` folder contains the files of the `flutter` plugin, which supports the `Android`, `iOS`, `iPadOS`, `macOS`, `Linux` and `Windows` platforms.

- The `linux` directory includes the files necessary to build the `FFmpegKitNext` C/C++ library for Linux. These files are:
    - Configuration files required by `Autotools`
    - A documentation configuration for `doxygen`
    - The library source code inside the `src` folder
    - A `README.md` file

- The `react-native` folder contains the files of the `react-native` plugin, which supports the `Android` and `iOS` platforms.

- The `web` directory includes the files necessary to build the `FFmpegKitNext` JavaScript/WebAssembly package for browsers. These files are:
    - Configuration files required by `Autotools`
    - The C++ wrapper source code inside the `src` folder
    - The JavaScript API, worker runtime and TypeScript definitions inside the `js` folder
    - A `README.md` file

- The `windows` directory includes the files necessary to build the `FFmpegKitNext` C/C++ library for Windows. These files are:
    - Configuration files required by `Autotools`
    - The public headers, C API and C++ source code inside the `src` folder
    - A `README.md` file

- The `scripts` directory includes all the scripts called by the top-level build scripts.
    - Scripts responsible for compiling external libraries are grouped by platform name and can be found under the `android`, `apple`, `linux`, `web` and `windows` folders
    - The `function` scripts contain platform-specific bash functions
    - The `main` scripts are responsible for building an architecture for a platform
    - The `run` scripts execute the compilation scripts under the `android`, `apple`, `linux`, `web` and `windows` folders
    - The root build scripts (`android.sh`, `ios.sh`, `linux.sh`, `macos.sh`, `tvos.sh`, `visionos.sh`, `web.sh`, `windows.sh` and `apple.sh`) are the per-platform build entry points. The top-level `nix-<platform>.sh` wrappers only prepare a `Nix` environment and then invoke them for non-Windows platforms, so these scripts can be run directly to build without `Nix`, as long as the required toolchain is already available on the system. Windows always uses the direct `windows.sh` script under MSYS2 / MinGW-w64
    - The `source.sh` script contains external library repository URLs and their versions
    - The `variable.sh` script includes common variables used by all platforms

- The `src` directory is empty by default. The source code of the enabled external libraries is downloaded into this directory by the top-level build scripts.

- The `tools` directory includes patch files and release scripts.

- A temporary folder named `.tmp` is created at the start of the build to store temporary files needed by the scripts, such as the `gas-preprocessor.pl` script and the `gnu-config` project.

- After compilation, all compiled objects (libraries, frameworks, xcframeworks, Android archives, etc.) are created as bundles under the `prebuilt` directory.
    - The `Android` archive (`.aar`) in local `Maven` format is located under the `bundle-android-aar-${API}-maven` folder
    - The `iOS`/`iPadOS` `frameworks` are located under the `bundle-apple-framework-ios-${IOS_MIN_VERSION}` folder
    - The `iOS`/`iPadOS` `xcframework` is located under the `bundle-apple-xcframework-ios-${IOS_MIN_VERSION}` folder
    - The `macOS` `frameworks` are located under the `bundle-apple-framework-macos-${MACOS_MIN_VERSION}` folder
    - The `macOS` `xcframework` is located under the `bundle-apple-xcframework-macos-${MACOS_MIN_VERSION}` folder
    - The `tvOS` `frameworks` are located under the `bundle-apple-framework-tvos-${TVOS_MIN_VERSION}` folder
    - The `tvOS` `xcframework` is located under the `bundle-apple-xcframework-tvos-${TVOS_MIN_VERSION}` folder
    - The `visionOS` `frameworks` are located under the `bundle-apple-framework-visionos-${VISIONOS_MIN_VERSION}` folder
    - The `visionOS` `xcframework` is located under the `bundle-apple-xcframework-visionos-${VISIONOS_MIN_VERSION}` folder
    - The `Linux` headers and libraries are located under the `bundle-linux` folder
    - The `Web` npm package is located under the `bundle-web-wasm32` folder
    - The `Windows` headers, DLLs, import libraries, `pkg-config` file and `CMake` package config are located under the `bundle-windows` folder
