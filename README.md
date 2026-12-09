# OpenUI

An AOSP 16 ROM for the **Xiaomi Mi Note 10 / Mi Note 10 Pro** (codename **tucana**, Snapdragon 730G, sm6150).
Its design takes inspiration from One UI, without any Samsung resources.

- **System:** CLO LA.QSSI.16.0 (`LA.QSSI.16.0.r1-18700-qssi.0`).
- **Device tree and open HALs:** written for tucana from the last LA.UM release of sm6150, adapted to Android 16.
- **Kernel:** the last CLO msm-4.14 tag for sm6150, plus Xiaomi's changes for tucana and its sm6150 siblings, plus
  OpenUI's fixes and backports.
- **Proprietary blobs:** camera, ADSP, modem and firmware, taken from stock MIUI.

**Status:** in development, for testers only. There are no release builds yet.

## Getting the source

```bash
mkdir openui && cd openui
repo init -u https://github.com/OpenUI-CLO/manifest -b openui/a16
repo sync -c -j8 --no-tags
```

The proprietary blobs (`vendor/xiaomi/tucana`) live in a **private** repository and are left out of a plain sync.

- **With access to it:**

  ```bash
  repo init -u https://github.com/OpenUI-CLO/manifest -b openui/a16 -g default,blobs
  repo sync -c -j8 --no-tags
  ```

- **Without access:** extract the blobs yourself from stock MIUI **V13.0.2.0.RFDMIXM** (global, Android 11). Unpack the
  fastboot ROM, extract its `vendor` image to a directory, then run:

  ```bash
  python3 -I device/xiaomi/tucana/extract-files.py <dir that contains vendor/>
  ```

  It writes `vendor/xiaomi/tucana` from `device/xiaomi/tucana/proprietary-files.txt`. That directory also needs
  `prebuilt/dtbo.img`: the stock `dtbo.img` with its AVB footer removed (`avbtool erase_footer --image dtbo.img`).

## Building

The tree is large: plan on several hundred GB of disk for the source and `out/`. 32 GB of RAM is enough with `-j10`
(use `-j8` if Soong runs out of memory). Use Ubuntu 24.04, natively or under WSL2 with the tree on ext4.

```bash
source build/envsetup.sh
lunch openui_tucana-bp2a-userdebug
m -j10
```

`device/xiaomi/tucana/vendorsetup.sh` sets the environment this CLO tree needs (`ALLOW_MISSING_DEPENDENCIES`), and
`device/qcom/common` sets the Snapdragon LLVM configs. Nothing has to be exported by hand.

## Layout

- `openui.xml` lists the OpenUI repositories. Each GitHub repository is named after its path, `android_<path with _>`,
  on branch `openui/a16` (the kernel uses `openui/main`). The file also removes the CLO projects that OpenUI replaces.
- `LA.QSSI.16.0.r1-18700-qssi.0.xml` is CLO's manifest, unchanged. Its projects come from git.codelinaro.org.
- `default.xml` includes both.

## License

The manifest files are under the Apache License 2.0. Each project keeps its own license: AOSP and CLO code is
Apache 2.0 or BSD, and the kernel is GPL-2.0.
