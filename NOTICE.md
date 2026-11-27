# Notice

This repository contains firmware images extracted from a Meizu 22 (M2582)
device, plus two files from the linux-firmware project. They are provided so
the hardware can be used with a mainline kernel; **no license is granted by
this project** beyond what the rights holders and applicable law allow.

## Qualcomm / Meizu firmware

`gpu-fw/`, `video-fw/`, `touch-fw/`, `adsp-fw/`, `bt-fw/` and the WiFi files
`amss20.bin`, `phy_ucode20.elf` and `bdwlan_m2582.elf` are proprietary
firmware of Qualcomm Technologies, Inc., its subsidiaries and/or Meizu.
They are the blobs the device itself ships, extracted from the owner's own
partition images. Do not redistribute them unless the rights holder allows
it.

## Qualcomm Atheros notice

`wifi-fw/Notice.txt` is the notice file that accompanies the Qualcomm
Atheros software components. It is kept unmodified because its terms require
it to travel with those components.

## linux-firmware

`wifi-fw/board-2.bin` (ath12k WCN7850) and `wifi-fw/regdb.bin` (wireless
regulatory database) come from the linux-firmware project and are covered by
the licenses recorded in that project's `WHENCE` file.

## No warranty

The files are provided as-is, without warranty of any kind. Flashing
firmware can damage a device; you are responsible for the device you modify.
