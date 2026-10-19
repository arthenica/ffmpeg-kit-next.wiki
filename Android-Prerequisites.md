This page lists the tools required to build `FFmpegKitNext` for Android.

For build commands, see [Building Android](Building-Android). For Android build options, see [android.sh](android.sh).

### Requirements With Nix

Install the [Nix package manager](Nix) on a supported build host. Do not install NixOS for this project; the scripts require Nix, not the NixOS operating system.

The current Android Nix profile supports:

- macOS on Apple Silicon
- macOS on Intel
- conventional Linux on x86_64 with a standard glibc/FHS-compatible runtime

NixOS is not a supported Android build host. Android Gradle Plugin may download generic Linux tools such as AAPT2, and those tools can fail on stock NixOS runtimes.

The `android-r27d` profile provides the Android toolchain and host build tools used by the build scripts:

- Android SDK Platform `34`
- Android SDK Build Tools `35.0.0`
- Android SDK Command-line Tools `13.0`
- Android SDK Platform Tools `35.0.2`
- Android NDK r27d, `27.3.13750724`
- CMake `3.22.1`
- JDK `17`
- Build-time tools compiler (`HOST_CC`): Clang, supplied by the profile
- Common build tools such as `autoconf`, `automake`, `libtool`, `pkg-config`, `gettext`, `cmake`, `bison`, `meson`, `ninja`, `nasm`, `yasm`, `gperf`, `python3`, `perl`, `ruby`, `make`, `patch`, `curl`, `wget`, `git`, `zip`, `unzip`, `tar`, `gzip` and `xz`

No separate Android SDK, Android NDK, CMake, JDK or host build-tool installation is normally required when using this profile.

### Requirements Without Nix

Direct Android builds are supported on macOS and Linux. You must install and maintain the Android toolchain and host build tools yourself.

Install these Android components with Android Studio or `sdkmanager`:

- Android SDK Platform `34`, used by `compileSdk`
- Android SDK Build Tools `35.0.0` or a compatible installed version
- Android NDK r27d, `27.3.13750724`, recommended for current builds
- CMake `3.22.1` or a compatible installed version
- Android SDK Command-line Tools and Platform Tools

Accept the Android SDK licenses before building.

Set these environment variables:

- `ANDROID_SDK_ROOT`: path to the Android SDK
- `ANDROID_NDK_ROOT`: path to the Android NDK
- `JAVA_HOME`: path to JDK `17`
- `ANDROID_HOME`: recommended for Gradle and Android tooling compatibility

Install the host build tools used by the scripts. Package names vary by operating system and package manager, but the tools are:

```
bash git curl wget zip unzip tar gzip xz make sed grep which autoconf automake libtool pkg-config gettext cmake bison meson ninja nasm yasm gperf python3 perl ruby patch file find doxygen
```

The build-time tools compiler (`HOST_CC`) builds executables that run on the build machine. It defaults to `clang` from the active `PATH`: Xcode Command Line Tools supplies it on macOS; for direct Linux builds, install your distribution's `clang` package. The scripts select it before adding the NDK to `PATH`.

To select another build-time tools compiler, set `HOST_CC` to its executable before building, for example `export HOST_CC=/usr/bin/gcc` on Linux. The NDK compiler still builds the Android libraries.

Some optional external libraries have extra host-package requirements:

- Autotools regeneration uses `autoreconf` and may also need `autopoint` from `gettext`.
- `autogen` is used by `libsndfile`.
- CMake and Meson based libraries use `cmake`, `meson` and `ninja`.
- `gperf` is used by `fontconfig`.
- `groff` is used by `libiconv`.
- `gtk-doc-tools` and `libtasn1` may be needed when bootstrapping `gnutls` on some hosts.
- `ragel` for `harfbuzz`
- `texinfo` for `gmp` on some hosts
- `nasm` for `x264`
- `yasm` for `libvpx` and some `x265` builds

On Homebrew, `gettext` tools such as `autopoint` may not be on `PATH` by default. Use `brew --prefix gettext` to add the correct `bin` and `share/aclocal` locations for your machine instead of hard-coding an Intel or Apple Silicon prefix.
