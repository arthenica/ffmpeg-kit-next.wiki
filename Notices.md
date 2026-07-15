This page lists license names and primary/root copyright notices for the external packages that can be built by `FFmpegKitNext` build scripts. Some packages include additional file-level or bundled third-party notices; the license and notice files in each source package are authoritative.

## FFmpegKitNext

`FFmpegKitNext` library and build scripts are licensed under the `LGPL v3.0-or-later`.

Primary copyright notices in the `FFmpegKitNext` source tree include the following.

```text
Copyright (c) 2018-2022, 2026 Taner Sener
Copyright (c) 2023-2024 ARTHENICA LTD
```


## FFmpeg

`FFmpeg` libraries built by `FFmpegKitNext` are licensed under `LGPL v2.1-or-later` by default. However, if the `--enable-gpl` flag is used during compilation, `GPL` licensed parts of `FFmpeg` are enabled and `FFmpeg` becomes subject to `GPL v2.0-or-later`.

`FFmpegKitNext` enables FFmpeg's `--enable-version3` option during builds. Packaged FFmpeg binaries are therefore subject to `LGPL v3.0-or-later` by default, or `GPL v3.0-or-later` when GPL components are enabled.

`FFmpeg` has many file-level copyright notices. Primary notices in the `ffmpeg`, `ffprobe`, and shared tool sources include the following.

```text
Copyright (c) The FFmpeg developers
Copyright (c) 2000-2003 Fabrice Bellard
Copyright (c) 2007-2010 Stefano Sabatini
```

FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.


## Build Support

### GNU config

`config` is build support, not a linked runtime library. It is licensed under `GPL v3.0-or-later WITH Autoconf-exception-3.0`.

Copyright notice:

```text
Copyright 1992-2021 Free Software Foundation, Inc.
```


## External Libraries

### Chromaprint

`chromaprint` is licensed under `LGPL v2.1` overall. Chromaprint's own source is licensed under the `MIT License`; bundled FFmpeg-derived code makes the package `LGPL v2.1` overall.

Copyright notice:

```text
Copyright (C) 2010-2016 Lukas Lalinsky
```

`FFmpegKitNext` builds `chromaprint` with `KISS FFT` as the external FFT library. `KISS FFT` is licensed under the `BSD-3-Clause License`.

KISS FFT copyright notice:

```text
Copyright (c) 2003-2010 Mark Borgerding
```


### cpu_features

`cpu_features` is licensed under the `Apache License v2.0`. Files under the `ndk_compat` folder are licensed under the `BSD-2-Clause License`.

Primary copyright notices include:

```text
Copyright 2017 Google LLC
Copyright 2018 IBM.
Copyright 2020 Intel Corporation
Copyright (C) 2010 The Android Open Source Project
```


### dav1d

`dav1d` is licensed under the `BSD-2-Clause License`.

Copyright notice:

```text
Copyright © 2018-2025, VideoLAN and dav1d authors
```


### Expat

`expat` is licensed under the `MIT License`.

Copyright notices:

```text
Copyright (c) 1998-2000 Thai Open Source Software Center Ltd and Clark Cooper
Copyright (c) 2001-2026 Expat maintainers
```


### fontconfig

`fontconfig` is licensed under an `MIT-style License`. The package also includes Unicode data under Unicode terms.

The root license file lists notices for Keith Packard, Patrick Lam, Dwayne Bailey and Translate.org.za, Roozbeh Pournader, Red Hat, Inc., Danilo Šegan, Google, Inc., Unicode, Inc., Chris Wilson, Juliusz Chroboczek, and other file-level contributors.


### FreeType

`freetype` is licensed under the `FreeType License` or `GPL v2.0-or-later`.

Copyright notice:

```text
Copyright 1996-2002, 2006 by David Turner, Robert Wilhelm, and Werner Lemberg
```

The FreeType license also recommends using the following attribution with the year that matches the FreeType source used in the bundle.

```text
Portions of this software are copyright © <year> The FreeType Project (https://freetype.org). All rights reserved.
```


### FriBidi

`fribidi` is licensed under `LGPL v2.1-or-later`.

Primary copyright notices:

