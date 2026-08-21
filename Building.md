There are two ways to build `FFmpegKitNext` native libraries, except on Windows:

- **[Building with Nix](https://github.com/arthenica/ffmpeg-kit-next/wiki/Building-with-Nix) (recommended)** — Uses the [Nix package manager](Nix) to provide pinned build tools, inputs and toolchains on supported hosts. This is the default, recommended and supported workflow. NixOS is not required and is not a supported build host.

- **[Building without Nix](https://github.com/arthenica/ffmpeg-kit-next/wiki/Building-without-Nix)** — Runs the root `<platform>.sh` scripts directly after you install the required platform toolchain and host build tools yourself.

Windows is built directly with the MSYS2 / MinGW-w64 toolchain. See [Building Windows](Building-Windows) and [MinGW Toolchain](MinGW-Toolchain).

After a successful build, the compiled `FFmpeg` and `FFmpegKitNext` libraries are placed under the `prebuilt` directory. The [Project Layout](https://github.com/arthenica/ffmpeg-kit-next/wiki/Project-Layout) wiki page lists where the binaries for each platform end up within `prebuilt`.

The build scripts only print progress to the console. The actual build output is redirected to the [build.log](https://github.com/arthenica/ffmpeg-kit-next/wiki/Logs) file. If you hit an error, that is the first file to check. It explains why the build failed.
