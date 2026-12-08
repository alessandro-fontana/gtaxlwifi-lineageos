# LineageOS 24.0 for the Galaxy Tab A 10.1 (2016) Wi-Fi (SM-T580)

An unofficial LineageOS 24.0 port for the Samsung SM-T580 (`gtaxlwifi`,
Exynos 7870), on a mainline Linux kernel (7.3) with a series of patches
for this board.

<p align="center">
  <img src="docs/images/home.png" alt="Home screen" height="420">
  <img src="docs/images/about.png" alt="Settings, About tablet" height="420">
</p>

- **Install**: [`docs/INSTALL.md`](docs/INSTALL.md)
- **Build**: [`docs/SETUP.md`](docs/SETUP.md)

| repository | what |
|---|---|
| [android_device_samsung_gtaxlwifi](https://github.com/alessandro-fontana/android_device_samsung_gtaxlwifi) | the device tree |
| [linux-exynos7870](https://github.com/alessandro-fontana/linux-exynos7870) | the kernel: Linux 7.3 and this board's commits |
| [android_external_gtaxl-loader](https://github.com/alessandro-fontana/android_external_gtaxl-loader) | the loader S-BOOT starts, which starts Linux |
| [android_external_libcamera](https://github.com/alessandro-fontana/android_external_libcamera) | the cameras: TI's libcamera for Android and this device's commits |
| this repository | changes to other projects (`patches/`), release tools (`tools/`), instructions, releases |

One branch per LineageOS release, as in LineageOS's own repositories:
`lineage-24.0` builds with a `lineage-24.0` tree; `lineage-23.2` stays as
it was.

## AI assistance

This port was developed with the help of an LLM coding assistant. Every
commit made with it carries the trailer `Assisted-by: LLM`, as the
LineageOS [AI coding assistants guidelines](https://github.com/LineageOS/charter/blob/main/ai-coding-assistants.md)
require; the code was built and tested on the author's own SM-T580, and
the author is responsible for it.

## What works

Display, touchscreen and the capacitive keys; GPU (Panfrost); Wi-Fi,
hotspot and Wi-Fi Direct; Bluetooth; GPS; audio (speaker, wired
headphones and headsets, Bluetooth) and the internal microphone; both
cameras, photos and video; hardware video decoding and encoding (H.264,
HEVC, VP8, MPEG-4, H.263); DRM-protected streaming (Widevine L3);
accelerometer, light sensor and the magnetic cover; microSD, also as
adoptable storage; USB (MTP, adb, tethering); charging, also with the
tablet off; file-based encryption; SELinux enforcing; updates through
LineageOS Recovery.

## Differences from the stock firmware

- **Partition table**: the Android partitions are made in the space of the
  factory `SYSTEM` and at the start of `USERDATA`, once, by
  `gtaxlwifi-repartition.zip` (see INSTALL.md); the Samsung partitions with
  the EFS and the bootloaders are not touched, and
  `gtaxlwifi-revert-to-factory.zip` brings the factory table back.

## Licensing

The kernel and the loader are GPL-2.0. Everything else is Apache-2.0
unless a file says otherwise. Proprietary files are not in these
repositories: the device tree's `extract-files.py` fetches them, see
SETUP.md.
