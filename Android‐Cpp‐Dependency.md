As explained in the [Official Android C++ Library Support Guide](https://developer.android.com/ndk/guides/cpp-support#libc), `libc++` is not a system library and must be included in your apk if you use it.

`FFmpegKit` supports twelve external libraries which depend on `libc++`. These libraries are `chromaprint`, `libilbc`, `libjxl`, `libsvtav1`, `openh264`, `rubberband`, `snappy`, `srt`, `tesseract`, `vvenc`, `x265` and `zimg`.

If at least one of these twelve libraries is enabled while building `FFmpegKit`, then `libc++_shared.so` library is added into the `ffmpeg-kit-next.aar` archive created.