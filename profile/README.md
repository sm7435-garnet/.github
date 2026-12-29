<div align="center">
  <img src="https://raw.githubusercontent.com/sm7435-garnet/.github/main/profile/assets/banner.svg?v=4" alt="SM7435 Garnet — AOSP Kernel Sources" width="100%" />
</div>

<div align="center">

[![Device](https://img.shields.io/badge/Device-Redmi%20Note%2013%20Pro%205G-ff6900?style=for-the-badge&logo=xiaomi&logoColor=white)](#-about)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%207s%20Gen%202-e1002d?style=for-the-badge&logo=qualcomm&logoColor=white)](#-about)
[![ROM](https://img.shields.io/badge/ROM-Any%20AOSP%20build-1f6feb?style=for-the-badge&logo=android&logoColor=white)](#-about)
[![Repos](https://img.shields.io/badge/Repositories-5-181717?style=for-the-badge&logo=github&logoColor=white)](#-repositories)

</div>

---

## 👋 About

Source repositories needed to build **any AOSP-based ROM** on the **Xiaomi Redmi Note 13 Pro 5G (`garnet`)** — **Qualcomm Snapdragon 7s Gen 2 (`SM7435`)** — covering the kernel, devicetrees, kernel modules, device tree and vendor blobs.

> 🗃️ **Status:** Kept for future use — not actively developed right now.

## 📦 Repositories

| Repository | Description | Branches |
| --- | --- | --- |
| [`android_device_xiaomi_garnet`](https://github.com/sm7435-garnet/android_device_xiaomi_garnet) | Device tree for `garnet` | `sixteen` · `seventeen` |
| [`proprietary_vendor_xiaomi_garnet`](https://github.com/sm7435-garnet/proprietary_vendor_xiaomi_garnet) | Proprietary vendor blobs for `garnet` | `sixteen` · `seventeen` |
| [`android_kernel_xiaomi_sm7435`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435) | SM7435 kernel source | `lineage-24.0` · `lineage-23.2` |
| [`android_kernel_xiaomi_sm7435-devicetrees`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees) | Kernel devicetrees (DTS/DTSI), bindings & Makefiles | `lineage-24.0` · `lineage-23.2` |
| [`android_kernel_xiaomi_sm7435-modules`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules) | Out-of-tree kernel modules (audio, display, WLAN, touch…) | `lineage-24.0` · `lineage-23.2` |

## 🌿 Branches

| Branch | Android / ROM line | Used by |
| :---: | --- | --- |
| `lineage-24.0` · `seventeen` | **Android 17** | kernel, devicetrees, modules (`lineage-24.0`) · device tree, vendor (`seventeen`) |
| `lineage-23.2` · `sixteen` | **Android 16 QPR2** | kernel, devicetrees, modules (`lineage-23.2`) · device tree, vendor (`sixteen`) |

## 🚀 Quick start

Run the setup script from your ROM root (it clones all five repositories, applies device patches and syncs dependencies):

```bash
export GH_TOKEN=YOUR_GITHUB_TOKEN
curl -H "Authorization: token $GH_TOKEN" -sL https://raw.githubusercontent.com/sm7435-garnet/build_script/refs/heads/main/axion.sh | bash
```

| Script | ROM | Device / vendor branch |
| --- | --- | :---: |
| `axion.sh` | AxionOS | `sixteen` |
| `lunaris.sh` | LunarisAOSP | `sixteen` |
| `derpfest.sh` | DerpFest | `seventeen` |
| `infinity.sh` | Infinity-X | `seventeen` |
| `pixelcore.sh` | PixelCoreOS | `seventeen` |

Then build:

```bash
source build/envsetup.sh
breakfast garnet
m bootimage dtboimage
```

## 🤝 Contributing

Pull requests are welcome against the matching branch (`sixteen`, `seventeen`, `lineage-24.0`). Follow the Linux kernel coding style (`scripts/checkpatch.pl`) and test on a real `garnet` device.

## 📜 Credits & License

- Thanks to the **LineageOS**, **Qualcomm**, **Xiaomi** and open-source kernel communities.
- Kernel sources are licensed under **GPL-2.0** unless stated otherwise — see each repository's `NOTICE` and file headers.

<div align="center">

**Made with ❤️ for the Xiaomi Redmi Note 13 Pro 5G (`garnet`)**

[![GitHub Org](https://img.shields.io/badge/GitHub-sm7435--garnet-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sm7435-garnet)

</div>