```text
Copyright (C) 2004 Sharif FarsiWeb, Inc.
Copyright (C) 2001, 2002, 2004, 2005 Behdad Esfahbod
Copyright (C) 1999, 2000, 2017, 2018, 2019 Dov Grobgeld
```


### giflib

`giflib` is licensed under the `MIT License`.

Copyright notice:

```text
The GIFLIB distribution is Copyright (c) 1997 Eric S. Raymond
```


### GMP

`gmp` is licensed under `LGPL v3.0-or-later` or `GPL v2.0-or-later`.

Primary copyright notice:

```text
Copyright 1991, 1996, 1999, 2000, 2007 Free Software Foundation, Inc.
```


### GnuTLS

`gnutls` is licensed under `LGPL v2.1-or-later` for the core library. Bundled applications and `gnutls-openssl` are licensed under `GPL v3.0`.

The source package carries many file-level notices. Primary notices include the Free Software Foundation, Inc., Red Hat, Inc., Nikos Mavrogiannopoulos, Daiki Ueno, Simon Josefsson, and other contributors named in individual files.


### HarfBuzz

`harfbuzz` is licensed under the `Old MIT License`.

The root license file lists copyright notices for Google, Inc.; Ebrahim Byagowi; Facebook, Inc.; Mozilla Foundation; Codethink Limited; Nokia Corporation; Keith Stribley; Martin Hosken and SIL International; Chris Wilson; Behdad Esfahbod; Red Hat, Inc.; David Turner and Werner Lemberg; Igalia S.L.; Matthias Clasen; Khaled Hosny; Adobe, Inc.; and Alexei Podtelezhnikov.


### libjpeg-turbo

`jpeg` builds `libjpeg-turbo`. It is licensed under the `IJG License`, `BSD-3-Clause License`, and `zlib License`.

Primary copyright notices:

```text
Copyright (C) 2009-2026 D. R. Commander. All Rights Reserved.
Copyright (C) 2015 Viktor Szathmáry. All Rights Reserved.
```


### Kvazaar

`kvazaar` is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2021, Tampere University, ITU/ISO/IEC, project contributors
```


### LAME

`lame` is licensed under `LGPL v2.0-or-later`.

Primary copyright notices:

```text
Copyright (c) 1999-2000 Mark Taylor
Copyright (c) 2000-2005 Takehiro Tominaga
Copyright (c) 2000-2017 Robert Hegemann
Copyright (c) 2000-2005 Gabriel Bouvigne
Copyright (c) 2000-2004 Alexander Leidinger
```


### Leptonica

`leptonica` is licensed under the `BSD-2-Clause License`.

Copyright notice:

```text
Copyright (C) 2001-2020 Leptonica. All rights reserved.
```


### libaom

`libaom` is licensed under the `BSD-2-Clause License`.

Copyright notice:

```text
Copyright (c) 2016, Alliance for Open Media. All rights reserved.
```


### SVT-AV1

`libsvtav1` builds `SVT-AV1`. It is licensed under the `BSD-3-Clause-Clear License`.

Copyright notice:

```text
Copyright (c) 2021, Alliance for Open Media
```


### libass

`libass` is licensed under the `ISC License`.

Copyright notice:

```text
Copyright (C) 2006-2016 libass contributors
```


### GNU libiconv

`libiconv` is licensed under `LGPL v2.1-or-later` for the library. Associated command-line utilities may use `GPL` terms.

Primary copyright notice:

```text
Copyright (C) 1999-2008, 2011, 2016, 2018, 2020, 2022 Free Software Foundation, Inc.
```


### libilbc

`libilbc` is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2013, The WebRTC project authors. All rights reserved.
```


### JPEG XL

`libjxl` builds `JPEG XL`. It is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) the JPEG XL Project Authors.
```


### liblc3

`liblc3` is licensed under the `Apache License v2.0`.

Primary copyright notices:

```text
Copyright 2022 Google LLC
Copyright © 2022 Intel Corporation
```


### libogg

`libogg` is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2002, Xiph.org Foundation
```


### libpng

`libpng` is licensed under the `libpng License version 2`.

Primary copyright notices:

