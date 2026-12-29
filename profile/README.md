<div align="center">
  <img src="https://raw.githubusercontent.com/sm7435-garnet/.github/main/profile/assets/banner.svg?v=3" alt="SM7435 Garnet — AOSP Kernel Sources" width="100%" />
</div>

<div align="center">

[![Device](https://img.shields.io/badge/Device-Redmi%20Note%2013%20Pro%205G-ff6900?style=for-the-badge&logo=xiaomi&logoColor=white)](#-about)
[![SoC](https://img.shields.io/badge/SoC-Snapdragon%207s%20Gen%202-e1002d?style=for-the-badge&logo=qualcomm&logoColor=white)](#-about)
[![ROM](https://img.shields.io/badge/ROM-Any%20AOSP%20build-1f6feb?style=for-the-badge&logo=android&logoColor=white)](#-about)
[![Repos](https://img.shields.io/badge/Repositories-10-181717?style=for-the-badge&logo=github&logoColor=white)](#-repositories)

</div>

---

## 👋 About

Complete sources for building **any AOSP-based ROM** on the **Xiaomi Redmi Note 13 Pro 5G (`garnet`)** — **Qualcomm Snapdragon 7s Gen 2 (`SM7435`)** — including the kernel, devicetrees, kernel modules, device tree, vendor blobs, build scripts and signing helpers.

> 🗃️ **Status:** Kept for future use — not actively developed right now.

## 📦 Repositories

| Repository | Access | Description | Branches |
| --- | :---: | --- | --- |
| [`android_kernel_xiaomi_sm7435`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435) | 🔒 Private | Main SM7435 kernel source (KernelSU-ready) | `lineage-24.0` · `backup` · `droidspace` |
| [`android_kernel_xiaomi_sm7435-devicetrees`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees) | 🌐 Public | Device tree sources (DTS/DTSI), bindings & Makefiles | `lineage-24.0` |
| [`android_kernel_xiaomi_sm7435-modules`](https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules) | 🌐 Public | Out-of-tree kernel modules (audio, display, WLAN, touch…) | `lineage-24.0` · `backup` |
| [`susfs4ksu`](https://github.com/sm7435-garnet/susfs4ksu) | 🔒 Private | SUSFS patches + KernelSU module for root hiding | `gki-android12-5.10-dev` |
| [`android_device_xiaomi_garnet`](https://github.com/sm7435-garnet/android_device_xiaomi_garnet) | 🔒 Private | Device tree for `garnet` | `seventeen` · `sixteen` |
| [`proprietary_vendor_xiaomi_garnet`](https://github.com/sm7435-garnet/proprietary_vendor_xiaomi_garnet) | 🔒 Private | Proprietary vendor blobs for `garnet` | `seventeen` · `sixteen` |
| [`build_script`](https://github.com/sm7435-garnet/build_script) | 🔒 Private | Setup scripts for AxionOS, DerpFest, Infinity-X, LunarisAOSP & PixelCoreOS | `main` |
| [`vendor_lineage_signing_keys`](https://github.com/sm7435-garnet/vendor_lineage_signing_keys) | 🔒 Private | LineageOS platform signing keys | `sixteen` |
| [`vendor_lineage-priv_keys`](https://github.com/sm7435-garnet/vendor_lineage-priv_keys) | 🔒 Private | Private key generation helper | `main` |
| [`.github`](https://github.com/sm7435-garnet/.github) | 🌐 Public | Organization profile README & banner | `main` |

> Private repositories are visible to organization members only — their links show *404* to the public.

## 🌿 Branches

| Branch | Android / ROM line |
| :---: | --- |
| `lineage-24.0` · `seventeen` | **Android 17** — LineageOS 24.0 & compatible AOSP ROMs |
| `lineage-23.2` · `sixteen` | **Android 16 QPR2** — LineageOS 23.2 & compatible AOSP ROMs |
| `main` · `backup` · `droidspace` · `gki-android12-5.10-dev` | Tooling, backup & development branches |

## 🚀 Quick start

```bash
# Public repositories
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-devicetrees.git
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435-modules.git

# Private repositories (organization access required) — Android 17 branches
git clone -b lineage-24.0 https://github.com/sm7435-garnet/android_kernel_xiaomi_sm7435.git
git clone -b seventeen   https://github.com/sm7435-garnet/android_device_xiaomi_garnet.git
git clone -b seventeen   https://github.com/sm7435-garnet/proprietary_vendor_xiaomi_garnet.git
```

For **Android 16 QPR2** builds use the `sixteen` device/vendor branches.

## 🛠️ Building

1. Sync your ROM tree with the scripts in `build_script` (requires a GitHub token with access):

```bash
export GH_TOKEN=YOUR_GITHUB_TOKEN
curl -H "Authorization: token $GH_TOKEN" -sL https://raw.githubusercontent.com/sm7435-garnet/build_script/refs/heads/main/axion.sh | bash
# scripts: axion.sh · derpfest.sh · infinity.sh · lunaris.sh · pixelcore.sh
```

2. Build from the ROM root:

```bash
source build/envsetup.sh
breakfast garnet
m bootimage dtboimage
```

## 🤝 Contributing

Pull requests are welcome against the matching branch (`lineage-24.0`, `seventeen`, etc.). Follow the Linux kernel coding style (`scripts/checkpatch.pl`) and test on a real `garnet` device.

## 📜 Credits & License

- Thanks to the **LineageOS**, **Qualcomm**, **Xiaomi** and open-source kernel communities.
- Kernel sources are licensed under **GPL-2.0** unless stated otherwise — see each repository's `NOTICE` and file headers.
- `susfs4ksu` is based on upstream SUSFS / KernelSU by simonpunk and pershoot.

<div align="center">

**Made with ❤️ for the Xiaomi Redmi Note 13 Pro 5G (`garnet`)**

[![GitHub Org](https://img.shields.io/badge/GitHub-sm7435--garnet-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sm7435-garnet)

</div>
