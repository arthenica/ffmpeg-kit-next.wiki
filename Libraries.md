The following table shows the types of libraries distributed in `FFmpegKitNext` bundles.

Notes:
1. On `Apple` platforms, the primary distribution formats are `xcframeworks` and `frameworks`. The library types listed below are used to create these bundles
2. On `Linux`, `FFmpeg` is linked against two sets of External Libraries. The first consists of static libraries downloaded and built by the `FFmpegKitNext` build scripts. The second consists of shared libraries installed manually on the host system. The table below shows only the former
3. Supplementary Libraries are dependencies required to build External Libraries
4. On `Web`, dynamic linkage builds load FFmpeg side modules at runtime. Static linkage builds link FFmpeg libraries into one main WebAssembly module
5. On `Windows`, the bundle contains runtime DLLs and import libraries. External and supplementary libraries built by `FFmpegKitNext` are linked statically into the generated DLLs

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center">shared (.so)</td>
<td align="center">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Apple<br>(iOS, macOS, iPadOS, tvOS, visionOS)</td>
<td align="center">shared (.dylib)</td>
<td align="center">shared (.dylib)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center">shared (.so)</td>
<td align="center">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Web</td>
<td align="center">WebAssembly (.wasm), JavaScript (.js) and shared (.so) (if dynamically linked)</td>
<td align="center">WebAssembly side modules (.so) (when dynamically linked) or linked into the main module (when statically linked)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Windows</td>
<td align="center">shared (.dll) with import libraries (.dll.a and .lib)</td>
<td align="center">shared (.dll) with import libraries</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
</tbody>
</table>

<br/>

The following table shows how these libraries are linked.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">External Libraries On The Host</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center">Dynamically linked to FFmpeg</td>
<td align="center">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Apple<br>(iOS, macOS, iPadOS, tvOS, visionOS)</td>
<td align="center">Dynamically linked to FFmpeg</td>
<td align="center">Dynamically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center" rowspan="2">Linux</td>
<td align="center" rowspan="2">Dynamically linked to FFmpeg</td>
<td align="center">Statically linked to External Libraries</td>
<td align="center" rowspan="2">Statically linked to Supplementary Libraries</td>
<td align="center" rowspan="2">-</td>
<td align="center" rowspan="2">-</td>
</tr>
<tr>
<td align="center">Dynamically linked to External Libraries on the Host</td>
</tr>
<tr>
<td align="center">Web</td>
<td align="center">Dynamically linked to FFmpeg side modules by default; statically linked with <code>--static</code></td>
<td align="center">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Windows</td>
<td align="center">Dynamically linked to FFmpeg DLLs</td>
<td align="center">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
</tbody>
</table>

<br>

The following table shows the library files included in `FFmpegKitNext` bundles.

On `Linux`, some libraries are statically linked into `FFmpeg`, while others are dynamically linked from the host system. Therefore, they are also not included in `FFmpegKitNext` bundles.

On `Windows`, enabled external and supplementary libraries are linked statically into the generated DLLs. The bundle includes `FFmpegKitNext` and `FFmpeg` DLLs plus import libraries and discovery metadata.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Apple<br>(iOS, macOS, iPadOS, tvOS, visionOS)</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Web</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center">Windows</td>
<td align="center">x</td>
<td align="center">x</td>
<td align="center">-</td>
<td align="center">-</td>
</tr>
</tbody>
</table>