```text
Copyright (c) 1995-2026 The PNG Reference Library Authors.
Copyright (c) 2018-2026 Cosmin Truta.
Copyright (c) 2000-2002, 2004, 2006-2018 Glenn Randers-Pehrson.
Copyright (c) 1996-1997 Andreas Dilger.
Copyright (c) 1995-1996 Guy Eric Schalnat, Group 42, Inc.
```


### libsamplerate

`libsamplerate` is licensed under the `BSD-2-Clause License`.

Copyright notice:

```text
Copyright (c) 2012-2016, Erik de Castro Lopo <erikd@mega-nerd.com>
```


### libsndfile

`libsndfile` is licensed under `LGPL v2.1-or-later`.

The source package carries multiple file-level notices. Primary notices include Erik de Castro Lopo, Arthur Taylor, Xiph.org Foundation, Apple Inc., Jutta Degener, Carsten Bormann, and other contributors named in individual files.


### Theora

`libtheora` builds `Theora`. It is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (C) 2002-2009 Xiph.org Foundation
```


### libuuid

`libuuid` is licensed under the `BSD-3-Clause License`. The upstream license file describes this as the `Modified BSD License`.

Primary copyright notice:

```text
Copyright (C) 1996, 1997, 1998, 1999 Theodore Ts'o.
```


### vid.stab

`libvidstab` builds `vid.stab`. It is licensed under `GPL v2.0-or-later`.

Primary copyright notices:

```text
Copyright (C) Georg Martius
Copyright (C) Alexey Osipov
```


### Vorbis

`libvorbis` builds `Vorbis`. It is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2002-2020 Xiph.org Foundation
```


### libvpx

