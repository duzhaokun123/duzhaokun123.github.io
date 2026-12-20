---
title: 修复 Lenovo 83VK Linux HDR 显示
date: 2026-12-20T22:27:32+08:00
excerpt: 修复 edid
description: 修复 edid
tags:
 - Linux
---

Lenovo 83VK (Legion Y7000X IAX11 / 2026) 的内置显示器在 Linux 下不支持 HDR 但 Windows 下支持

因为它 edid 居然没有 `HDR Static Metadata` 而不是[在 `DisplayID Extension Block` 里](https://wiki.archlinux.org/title/HDR#HDR_option_missing_although_the_display_supports_it)

那 Windows 为什么能支持 HDR 暂且蒙在鼓里 可能它根本不看 edid 因为另一个 edid 里有 `HDR Static Metadata` 的 IPS 屏幕 Windows 觉得它不支持 HDR

其实如果用 `xe` 的话它还会抱怨没有 `HDR Static Metadata` 不能调整 HDR 背光

```log
[REDACTED] kernel: xe 0000:00:02.0: [drm] [CONNECTOR:513:eDP-1] Panel is missing HDR static metadata. Possible support for Intel HDR backlight interface is not used. If your backlight controls don't work try booting with i915.enable_dpcd_backlight=3.
```

<details>
<summary>可能会有人想看的原始 edid</summary>

```edid
edid-decode (hex):

00 ff ff ff ff ff ff 00 14 8f 15 34 00 00 00 00
19 23 01 04 b5 21 14 78 03 d0 45 ae 51 3c bc 23
0b 50 54 00 00 00 01 01 01 01 01 01 01 01 01 01
01 01 01 01 01 01 00 00 00 10 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 fd 0c 30 a5 2e
2f 52 01 0a 20 20 20 20 20 20 00 00 00 fe 00 45
44 4f 20 53 48 0a 20 20 20 20 20 20 00 00 00 fc
00 45 46 32 35 51 42 41 36 33 2e 45 0a 20 02 f9

70 20 79 02 00 20 00 17 38 ec 11 15 34 00 00 00
00 19 19 0b 45 46 32 35 51 42 41 36 33 2e 45 21
00 1d d5 0c 05 08 00 0a 40 06 00 ee 2a 51 be e3
bb 35 02 0b 02 45 54 ee 5f 4c 64 92 09 23 78 26
00 09 04 00 00 00 00 00 40 00 00 22 00 28 b2 7d
0c 85 ff 09 9f 00 07 00 1f 00 3f 06 df 00 c3 80
07 00 b2 7d 0c 05 ff 09 9f 00 07 00 1f 00 3f 06
57 0d 3b 8d 07 00 00 00 00 00 00 00 00 00 43 90

70 20 79 00 00 2b 00 0c 27 00 3c a4 00 00 27 00
30 3b 00 00 2e 00 06 00 44 ee 5f 53 64 81 00 15
74 1a 00 00 03 03 30 a5 00 a0 8f 01 6b 02 a5 00
00 00 00 8d 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 4d 90

----------------

Block 0, Base EDID:
  EDID Structure Version & Revision: 1.4
  Vendor & Product Identification:
    Manufacturer: EDO
    Model: 13333
    Made in: week 25 of 2025
  Basic Display Parameters & Features:
    Digital display
    Bits per primary color channel: 10
    DisplayPort interface
    Maximum image size: 33 cm x 20 cm
    Gamma: 2.20
    Supported color formats: RGB 4:4:4
    First detailed timing includes the native pixel format and preferred refresh rate
    Display supports continuous frequencies
  Color Characteristics:
    Red  : 0.6826, 0.3173
    Green: 0.2343, 0.7343
    Blue : 0.1376, 0.0429
    White: 0.3134, 0.3291
  Established Timings I & II: none
  Standard Timings: none
  Detailed Timing Descriptors:
    Dummy Descriptor:
    Display Range Limits:
      Monitor ranges (Range Limits Only): 48-165 Hz V, 301-302 kHz H, max dotclock 820 MHz
    Alphanumeric Data String: 'EDO SH'
    Display Product Name: 'EF25QBA63.E'
  Extension blocks: 2
Checksum: 0xf9

----------------

Block 1, DisplayID Extension Block:
  Version: 2.0
  Extension Count: 0
  Display Product Primary Use Case: None of the listed primary use cases; generic display
  Product Identification Data Block (0x20), OUI 38-EC-11:
    Product Code: 13333
    Year of Manufacture: 2025, Week 25
    Product ID: EF25QBA63.E
  Display Parameters Data Block (0x21):
    Image size: 328.5 mm x 205.3 mm
    Display native pixel format: 2560x1600
    Scan Orientation: Left to Right, Top to Bottom
    Luminance Information: Minimum guaranteed value
    Color Information: CIE 1931
    Audio Speaker Information: integrated
    Native Color Chromaticity:
      Primary #1:  (0.683105, 0.316895)
      Primary #2:  (0.233887, 0.733887)
      Primary #3:  (0.137939, 0.042969)
      White Point: (0.312988, 0.329102)
    Native Maximum Luminance (Full Coverage): 507.500000 cd/m^2
    Native Maximum Luminance (10% Rectangular Coverage): 1100.000000 cd/m^2
    Native Minimum Luminance: 0.000170 cd/m^2
    Native Color Depth: 12 bpc
    Display Device Technology: Organic LED
    Native Gamma EOTF: 2.20
  Display Interface Features Data Block:
    Supported bpc for RGB encoding: 10
    Supported color space and EOTF standard combination 1: BT.2020/SMPTE ST 2084
  Video Timing Modes Type 7 - Detailed Timings Data Block:
    DTD:  2560x1600  164.999960 Hz  16:10   300.960 kHz    818.611000 MHz (aspect 16:10, no 3D stereo, preferred)
               Hfront    8 Hsync  32 Hback  120 Hpol N
               Vfront  196 Vsync   8 Vback   20 Vpol P
    DTD:  2560x1600   59.999985 Hz  16:10   300.960 kHz    818.611000 MHz (aspect 16:10, no 3D stereo)
               Hfront    8 Hsync  32 Hback  120 Hpol N
               Vfront 3388 Vsync   8 Vback   20 Vpol P
  Checksum: 0x43
Checksum: 0x90

----------------

Block 2, DisplayID Extension Block:
  Version: 2.0
  Extension Count: 0
  Adaptive Sync Data Block:
    Descriptor #1:
      Native Panel Range
      Fixed Average V-Total and Adaptive V-Total
      Supports Seamless Transition
      'Max Single Frame Duration Increase' field value without jitter impact
      'Max Single Frame Duration Decrease' field value without jitter impact
      Max Duration Increase: 0.00 ms
      Max Duration Decrease: 0.00 ms
      Min Refresh Rate: 60 Hz
      Max Refresh Rate: 165 Hz
    Descriptor #2:
      Native Panel Range
      Fixed Average V-Total and Adaptive V-Total
      Supports Seamless Transition
      'Max Single Frame Duration Increase' field value without jitter impact
      'Max Single Frame Duration Decrease' field value without jitter impact
      Max Duration Increase: 0.00 ms
      Max Duration Decrease: 0.00 ms
      Min Refresh Rate: 48 Hz
      Max Refresh Rate: 60 Hz
  Brightness Luminance Range Data Block:
    Minimum SDR Luminance (Full Coverage): 4.000000 cd/m^2
    Maximum Suggested SDR Luminance (Full Coverage): 507.500000 cd/m^2
    Maximum Boost SDR Luminance: 507.500000 cd/m^2
  CTA-861 DisplayID Data Block:
  Vendor-Specific Data Block (AMD), OUI 00-00-1A:
    Version: 3
    Feature Caps: 0x03
    Minimum Refresh Rate: 48 Hz
    Maximum Refresh Rate: 165 Hz
    Flags 1.x: 0x00
    Flags 2.x: 0xa0
    Maximum luminance: 143 (1107.128 cd/m^2)
    Minimum luminance: 1 (0.000 cd/m^2)
    Unknown: 0x6b 0x02
  Checksum: 0x4d
Checksum: 0x90
```

</details>

所以 [hdr-edid-fix](https://github.com/Boogie61/hdr-edid-fix) 这种只是给 `HDR Static Metadata` 换个位置应付 `libdisplay-info` 没有[更新到 `4.0`](https://gitlab.freedesktop.org/emersion/libdisplay-info/-/releases/0.4.0) 的东西不能工作

得自己编造一个 `HDR Static Metadata` 放在 `CTA-861 DisplayID Data Block` 里

大概对着[类似的面板](https://github.com/linuxhw/EDID/blob/master/Digital/EDO/EDO4245/311ACBE4750D)抄一下也不是可能是

```edid
Block 3, CTA-861 Extension Block:
  Revision: 3
  Native detailed modes: 0
  Colorimetry Data Block:
    BT2020RGB
  HDR Static Metadata Data Block:
    Electro optical transfer functions:
      Traditional gamma - SDR luminance range
      SMPTE ST2084
    Supported static metadata descriptors:
      Static metadata type 1
    Desired content max luminance: 143 (1107.128 cd/m^2)
    Desired content max frame-average luminance: 107 (507.620 cd/m^2)
    Desired content min luminance: 1 (0.000 cd/m^2)
Checksum: 0x97  Unused space in Extension Block: 112 bytes
```

稍微注意一下会发现亮度信息可以从其他块里获取 而且看起来很有道理

然后改完替换硬件读取的 edid 然后它就好了 可以亮瞎眼了 背光(亮度调节)也好了

也可能再写回 EEPROM ~~然后炸毁显示器~~
