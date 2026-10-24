The following table shows the default minimum deployment targets by `FFmpegKitNext` release and [Xcode](https://developer.apple.com/xcode/) version, with the latest release first. Starting with `v9.0.1`, defaults depend on the detected platform SDK.

<table role="table">
<thead>
<tr>
<th align="center">FFmpegKitNext</th>
<th align="center">Xcode</th>
<th align="center">Minimum iOS</th>
<th align="center">Minimum iPadOS</th>
<th align="center">Minimum Mac Catalyst</th>
<th align="center">Minimum macOS</th>
<th align="center">Minimum tvOS</th>
<th align="center">Minimum visionOS</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center" rowspan="2"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.2">9.0.2</a></td>
<td align="center">27.x</td>
<td align="center">15.0</td>
<td align="center">15.0</td>
<td align="center">15.0</td>
<td align="center">11.0</td>
<td align="center">15.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center">26.x</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center" rowspan="2"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.1">9.0.1</a></td>
<td align="center">27.x</td>
<td align="center">15.0</td>
<td align="center">15.0</td>
<td align="center">15.0</td>
<td align="center">11.0</td>
<td align="center">15.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center">26.x</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v9.0.0">9.0.0</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v8.1.1">8.1.1</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v8.1.0">8.1.0</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v7.1.0">7.1.0</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v6.1.1">6.1.1</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
<tr>
<td align="center"><a href="https://github.com/arthenica/ffmpeg-kit-next/releases/tag/v6.1.0">6.1.0</a></td>
<td align="center">26.3</td>
<td align="center">12.1</td>
<td align="center">12.1</td>
<td align="center">14.0</td>
<td align="center">10.15</td>
<td align="center">11.0</td>
<td align="center">1.0</td>
</tr>
</tbody>
</table>

## Notes

- The `v9.0.1` and `v9.0.2` rows describe build-script defaults for the SDKs supplied by Xcode 26.x and 27.x. SDK 27 or newer requires the higher iOS, Mac Catalyst, macOS and tvOS targets because of libc++; do not override them with the older defaults.
- The [Apple build workflows in v9.0.2](https://github.com/arthenica/ffmpeg-kit-next/blob/v9.0.2/.github/workflows/ios-build-scripts.yml) pin Xcode `26.6`. The `xcode26` Nix profile also accepts newer Xcode installations, so its name does not determine the SDK or deployment targets.
- iPadOS uses the same build target and minimum version as iOS.
- Mac Catalyst uses a separate minimum target from iOS.
- The Apple umbrella build supports overriding these defaults with `--ios-target`, `--mac-catalyst-target`, `--macos-target`, `--tvos-target`, and `--visionos-target`.
