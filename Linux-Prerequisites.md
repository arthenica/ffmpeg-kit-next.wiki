This page lists the tools required to build `FFmpegKitNext` for Linux.

For build commands, see [Building Linux](Building-Linux). For Linux build options, see [nix-linux.sh](nix-linux.sh).

Linux builds target the native architecture of the Linux host. Supported architectures are `x86_64` and `arm64`.

### Requirements With Nix

Install the [Nix package manager](Nix) on a conventional `x86_64` or `arm64` Linux host with a standard glibc/FHS-compatible runtime.

NixOS is not required and is not a supported build host for this project.

The Linux Nix profile name is generated from the host glibc version. Use:

```
./nix-linux.sh --list-profiles
```

The printed Linux profile provides the compiler toolchain and host build tools used by the build scripts, including `clang`, `llvm`, `lld`, `libclang`, `gcc`, `autoconf`, `automake`, `libtool`, `pkg-config`, `gettext`, `cmake`, `bison`, `meson`, `ninja`, `nasm`, `yasm`, `gperf`, `python3`, `perl`, `ruby`, `make`, `patch`, `curl`, `wget`, `git`, `zip`, `unzip`, `tar`, `gzip`, `xz`, `rsync`, `tcl`, `texinfo`, `ragel`, `groff` and `gtk-doc`.

No separate compiler, Autotools, CMake, Meson, Ninja, `pkg-config` or gettext installation is normally required when using this profile.

Linux `--enable-lib-linux-*` options use system development packages through `pkg-config`. If you enable one of those options, install the corresponding system `-dev` package on the host.

### Requirements Without Nix

Direct Linux builds are supported on `x86_64` and `arm64` Linux. You must install and maintain the compiler toolchain and host build tools yourself.

Install the host build tools used by the scripts. Package names vary by distribution, but the tools are:

```
bash git curl wget zip unzip tar gzip xz-utils make sed grep which autoconf automake libtool pkg-config gettext cmake bison meson ninja-build nasm yasm gperf python3 perl ruby patch file find doxygen clang llvm lld gcc gawk rsync tcl texinfo ragel groff gtk-doc-tools
```

RapidJSON is downloaded by `./linux.sh`; a distro-provided RapidJSON development package is not required for the normal build flow.

### Optional System Libraries

Install these development packages only when enabling the matching `--enable-lib-linux-*` option. Debian/Ubuntu package names are shown as examples.

| Build option | Debian/Ubuntu package examples |
| :---- | :---- |
| `--enable-lib-linux-alsa` | `libasound2-dev` |
| `--enable-lib-linux-fontconfig` | `libfontconfig1-dev` |
| `--enable-lib-linux-freetype` | `libfreetype-dev` |
| `--enable-lib-linux-fribidi` | `libfribidi-dev` |
| `--enable-lib-linux-gmp` | `libgmp-dev` |
| `--enable-lib-linux-gnutls` | `libgnutls28-dev` |
| `--enable-lib-linux-harfbuzz` | `libharfbuzz-dev` |
| `--enable-lib-linux-lame` | `libmp3lame-dev` |
| `--enable-lib-linux-libass` | `libass-dev` |
| `--enable-lib-linux-libiconv` | provided by glibc on Debian/Ubuntu; no separate package is normally needed |
| `--enable-lib-linux-libtheora` | `libtheora-dev` |
| `--enable-lib-linux-libvorbis` | `libvorbis-dev` |
| `--enable-lib-linux-libvpx` | `libvpx-dev` |
| `--enable-lib-linux-libwebp` | `libwebp-dev` |
| `--enable-lib-linux-libxml2` | `libxml2-dev` |
| `--enable-lib-linux-opencl` | `ocl-icd-opencl-dev`, `opencl-headers` |
| `--enable-lib-linux-opencore-amr` | `libopencore-amrnb-dev`, `libopencore-amrwb-dev` |
| `--enable-lib-linux-opus` | `libopus-dev` |
| `--enable-lib-linux-sdl` | `libsdl2-dev` |
| `--enable-lib-linux-shine` | `libshine-dev` |
| `--enable-lib-linux-snappy` | `libsnappy-dev` |
| `--enable-lib-linux-soxr` | `libsoxr-dev` |
| `--enable-lib-linux-speex` | `libspeex-dev` |
| `--enable-lib-linux-tesseract` | `libtesseract-dev` |
| `--enable-lib-linux-twolame` | `libtwolame-dev` |
| `--enable-lib-linux-vaapi` | `libva-dev` |
| `--enable-lib-linux-v4l2` | `libv4l-dev` |
| `--enable-lib-linux-vo-amrwbenc` | `libvo-amrwbenc-dev` |
| `--enable-lib-linux-zlib` | `zlib1g-dev` |
| `--enable-lib-linux-libvidstab` | `libvidstab-dev` |
| `--enable-lib-linux-rubberband` | `librubberband-dev` |
| `--enable-lib-linux-x265` | `libx265-dev` |
| `--enable-lib-linux-xvidcore` | `libxvidcore-dev` |
