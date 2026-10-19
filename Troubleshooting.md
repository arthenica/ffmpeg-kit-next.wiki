### General build issues

- If a wrapper exits with the following message, pass a profile explicitly.

  ```
  error: a nix profile is required. pass it with -p or --profile.
  ```

  Example:

  ```
  ./nix-android.sh -p android-r27d
  ```

- If an Android build fails with `ANDROID_TOOLCHAIN is not set`, `ANDROID_NDK_ROOT` is missing, or a similar SDK/NDK error, the Nix wrapper supplies Android SDK platform 34, build tools 35.0.0, CMake 3.22.1 and NDK r27d:

  ```
  ./nix-android.sh -p android-r27d
  ```

  If you use `./android.sh` directly, set `ANDROID_SDK_ROOT` and `ANDROID_NDK_ROOT` first, or pass a valid toolchain with `--toolchain=path`.

- If an Apple build fails because Xcode cannot be found, or because the detected Xcode version is too old, select a supported Xcode installation. The Nix `xcode26` profile requires Xcode 26.x or newer.

  ```
  export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
  ./nix-ios.sh -p xcode26
  ```

  If you use `./ios.sh`, `./macos.sh`, `./tvos.sh` or `./visionos.sh` directly, the same `DEVELOPER_DIR` or `xcode-select` setup must be valid in your shell before running the script.

- If a build fails after source files were partially downloaded, patched, or generated, rebuild only the affected library first. The top-level scripts support these advanced options:

  - `--rebuild-lib-LIBRARY` builds a library even if it is already installed.
  - `--reconf-lib-LIBRARY` regenerates Autotools build files before building that library.
  - `--redownload-lib-LIBRARY` downloads the source again even if it is already present.

  `--rebuild-lib-LIBRARY` does not enable the library. Keep the matching `--enable-lib-LIBRARY` option in the same command when the library is optional.

### Host tool errors

- If an Android, Apple or Web build reports `No C compiler found for the build machine. Install clang or set HOST_CC`, install host `clang` or set `HOST_CC` to a compiler that produces executables for the build machine. For example, on Linux:

  ```sh
  export HOST_CC=/usr/bin/gcc
  ./android.sh
  ```

  The host compiler builds tools used during compilation. The NDK, Xcode or Emscripten compiler still builds the target libraries. The Android and Web Nix profiles already supply host `clang`; Apple builds use Xcode's compiler.

- Windows builds require MSYS2 `CLANG64` on x86-64 or `CLANGARM64` on arm64. If the script reports `Unsupported MSYSTEM` or `Architecture mismatch`, reopen the matching shell and remove architecture selections for the other target. Plain `MSYS`, `MINGW64` and `UCRT64` are not supported. If it reports that `nasm` is missing on x86-64, install:

  ```sh
  pacman -S --needed ${MINGW_PACKAGE_PREFIX}-nasm
  ```

  See [Windows Prerequisites](Windows-Prerequisites).

- If a Web dynamic build reports that `libffmpegkit.so` is missing or empty, check GNU Libtool. Dynamic builds require version `2.5.4` or newer with Emscripten shared-library support; an older version may produce only `libffmpegkit.a`. Starting with `v9.0.1`, that result fails validation instead of being packaged as an incomplete bundle.

  Use the `web-wasm32-emscripten` Nix profile, or upgrade host Libtool and rerun the build with your original options. The scripts also reject missing or empty generated `libffmpegkit.js` and `libffmpegkit.wasm` files. See [Web Prerequisites](Web-Prerequisites).

- If a build wrapper cannot find GNU sed, it fails before the build starts:

  ```
  ./android.sh --enable-lib-openssl
  ERROR: GNU sed is required. Provide GNU sed via SED= or build inside the project's Nix shell, which includes it
  ```

  The Nix wrappers include GNU sed:

  ```
  ./nix-android.sh -p android-r27d --enable-lib-openssl
  ```

  With host tools, install GNU sed and assign its path to the `SED` environment variable before running the platform script:

  ```
  export SED=/path/to/gsed
  "$SED" --version
  ./android.sh --enable-lib-openssl
  ```

- If `gnutls` or another Autotools-based source fails with a missing generated file, such as:

  ```
  CC       parse-datetime.lo
  clang: error: no such file or directory: 'parse-datetime.c'
  clang: error: no input files
  ```

  first make sure the build is using a new enough `bison`. The Nix wrappers provide `bison` and write the selected tool path to `build.log`.

  With Nix:

  ```
  ./nix-android.sh -p android-r27d --enable-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
  ```

  With host tools:

  ```
  export BISON=/path/to/bison
  "$BISON" --version
  ./android.sh --enable-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
  ```

  If the source tree was generated before fixing `bison`, keep `--reconf-lib-LIBRARY` in the next build so the generated files are recreated.

