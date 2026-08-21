`FFmpegKitNext` for Android can be built in two ways. The default, recommended and supported workflow uses the [Nix package manager](Nix) through `./nix-android.sh`. Building without Nix is also supported by installing the required Android toolchain yourself and running `./android.sh` directly.

Before building, review [Android Prerequisites](Android-Prerequisites). For the full Android option reference, see [android.sh](android.sh).

### Build With Nix

Use the Nix workflow for normal builds, CI builds and reproducible host environments.

```
./nix-android.sh --list-profiles
./nix-android.sh -p android-r27d
```

The Nix wrapper enters the selected profile and then calls `./android.sh` inside that environment. Nix means the [Nix package manager](Nix), not NixOS. NixOS is not a supported Android build host.

### Build Without Nix

To build without Nix, install and maintain the Android SDK, NDK, JDK and host tools yourself, then call the direct script from the project root:

```
./android.sh
```

The direct script uses the environment described in [Android Prerequisites](Android-Prerequisites), especially `ANDROID_SDK_ROOT`, `ANDROID_NDK_ROOT` and `JAVA_HOME`.

### Build Options

The same Android build options can be passed to both commands. For example:

```
./nix-android.sh -p android-r27d --enable-lib-libwebp --disable-arch-arm-v7a-neon
./android.sh --enable-lib-libwebp --disable-arch-arm-v7a-neon
```

Use `--enable-gpl` when enabling GPL-licensed libraries such as `x264`, `x265`, `xvidcore`, `libvidstab` or `rubberband`.

Use `--prefab` when the generated AAR should include Android Prefab metadata for native/CMake consumers. See [Android Prefab](Android-Prefab) for the generated modules, CMake integration pattern and test app.

The complete option list is documented in [android.sh](android.sh).

### Build Flow

The Android build has these phases:

1. Build `FFmpeg` and enabled external libraries with the Android NDK toolchain.
2. Build the native `FFmpegKitNext` Android library with `ndk-build`.
3. Package the Kotlin/Java API and native libraries into an Android Archive (`.aar`) with the Gradle wrapper.
4. If `--prefab` is enabled, inject the generated Prefab package into the AAR.

### Build Output

Build outputs are written under `prebuilt`.

A default API `24` Android build creates a local Maven repository similar to:

```
prebuilt/bundle-android-aar-24-maven/
  com/arthenica/ffmpeg-kit-next/<version>/
    ffmpeg-kit-next-<version>.aar
    ffmpeg-kit-next-<version>.pom
```

Use the generated local Maven repository from your Android application or copy it into your own artifact repository.

When `--prefab` is enabled, the AAR inside that repository also contains a `prefab/` directory for Android Gradle Plugin native consumers.
