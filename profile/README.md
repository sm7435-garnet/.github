<div align="center">
  <img src="https://raw.githubusercontent.com/sm7435-garnet/.github/main/profile/assets/banner.svg" alt="SM7435 Garnet — Kernel Sources" width="100%" />
</div>

<div align="center">

[![Device](https://img.shields.io/badge/Device-Redmi%20Note%2013%20Pro%205G-ff6900?style=for-the-badge&logo=xiaomi&logoColor=white)](#-about)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%207s%20Gen%202-e1002d?style=for-the-badge&logo=qualcomm&logoColor=white)](#-about)
[![Platform](https://img.shields.io/badge/Platform-SM7435%20%C2%B7%20garnet-1f6feb?style=for-the-badge&logo=android&logoColor=white)](#-about)
[![Branch](https://img.shields.io/badge/Branch-lineage--24.0-2ea44f?style=for-the-badge&logo=git&logoColor=white)](#-repositories)

</div>

---

## 👋 About

Welcome to **sm7435-garnet** — a collection of kernel sources for the **Xiaomi Redmi Note 13 Pro 5G** (codename **`garnet`**), powered by the **Qualcomm Snapdragon 7s Gen 2** (**SM7435**) platform.

The repositories here track the **`lineage-24.0`** branch and provide the device trees and kernel modules required to build a modern Android kernel for `garnet`.

<div align="center">

| 🧩 Devicetrees | 📦 Kernel Modules | 🌿 Active Branch |
| :---: | :---: | :---: |
| Device tree sources (DTS/DTSI), bindings & build files | Out-of-tree modules for audio, display, WLAN, touch & more | `lineage-24.0` |

</div>

## 📦 Repositories

| Repository | What's inside | Language | Branch |
| --- | --- | :---: | :---: |
| **[android_kernel_xiaomi_sm7435-devicetrees](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees)** | Device tree sources, Qualcomm `qcom/` bindings and build Makefiles for SM7435 / `garnet` | `C` · `Makefile` | `lineage-24.0` |
| **[android_kernel_xiaomi_sm7435-modules](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules)** | Out-of-tree kernel modules under `qcom/opensource` (audio, display, WLAN, touch, etc.) | `C` · `Makefile` | `lineage-24.0` |

## 🧩 How they fit together

```mermaid
flowchart LR
    K["Android Kernel<br/>(SM7435)"] --> D["android_kernel_xiaomi_sm7435-<br/>devicetrees"]
    K --> M["android_kernel_xiaomi_sm7435-<br/>modules"]
    D --> B["garnet boot image<br/>& DTBO"]
    M --> B
    B --> R["LineageOS 24.0<br/>for garnet"]
```

## 🚀 Quick start

```bash
# Clone both repositories on the active branch
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees.git
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules.git
```

> **Tip:** Place the repositories inside your ROM's `kernel/xiaomi/sm7435` tree (or your device tree's expected kernel paths) before building the kernel.

## 🛠️ Building

1. Set up a **LineageOS 24.0** (or compatible AOSP) build environment for `garnet`.
2. Sync the source tree, including the kernel repositories above.
3. Build the kernel / boot image using your `garnet` device tree:

```bash
source build/envsetup.sh
breakfast garnet
m bootimage dtboimage
```

> Build targets and paths may vary depending on your device tree — always follow the instructions in your ROM/device tree sources.

## 🤝 Contributing

Contributions, fixes and improvements are welcome!

1. **Fork** the repository you want to change.
2. Create a topic branch: `git checkout -b fix/my-change`.
3. Follow the **Linux kernel coding style** (`scripts/checkpatch.pl`).
4. Commit with a clear message and open a **Pull Request** against `lineage-24.0`.

Bug reports and testing feedback from real `garnet` devices are just as valuable as code.

## 📜 Credits & License

- Huge thanks to the **LineageOS**, **Qualcomm**, **Xiaomi** and open-source kernel communities, and to all contributors who keep `garnet` alive.
- Kernel sources are provided under the **GNU General Public License v2.0** unless a file or repository states otherwise — see each repository's `NOTICE` and file headers for details.

<div align="center">

**Made with ❤️ for the Xiaomi Redmi Note 13 Pro 5G (`garnet`)**

[![GitHub Org](https://img.shields.io/badge/GitHub-sm7435--garnet-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sm7435-garnet)

</div>