- If a Meson based library fails with an error like the following, the build is usually using the wrong host Meson or missing the generated cross file.

  ```
  meson.build:25:0: ERROR: Could not invoke sanity test executable: [Errno 8] Exec format error: '.../sanitycheckc.exe'
  ```

  The Nix wrappers provide `meson` and `ninja`.

  With Nix:

  ```
  ./nix-android.sh -p android-r27d --enable-lib-dav1d --rebuild-lib-dav1d
  ```

  With host tools:

  ```
  export MESON=/path/to/meson
  "$MESON" --version
  ninja --version
  ./android.sh --enable-lib-dav1d --rebuild-lib-dav1d
  ```

  If the previous attempt left a stale source checkout, add `--redownload-lib-dav1d`; otherwise `--rebuild-lib-dav1d` is enough because the `dav1d` build directory is recreated on each run.

- If `autoreconf` fails because `autopoint` cannot be found:

  ```
  Can't exec "autopoint": No such file or directory
  autoreconf: autopoint is needed because this package uses Gettext
  ```

  the Nix profiles include `gettext` and set `ACLOCAL_PATH`.

  With Nix:

  ```
  ./nix-ios.sh -p xcode26 --enable-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
  ```

  With host tools, install `gettext`, make sure `autopoint` is in `PATH`, and set `ACLOCAL_PATH` if your package manager does not expose gettext's m4 files automatically:

  ```
  export PATH="/usr/local/opt/gettext/bin:$PATH"
  export ACLOCAL_PATH="/usr/local/opt/gettext/share/aclocal:$ACLOCAL_PATH"
  which autopoint
  ./ios.sh --enable-lib-gnutls --reconf-lib-gnutls --rebuild-lib-gnutls
  ```

  On Apple Silicon Homebrew installations, replace `/usr/local/opt/gettext` with `/opt/homebrew/opt/gettext`. On Linux, use the gettext and `autopoint` paths installed by your distribution.

- On Windows, if a Meson or CMake based library fails to configure with:

  ```
  ERROR: This python3 seems to be msys/python on MSYS2 Windows, but you are in a MinGW environment
  ```

  the `msys` build of `meson`, `ninja` or `cmake` is on `PATH` instead of the MinGW one. Install the `${MINGW_PACKAGE_PREFIX}-` builds, which target Windows natively:

  ```
  pacman -S ${MINGW_PACKAGE_PREFIX}-meson ${MINGW_PACKAGE_PREFIX}-ninja ${MINGW_PACKAGE_PREFIX}-cmake ${MINGW_PACKAGE_PREFIX}-cmake-cmcldeps
  ```

### Library-specific issues

- If `gnutls` fails with the following error, rebuild its crypto dependencies and then `gnutls`.

  ```
  configure: error: Nettle lacks the required rsa_sec_decrypt function
  ```

  Example for Android:

  ```
  ./nix-android.sh -p android-r27d --enable-lib-gnutls --rebuild-lib-gmp --rebuild-lib-nettle --rebuild-lib-gnutls
  ```

  If the source checkout is stale or submodules were interrupted, add `--redownload-lib-nettle --redownload-lib-gnutls`.

- If `kvazaar` fails on a first build or after an interrupted Autotools generation, rebuild it with a fresh `autoreconf`.

  ```
  ./nix-android.sh -p android-r27d --enable-lib-kvazaar --reconf-lib-kvazaar --rebuild-lib-kvazaar
  ```

  The current build scripts already run `kvazaar` without parallel `make`, so repeated failures usually indicate stale generated files rather than a parallel build race.

- If `fontconfig` fails with unresolved `uuid_*` symbols, rebuild `libuuid` and `fontconfig`.

  ```
  undefined reference to 'uuid_unparse'
  undefined reference to 'uuid_parse'
  undefined reference to 'uuid_copy'
  ```

  Android example:

  ```
  ./nix-android.sh -p android-r27d --enable-lib-fontconfig --rebuild-lib-libuuid --rebuild-lib-fontconfig
  ```

  Apple builds use platform-specific `libuuid` library names:

  ```
  ./nix-ios.sh -p xcode26 --enable-lib-fontconfig --rebuild-lib-ios-libuuid --rebuild-lib-fontconfig
  ./nix-macos.sh -p xcode26 --enable-lib-fontconfig --rebuild-lib-macos-libuuid --rebuild-lib-fontconfig
  ./nix-tvos.sh -p xcode26 --enable-lib-fontconfig --rebuild-lib-tvos-libuuid --rebuild-lib-fontconfig
  ./nix-visionos.sh -p xcode26 --enable-lib-fontconfig --rebuild-lib-visionos-libuuid --rebuild-lib-fontconfig
  ```

  If `libass` is enabled in the same build, include `--rebuild-lib-libass` as well because it depends on `fontconfig`.

- If `xvidcore` fails with a filesystem error such as `install: mkdir ... File exists`, rerun the build for `xvidcore`.

  ```
  ./nix-android.sh -p android-r27d --enable-gpl --enable-lib-xvidcore --rebuild-lib-xvidcore
  ```

  The current scripts build `xvidcore` serially. This error is normally left over from an interrupted or stale build directory.

### When to redownload

Use `--redownload-lib-LIBRARY` when a source checkout is corrupted, a submodule update failed, or a library was downloaded before the current `ffmpeg-kit-next` patch set was applied. Use `--reconf-lib-LIBRARY` when `configure`, `Makefile.in`, `aclocal.m4`, or other generated Autotools files are stale. Use `--rebuild-lib-LIBRARY` when installed artifacts under `prebuilt` are stale or were built with different options.