`libvpx` is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2010, The WebM Project authors. All rights reserved.
```


### libwebp

`libwebp` is licensed under the `BSD-3-Clause License`.

Copyright notice:

```text
Copyright (c) 2010, Google Inc. All rights reserved.
```


### libxml2

`libxml2` is licensed under the `MIT License`.

Copyright notice:

```text
Copyright (C) 1998-2012 Daniel Veillard. All Rights Reserved.
```


### Nettle

`nettle` is licensed under `LGPL v3.0-or-later` or `GPL v2.0-or-later`.

The source package carries many file-level notices. Primary notices include Niels Möller, Torbjörn Granlund, Red Hat, Inc., Daiki Ueno, Simon Josefsson, Dmitry Baryshkov, Exegin Technologies Limited, Owen Kirby, IBM Corporation, and other contributors named in individual files.


### OpenCORE AMR

`opencore-amr` is licensed under the `Apache License v2.0`.

Primary copyright notices include:

```text
Copyright (C) 2009 PacketVideo
Copyright (C) 1998-2010 PacketVideo
Copyright (C) 2009 Martin Storsjo
Copyright (c) ISO/IEC 2003.
```

Additional notices in the source package include Mark Martinec, The Khronos Group Inc., Microsoft Corporation, and other file-level notices.


### OpenH264

`openh264` is licensed under the `BSD-2-Clause License`.

Copyright notice:

```text
Copyright (c) 2013, Cisco Systems
```


### OpenSSL

`openssl` is licensed under the `Apache License v2.0`.

Copyright notices:

```text
Copyright (c) 1998-2026 The OpenSSL Project Authors
Copyright (c) 1995-1998 Eric A. Young, Tim J. Hudson
```


### Opus

`opus` is licensed under the `BSD-3-Clause License`. The license file also references royalty-free patent grants.

Primary copyright notice:

```text
Copyright 2001-2023 Xiph.Org, Skype Limited, Octasic, Jean-Marc Valin, Timothy B. Terriberry, CSIRO, Gregory Maxwell, Mark Borgerding, Erik de Castro Lopo, Mozilla, Amazon
```


### RapidJSON

`rapidjson` is licensed under the `MIT License`.

Copyright notice:

```text
Copyright (C) 2015 THL A29 Limited, a Tencent company, and Milo Yip. All rights reserved.
```

RapidJSON also includes bundled `msinttypes` files under the `BSD License` and `json.org` / `JSON_checker` files under the `JSON License`.

Bundled component notices:

```text
Copyright (c) 2006-2013 Alexander Chemeris
Copyright (c) 2002 JSON.org
```


### Rubber Band Library

`rubberband` is licensed under `GPL v2.0-or-later`. Commercial licensing is available from the upstream project.

Copyright notice:

```text
Copyright 2007-2024 Particular Programs Ltd.
```


### SDL

`sdl` builds `SDL`. It is licensed under the `zlib License`.

Copyright notice:

```text
Copyright (C) 1997-2025 Sam Lantinga <slouken@libsdl.org>
```


### Shine

`shine` is licensed under `LGPL v2.0-or-later`.

The source history identifies Gabriel Bouvigne, Pete Everett, Patrick Roberts, and Lower Mars, LLC as primary project contributors. The source package also contains the GNU Library General Public License notice from the Free Software Foundation, Inc.


### Snappy

`snappy` is licensed under the `BSD-3-Clause License`. Benchmark and test data include separate third-party notices.

Primary copyright notice:

```text
Copyright 2011, Google Inc.
```

Additional benchmark/test-data notices include:

```text
Copyright 2013 Steinar H. Gunderson
```


### SoX Resampler

`soxr` builds the `SoX Resampler` library. It is licensed under `LGPL v2.1-or-later`.

Primary copyright notice:

```text
SoX Resampler Library Copyright (c) 2007-18 robs@users.sourceforge.net
```

Bundled or source-file notices also include Julien Pommier, Takuya OOURA, the University Corporation for Atmospheric Research, and Erik de Castro Lopo.


### Speex

`speex` is licensed under the `BSD-3-Clause License`.

The root license file lists notices for Xiph.org Foundation, Jean-Marc Valin, Analog Devices Inc., Commonwealth Scientific and Industrial Research Organisation, David Rowe, EpicGames, Jutta Degener, and Carsten Bormann.


### SRT

`srt` is licensed under the `MPL v2.0`.

Primary copyright notice:

```text
Copyright (c) 2018 Haivision Systems Inc.
```


### Tesseract OCR

`tesseract` is licensed under the `Apache License v2.0`.

Primary copyright notices include:

```text
Copyright 2006 Google Inc.
Copyright Hewlett-Packard Company, 1988.
Copyright Hewlett-Packard Ltd., 1992-1994.
```


### LibTIFF

`tiff` builds `LibTIFF`. It is licensed under the `libtiff License`, a BSD-like license.

Copyright notices:

```text
Copyright © 1988-1997 Sam Leffler
Copyright © 1991-1997 Silicon Graphics, Inc.
Copyright (c) 1985, 1986 The Regents of the University of California.
```


### TwoLAME

`twolame` is licensed under `LGPL v2.1-or-later`.

Primary copyright notices:

```text
Copyright (C) 2001-2004 Michael Cheng
Copyright (C) 2004-2018 The TwoLAME Project
```


### VisualOn AMR-WB Encoder

`vo-amrwbenc` builds the `VisualOn AMR-WB Encoder`. It is licensed under the `Apache License v2.0`.

Copyright notices:

```text
Copyright 2003-2010 VisualOn, Inc.
Copyright (c) 2005-2008, The Android Open Source Project
```


### VVenC

`vvenc` is licensed under the `BSD-3-Clause-Clear License`.

Copyright notice:

```text
Copyright (c) 2019-2026, Fraunhofer-Gesellschaft zur Förderung der angewandten Forschung e.V. & The VVenC Authors.
```


### x264

`x264` is licensed under `GPL v2.0-or-later`. Commercial licensing is available from the upstream project.

Copyright notice:

```text
Copyright (C) 2003-2025 x264 project
```


### x265

`x265` is licensed under `GPL v2.0-or-later`. Commercial licensing is available from the upstream project.

Primary copyright notice:

```text
Copyright (C) 2013-2020 MulticoreWare, Inc
```


### Xvid

`xvidcore` builds `Xvid`. It is licensed under `GPL v2.0-or-later`.

The source package carries many file-level notices. Primary notices include Peter Ross, Michael Militzer, Xvid Solutions GmbH, Min Chen, Pascal Massimino, Michael Niedermayer, Edouard Gomez, Fabrice Bellard, Michel Lespinasse, Intel Corporation, and other contributors named in individual files.


### zimg

`zimg` is licensed under the `WTFPL v2.0`.

The root license text carries the WTFPL notice:

```text
Copyright (C) 2004 Sam Hocevar <sam@hocevar.net>
```