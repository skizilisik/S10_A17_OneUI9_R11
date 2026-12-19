<div align="center">
  <h1>S10_A17_OneUI9_R11</h1>
  <p><strong>One UI 9 Â· Android 17 Â· Exynos Galaxy S10 Series</strong></p>
  <p>Maintained fork of <a href="https://github.com/yuefdev/YuROM-Ultra">YuROM Ultra</a> by yuefdev, adapted and maintained for SM-G973F (beyond1lte) by MiCR0.</p>
  <p><strong>This fork targets only the Galaxy S10 (SM-G973F / beyond1lte).</strong> S10e and S10+ are not targets of this fork - use upstream YuROM Ultra for those.</p>
  <p>
    <img src="https://img.shields.io/badge/One_UI-9-2563eb?style=for-the-badge" alt="One UI 9">
    <img src="https://img.shields.io/badge/Android-17-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 17">
    <a href="LICENSE"><img src="https://img.shields.io/badge/Licence-GPLv3-64748b?style=for-the-badge" alt="GNU GPL version 3"></a>
  </p>
  <p>
    <a href="https://github.com/skizilisik/S10_A17_OneUI9_R11"><strong>GitHub Repository</strong></a>
    &nbsp;Â·&nbsp; <a href="MODS.md">Our modifications (MODS.md)</a>
    &nbsp;Â·&nbsp; <a href="RELEASE.md">Installation guide</a>
    &nbsp;Â·&nbsp; <a href="RELEASE_NOTES.md">Release notes</a>
    &nbsp;Â·&nbsp; <a href="kernel/exynos9820-r37/README.md">Kernel sources (GPLv2)</a>
  </p>
</div>

---

## Maintainer

- **Developer:** MiCR0
- **Email:** selcukk@live.com
- **GitHub:** [github.com/skizilisik](https://github.com/skizilisik)

This repository is a derivative work. Original YuROM Ultra by
[yuefdev](https://github.com/yuefdev), itself derived from ArtisanROM / UN1CA.
All upstream credits remain with their authors; see [`LICENSE`](LICENSE) (GPL-3.0).

For the complete list of changes we made on top of upstream (boot splash,
SmartCapture editor fix, Gallery T, KernelSU handling, PIF, installer bootloop
fix and more), read [`MODS.md`](MODS.md).

## What is in this repository

This branch holds the full ROM source tree alongside the GPLv2 kernel diff,
KernelSU-Next `3.4.2` backport patches and shipping `.config` files under
[`kernel/exynos9820-r37/`](kernel/exynos9820-r37/README.md).

- `scripts/` - ROM assemblers (`build_r37_r10_release.py`, `make_oneui9_s10_images.py`), Photo Assist / video pause / Exynos haptics / display / Galaxy AI patches, SELinux policy validators (`secilc -N`), EROFS `lz4hc,9` packers and multipart TWRP packagers.
- `scripts/tests/` - host unit tests covering Photo Assist, video pause timestamps, UI overlays/haptics, Galaxy AI hooks, `YuROMUpdater` and multipart packaging.
- `packages/ArtisanControl/` & `packages/YuROMUpdater/` - full Java source for Settings -> YuROM Ultra (`ArtisanControl`) and the in-ROM OTA updater (`com.yurom.updater`).
- `target/beyond1lte/oneui9/` - device-specific overlays (`S10UiR10Overlay`, cutout geometry), display profiles, init scripts, performance profiles and TWRP `update-binary` installers.
- `kernel/exynos9820-r37/` - full diff (`0000-r37-base-kernel-modifications.patch`) over [ArtisanRomS10/android_kernel_samsung_exynos9820](https://github.com/ArtisanRomS10/android_kernel_samsung_exynos9820) commit `a97afb2c431802523a89fb875a3faadb7dcaac26`, `close_range()` backport, KernelSU-Next `3.4.2` hooks (`465490a26667ba4cf00b3be975a7e28e53978829`) and all six shipping `.config` files.

## Supported Models

| Device | Model | Codename | Status |
| --- | --- | --- | --- |
| Galaxy S10e | **SM-G970F** | `beyond0lte` | Upstream builds; our fixes target S10 |
| Galaxy S10 | **SM-G973F** | `beyond1lte` | **Physically flashed & live-verified** (clean install, FBE v2, SELinux Enforcing) |
| Galaxy S10+ | **SM-G975F** | `beyond2lte` | Upstream builds; our fixes target S10 |

**Exynos 9820 variants only.** Snapdragon models, Korean N variants and the S10 5G are not supported.

## Downloads

Releases of this fork are published on
[github.com/skizilisik/S10_A17_OneUI9_R11/releases](https://github.com/skizilisik/S10_A17_OneUI9_R11/releases)
together with the OTA manifest used by the in-ROM updater.

Upstream releases (original YuROM Ultra) remain at
[github.com/yuefdev/YuROM-Ultra/releases](https://github.com/yuefdev/YuROM-Ultra/releases).

Installation instructions: [`RELEASE.md`](RELEASE.md).

## Security & Attestation Notes

A custom ROM with an unlocked bootloader is not equivalent to certified stock firmware. Stock encryption (`FBE v2`), SELinux `Enforcing` and existing lock-screen / authentication protections remain enabled; no private keys, test ADB keys or lock-screen bypasses are bundled.
