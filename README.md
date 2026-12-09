# OpenUI

An AOSP 16 ROM for the **Xiaomi Mi Note 10 / Mi Note 10 Pro** (codename **tucana**, Snapdragon 730G, sm6150).
Its design takes inspiration from One UI, without any Samsung resources.

- **System:** CLO LA.QSSI.16.0 (`LA.QSSI.16.0.r1-18700-qssi.0`).
- **Device tree and open HALs:** written for tucana from the last LA.UM release of sm6150, adapted to Android 16.
- **Kernel:** the last CLO msm-4.14 tag for sm6150, plus Xiaomi's changes for tucana and its sm6150 siblings, plus
  OpenUI's fixes and backports.
- **Proprietary blobs:** camera, ADSP, modem and firmware, taken from stock MIUI.

**Status:** in development, for testers only. There are no release builds yet.

## Requirements

Measured on the machine OpenUI is developed on (Ryzen 5 2600, 6 cores / 12 threads, Ubuntu 24.04 under WSL2).

| | Minimum | Recommended |
|---|---|---|
| OS | 64-bit Linux; Ubuntu 24.04 LTS is the tested one | Ubuntu 24.04 LTS, native or WSL2 |
| CPU | 4 cores / 8 threads | 8 cores / 16 threads or more |
| RAM | 32 GB plus 32 GB of swap (zram helps a lot) | 64 GB |
| Disk | 300 GB free on an SSD | 500 GB on an NVMe SSD |
| Download | about 30 GB with `--depth=1` | |

- **Memory:** Soong's analysis is the peak. `soong_build` took 37 GiB here: 32 GB of RAM works only with that much
  swap, and runs faster with zram. With less memory, build with fewer jobs (`m -j8` or lower).
- **Disk:** about 100 GB of source with `--depth=1` (29 GB of it in `.repo`), and `out/` grows to 150 GB.
  `ccache` is optional and takes its own space (50 to 120 GB).
- **Time:** a full userdebug build took about 2.5 hours on the machine above, with `m -j10` and a partly warm ccache.
  Later builds that only touch the device tree take minutes.
- **WSL2:** keep the tree on the distro's ext4 disk, never under `/mnt/c`. Give the distro enough memory and swap
  in `%USERPROFILE%\.wslconfig`, e.g. `memory=22GB` and `swap=48GB` on a 32 GB machine.

### Packages (Ubuntu 24.04)

```bash
sudo apt install git git-lfs gnupg flex bison build-essential zip unzip curl zlib1g-dev libc6-dev-i386 \
  x11proto-dev libx11-dev lib32z1-dev libgl-dev libxml2-utils xsltproc fontconfig python-is-python3 rsync ccache \
  bc libssl-dev libelf-dev cpio kmod lz4 libncurses-dev \
  device-tree-compiler brotli android-sdk-libsparse-utils erofs-utils e2fsprogs 7zip
```

- The JDK, clang and the kernel's toolchain come from the prebuilts in the tree; do not install them.
- The last group (`device-tree-compiler` and after) is only needed to extract the blobs yourself.
- Ubuntu's `repo` package is too old. Install the launcher from Google:

  ```bash
  mkdir -p ~/.local/bin
  curl -o ~/.local/bin/repo https://storage.googleapis.com/git-repo-downloads/repo
  chmod a+x ~/.local/bin/repo
  ```

  Make sure `~/.local/bin` is on your `PATH`.

## Getting the source

```bash
mkdir openui && cd openui
repo init -u https://github.com/OpenUI-CLO/manifest -b openui/a16 --depth=1 --git-lfs
repo sync -c -j8 --no-tags --no-clone-bundle
```

- `--depth=1` fetches only the pinned commits, as CLO's own trees do. Drop it for the full history: several times the
  download and disk.
- `--git-lfs` sets up Git LFS in every project. `packages/modules/Connectivity` keeps some files over 100 MB from
  upstream's history in LFS. The current tree does not use them, so the build does not need LFS, but older commits
  only check out correctly with it. A manifest cannot turn LFS on: it is an option of `repo init`.

The proprietary blobs (`vendor/xiaomi/tucana`) live in a **private** repository and are left out of a plain sync.

- **With access to it:** add `-g default,blobs` to `repo init`, then sync again.
- **Without access:** extract the blobs yourself from stock MIUI **V13.0.2.0.RFDMIXM** (global, Android 11). Unpack the
  fastboot ROM, extract its `vendor` image to a directory, then run:

  ```bash
  python3 -I device/xiaomi/tucana/extract-files.py <dir that contains vendor/>
  ```

  It writes `vendor/xiaomi/tucana` from `device/xiaomi/tucana/proprietary-files.txt`. That directory also needs
  `prebuilt/dtbo.img`: the stock `dtbo.img` with its AVB footer removed (`avbtool erase_footer --image dtbo.img`).

## Building

```bash
source build/envsetup.sh
lunch openui_tucana-bp2a-userdebug
m -j10
```

- Use `-j8` or lower if Soong runs out of memory.
- `device/xiaomi/tucana/vendorsetup.sh` sets the environment this CLO tree needs (`ALLOW_MISSING_DEPENDENCIES`), and
  `device/qcom/common` sets the Snapdragon LLVM configs. Nothing has to be exported by hand.
- For ccache: `export USE_CCACHE=1 CCACHE_EXEC=/usr/bin/ccache`, and `ccache -M 100G` once.

## Layout

- `openui.xml` lists the OpenUI repositories. Each GitHub repository is named after its path, `android_<path with _>`,
  on branch `openui/a16` (the kernel uses `openui/main`). The file also removes the CLO projects that OpenUI replaces.
- `LA.QSSI.16.0.r1-18700-qssi.0.xml` is CLO's manifest, unchanged. Its projects come from git.codelinaro.org.
- `default.xml` includes both.

## License

The manifest files are under the Apache License 2.0. Each project keeps its own license: AOSP and CLO code is
Apache 2.0 or BSD, and the kernel is GPL-2.0.
