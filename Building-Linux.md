`FFmpegKitNext` for Linux can be built in two ways. The default, recommended and supported workflow uses the [Nix package manager](Nix) through `./nix-linux.sh`. Building without Nix is also supported by installing the required Linux toolchain yourself and running `./linux.sh` directly.

Before building, review [Linux Prerequisites](Linux-Prerequisites). For the full Linux option reference, see [linux.sh](linux.sh).

### Build With Nix

Use the Nix workflow for normal builds, CI builds and reproducible host environments.

```
./nix-linux.sh --list-profiles
./nix-linux.sh -p <linux-profile>
```

The Linux profile name is generated from the host glibc version and is printed by `--list-profiles`. The Nix wrapper enters the selected profile and then calls `./linux.sh` inside that environment.

### Build Without Nix

To build without Nix, install and maintain the compiler toolchain and host tools yourself, then call the direct script from the project root:

```
./linux.sh
```

The direct script uses the environment described in [Linux Prerequisites](Linux-Prerequisites).

### Build Options

The same Linux build options can be passed to both commands. For example:

```
./nix-linux.sh -p <linux-profile> --enable-lib-libjxl --enable-lib-linux-fontconfig
./linux.sh --enable-lib-libjxl --enable-lib-linux-fontconfig
```

Use `--enable-gpl` when enabling GPL-licensed libraries such as `x264`, `linux-x265`, `linux-xvidcore`, `linux-libvidstab` or `linux-rubberband`.

The complete option list is documented in [linux.sh](linux.sh).

### Build Flow

The Linux build has three phases:

1. Download `FFmpeg`, RapidJSON and enabled external-library sources when they are not already available locally.
2. Build `FFmpeg`, `FFmpegKitNext` and enabled source-built external libraries for the native Linux host architecture, either `x86_64` or `arm64`.
3. Create a Linux bundle containing headers, shared libraries and `pkg-config` files.

### Build Output

Build outputs are written under `prebuilt`.

The Linux bundle is created under:

```
prebuilt/bundle-linux/ffmpeg-kit-next/
  include/
  lib/
  pkgconfig/
```

Use the generated headers, shared libraries and `pkg-config` files from this folder in your Linux application or package build.
