This page lists the tools required to build `FFmpegKitNext` for Web/WebAssembly.

For build commands, see [Building Web](Building-Web). For Web build options, see [web.sh](web.sh).

### Requirements With Nix

Install the [Nix package manager](Nix) on a supported macOS host or a conventional Linux host with a standard glibc/FHS-compatible runtime.

NixOS is not required and is not a supported Linux build host for this project.

The current Web Nix profile is `web-wasm32-emscripten`. It provides the Emscripten toolchain and host build tools used by the build scripts, including `emcc`, `em++`, `emar`, `emranlib`, `emstrip`, `emnm`, `emcmake`, `emmake`, `emconfigure`, `cmake`, `autoconf`, `automake`, `libtool`, `pkg-config`, `gettext`, `bison`, `meson`, `ninja`, `python3`, `perl`, `ruby`, `make`, `patch`, `curl`, `wget`, `git`, `zip`, `unzip`, `tar`, `gzip`, `xz`, `rsync`, `node` and related command-line tools.

No separate Emscripten, CMake, Autotools, Meson, Ninja, `pkg-config` or gettext installation is normally required when using this profile.

### Requirements Without Nix

Direct Web builds are supported when you maintain Emscripten and the host tools yourself.

Install:

- Emscripten SDK
- CMake
- A build-time tools compiler (`HOST_CC`), defaulting to `clang`
- The host build tools used by the scripts

`./web.sh` locates the Emscripten toolchain on `PATH` only. It does not read `EMSDK` and does not fall back to a known install location, so the SDK must be installed, activated and put on `PATH` in the shell that runs the build.

A freshly cloned `emsdk` has no active toolchain, so `source emsdk_env.sh` on its own is not enough the first time. Install and activate a version once (use the version from [Emscripten Compatibility](Emscripten-Compatibility)):

```
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install 5.0.6
./emsdk activate 5.0.6
source ./emsdk_env.sh
```

The `install` and `activate` steps are only needed once per version. After that, each new shell that runs the build only needs to put the already-activated toolchain on `PATH`:

```
source /path/to/emsdk/emsdk_env.sh
```

These commands must all resolve on `PATH`:

```
emcc em++ emar emranlib emstrip emnm emcmake emmake emconfigure
```

`emcc`, `em++`, `emar`, `emranlib`, `emstrip` and `emnm` become the compiler and binutils used for every library. `emcmake`, `emmake` and `emconfigure` wrap the CMake, Make and Autotools based library builds. A normal `emsdk_env.sh` activation provides all of them.

See [Emscripten Compatibility](Emscripten-Compatibility) for the Emscripten version each release is tested with. `./web.sh` uses whatever version is on `PATH`, so verify it with `emcc --version` before building.

The build-time tools compiler (`HOST_CC`) builds executables that run on the build machine. The scripts default to `clang` from the active `PATH`, and the Nix profile supplies Clang for this role. For a direct build, install Clang or set `HOST_CC` to a suitable C compiler. Emscripten's `emcc` remains the compiler for WebAssembly libraries.

Package names vary by operating system and package manager, but the tools are:

```
bash git curl wget zip unzip tar gzip xz make sed grep which autoconf automake libtool pkg-config gettext cmake bison meson ninja python3 perl ruby patch file find gawk rsync texinfo
```

**Dynamic linking requires GNU Libtool 2.5.4 or newer.** This version added Emscripten shared-library support. Older versions, including Libtool 2.4.7 supplied by Ubuntu 24.04, can fall back to building `libffmpegkit.a` even when dynamic linking is selected. Starting with `v9.0.1`, the scripts reject that result and fail the build when the required `libffmpegkit.so` or generated `libffmpegkit.js`/`libffmpegkit.wasm` runtime is missing or empty.

Check the host tool version before building. The `web-wasm32-emscripten` Nix profile already supplies a suitable Libtool version.

Some optional external libraries need extra host tools. Install these when enabling the matching libraries:

- `autogen` is used by `libsndfile`.
- `gperf` is used by `fontconfig`.
- `ragel` is used by `harfbuzz`.
- `texinfo` is used by `gmp` on some hosts.

### Browser Requirements

`ffmpeg-kit-next-web` runs the native wrapper in a module `Web Worker` and requires:

- WebAssembly
- Module `Web Worker` support
- `SharedArrayBuffer`

Because pthreads are enabled for normal `ffmpeg-kit` Web builds, the hosting page must be cross-origin isolated. Serve it with both response headers:

```
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Without these headers, browsers do not expose `SharedArrayBuffer` and the WebAssembly module fails to instantiate.
