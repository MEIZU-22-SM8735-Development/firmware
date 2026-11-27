# M2582 firmware

Firmware required to build and boot mainline Linux on the **Meizu 22**
(M2582, Qualcomm SM8735 "tuna"). This repository is not the kernel and not
the build tooling; those live in the sibling repositories of this
organization.

## Contents

| Path | Contents | Origin |
|---|---|---|
| `gpu-fw/` | Adreno 825 firmware: SQE/AQE microcode, GMU and ZAP | `vendor.img:/firmware/` |
| `gpu-fw/alternates/` | other GMU builds from the same vendor image, unused by this tree | same |
| `video-fw/vpu30_2v.mbn` | Iris3 / VPU33 (2-pipe) video firmware | `vendor.img:/firmware/vpu30_2v.mbn` |
| `wifi-fw/` | ath12k WCN7850 AMSS, PHY ucode, board data; Qualcomm Atheros `Notice.txt` | `modem.img:/image/kiwi/`; `board-2.bin`/`regdb.bin` from linux-firmware |
| `bt-fw/` | QCA Bluetooth rampatch and per-board NVM files | `bluetooth.img:/image/` |
| `touch-fw/firmware.img` | Synaptics TCM touch firmware | `vendor.img:/firmware/synaptics/` |
| `adsp-fw/` | ADSP firmware and jsn tables (pushed to the root filesystem, not embedded in the boot image) | device dump |
| `manifest.json` | size and sha256 of every file, plus the tested build | generated |

Tested with kernel build `1128-0004`.

`gpu-fw/gen80000_zap.mbn` is the build shipped in Flyme 12.7 (the 12.0.7 build
also boots). Note that mainline does not enable the zap shader on this
platform - the log says `Zap shader not enabled - using SECVID_TRUST_CNTL
instead` - so the file is currently inert.

## Using it

```sh
git clone https://github.com/MEIZU-22-SM8735-Development/firmware
python3 tools/meizu22/prepare_artifacts.py --from-repo ../firmware
```

The tool verifies every file against `manifest.json` and copies it into
`artifacts/meizu22/`, from where the build embeds what early boot needs
(GPU, video, WiFi, Bluetooth, touch) and leaves the rest for the root
filesystem. Extracting from your own factory images is still supported
(`prepare_artifacts.py --images <factory-image-dir>`).

## Why firmware is not in the kernel tree

Vendor-signed firmware is not part of Linux and must not be committed to the
kernel repository. A separate repository keeps the kernel tree reviewable and
lets the build tooling pin an exact firmware version per build.

## Licensing

These blobs belong to their respective owners and are **not** licensed for
redistribution by this project; see [NOTICE.md](NOTICE.md). `wifi-fw/`
contains Qualcomm Atheros' own `Notice.txt` because its terms require keeping
it with the components. If you are a rights holder and want a file removed,
please open an issue.
