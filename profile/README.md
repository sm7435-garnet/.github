<div align="center">
  <img src="https://raw.githubusercontent.com/sm7435-garnet/.github/main/profile/assets/banner.svg?v=2" alt="SM7435 Garnet — AOSP Kernel Sources" width="100%" />
</div>

<div align="center">

[![Device](https://img.shields.io/badge/Device-Redmi%20Note%2013%20Pro%205G-ff6900?style=for-the-badge&logo=xiaomi&logoColor=white)](#-about)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%207s%20Gen%202-e1002d?style=for-the-badge&logo=qualcomm&logoColor=white)](#-about)
[![ROM](https://img.shields.io/badge/ROM-Any%20AOSP%20build-1f6feb?style=for-the-badge&logo=android&logoColor=white)](#-about)
[![Branches](https://img.shields.io/badge/Branches-lineage--23.2%20%2F%20lineage--24.0-2ea44f?style=for-the-badge&logo=git&logoColor=white)](#-branches)

</div>

---

## 👋 About

Welcome to **sm7435-garnet** — a collection of kernel sources for the **Xiaomi Redmi Note 13 Pro 5G** (codename **`garnet`**), powered by the **Qualcomm Snapdragon 7s Gen 2** (**SM7435**) platform.

These repositories are meant to be a **shared kernel base for building any AOSP-based ROM** for `garnet` — LineageOS, crDroid, PixelOS, Evolution X or your own custom build. The sources are kept for **future use**; development is not active right now.

> **Status:** 🗃️ Idle / kept for future builds — pull it, pick the branch you need and build.

<div align="center">

| 🧩 Devicetrees | 📦 Kernel Modules | 🌿 Branch Lines |
| :---: | :---: | :---: |
| Device tree sources (DTS/DTSI), bindings & build files | Out-of-tree modules for audio, display, WLAN, touch & more | `lineage-23.2` · `lineage-24.0` |

</div>

## 📦 Repositories

| Repository | What's inside | Language | Branches |
| --- | --- | :---: | :---: |
| **[android_kernel_xiaomi_sm7435-devicetrees](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees)** | Device tree sources, Qualcomm `qcom/` bindings and build Makefiles for SM7435 / `garnet` | `C` · `Makefile` | `lineage-24.0` · `lineage-23.2` |
| **[android_kernel_xiaomi_sm7435-modules](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules)** | Out-of-tree kernel modules under `qcom/opensource` (audio, display, WLAN, touch, etc.) | `C` · `Makefile` | `lineage-24.0` · `lineage-23.2` |

## 🌿 Branches

| Branch | Android / ROM line | Notes |
| :---: | --- | --- |
| **`lineage-24.0`** | **Android 17** (LineageOS 24.0 and compatible AOSP ROMs) | Default branch · most recent work |
| **`lineage-23.2`** | **Android 16 QPR2** (LineageOS 23.2 and compatible AOSP ROMs) | Kept for Android 16 QPR2 based builds |

> Branch availability can differ per repository — run `git branch -r` (or check the branch dropdown on GitHub) after cloning.

## 🧩 How they fit together

```mermaid
flowchart LR
    K["Android Kernel<br/>(SM7435)"] --> D["android_kernel_xiaomi_sm7435-<br/>devicetrees"]
    K --> M["android_kernel_xiaomi_sm7435-<br/>modules"]
    D --> B["garnet boot image<br/>& DTBO"]
    M --> B
    B --> R["Any AOSP-based ROM<br/>for garnet"]
```

## 🚀 Quick start

```bash
# Clone both repositories (use lineage-24.0 or lineage-23.2)
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees.git
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules.git
```

> **Tip:** Replace `lineage-24.0` with `lineage-23.2` when building an Android 16 QPR2 based ROM. Place the repositories inside your ROM's `kernel/xiaomi/sm7435` tree (or the paths your device tree expects) before building the kernel.

## 🛠️ Building

1. Set up your **AOSP-based ROM** build environment (LineageOS, crDroid, PixelOS, etc.) for `garnet`.
2. Sync the source tree, including the kernel repositories above on the branch matching your ROM.
3. Build the kernel / boot image with your ROM's device tree, for example:

```bash
source build/envsetup.sh
breakfast garnet
m bootimage dtboimage
```

> Build targets and paths vary by ROM and device tree — always follow the instructions shipped with the ROM/device tree you are building.

## 🤝 Contributing

Fixes and improvements are welcome whenever you pick this up again:

1. **Fork** the repository you want to change.
2. Create a topic branch: `git checkout -b fix/my-change`.
3. Follow the **Linux kernel coding style** (`scripts/checkpatch.pl`).
4. Commit with a clear message and open a **Pull Request** against the matching branch (`lineage-24.0` or `lineage-23.2`).

Bug reports and testing feedback from real `garnet` devices are just as valuable as code.

## 📜 Credits & License

- Huge thanks to the **LineageOS**, **Qualcomm**, **Xiaomi** and open-source kernel communities, and to all contributors who keep `garnet` alive.
- Kernel sources are provided under the **GNU General Public License v2.0** unless a file or repository states otherwise — see each repository's `NOTICE` and file headers for details.

<div align="center">

**Kept for future builds · Made with ❤️ for the Xiaomi Redmi Note 13 Pro 5G (`garnet`)**

[![GitHub Org](https://img.shields.io/badge/GitHub-sm7435--garnet-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sm7435-garnet)

</div>
