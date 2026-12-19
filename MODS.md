# S10_A17_OneUI9_R10 - S10 Modifications

Derivative work based on [YuROM Ultra](https://github.com/yuefdev/YuROM-Ultra) by yuefdev,
adapted and maintained for the Samsung Galaxy S10 (SM-G973F, beyond1lte).

- **Maintainer:** MiCR0
- **Email:** selcukk@live.com
- **GitHub:** [github.com/skizilisik](https://github.com/skizilisik)

This fork targets ONLY the Galaxy S10 (SM-G973F / beyond1lte). S10e (SM-G970F)
and S10+ (SM-G975F) are not targets of this fork - use upstream YuROM Ultra
for those devices.

This document lists the changes made on top of upstream. Everything below was
built and verified on a real SM-G973F unless marked as pending.

## System image modifications

| # | Area | Change | Status |
|---|------|--------|--------|
| 1 | Boot splash | `up_param` rebuilt on the ORIGINAL 25-entry tar layout: only `logo.jpg` (modern 1440x3040 logo), `booting_warning.jpg` (black - removes the boot warning text) and `svb_orange.jpg` (modern logo, no text) replaced. All entry dimensions/offsets preserved. Written and hash-verified on device. | Verified |
| 2 | SmartCapture "Edit" | 46 native `.so` libraries embedded into `/system/app/SmartCapture/lib/arm64` - fixes the `c++_shared is not loaded` crash when opening the screenshot editor (ScreenWriterActivity). | Verified |
| 3 | Gallery "T" (text recognition) | STRIDE text-recognition models (35 files), `OCRDataProvider`, the `STRIDE_OCR_VERSION` feature flag and matching `libStride`/`libDocRectifyWrapper` embedded into the image. T mode works in Gallery 15.9.x with 15 languages. | Verified |
| 4 | KSU Manager | Removed from `/system/app`; shipped at `/system/preload/KSUN.apk` and installed as a NORMAL data app (user-removable). The kernel's embedded auto-install copy at `/data/app/KSUN.apk` is broken ("Resources null") and is superseded by reinstalling the preload APK. | Verified |
| 5 | KernelSU allowlist | `ksunext` added to the priv-app allowlist entry so system scanning does not drop the manager. | Verified |
| 6 | PIF | Play Integrity Fix spoof defaults to OFF (`persist.sys.unica.pif=false`) because it conflicts with AlwaysStrong. Toggle stays available under Settings -> YuROM Ultra. | Verified |
| 7 | Weather / location | SamsungWeather 1.7.40.35 and SLocation 2.2.78 kept at the expected versions. | Verified |
| 8 | Secure Folder | SecureFolder was **not present** in the upstream build (only the Knox permission XMLs existed in the tree). We embedded the S26 SecureFolder APK as `/system/priv-app` together with those Knox permission/config XMLs. It now creates its Knox container (user 150, separate lock challenge) and enforces the lock pattern on entry. Direct data-app install was rejected (`INSTALL_FAILED_REJECTED_BY_BUILDTYPE`). | Verified |

## Installer / package fixes

| # | Area | Change | Status |
|---|------|--------|--------|
| 8 | Bootloop fix | The INSTALLER no longer pre-stages KernelSU modules into `/data/adb` before first boot. Writing there made init fail to set the FBE policy (`Setting policy on /data/adb failed!` -> `Rebooting into recovery`). Modules are installed after first boot instead. | Verified |
| 9 | up_param in package | The fixed modern boot logo is written and read back by the INSTALLER (`extras/up_param/up_param.img`). | Verified |
| 10 | Root boot | DATA_6 ships the KernelSU-Next 3.4.2 rooted boot image (S10 `boot`). | Verified |

## Verified working on device

- KernelSU-Next 3.4.2 + Zygisk Next 1.5.3 + AlwaysStrong 1.0.6.1 (`su` works, `u:r:ksu:s0`)
- Dual Messenger (Settings -> Advanced features -> Dual Messenger opens `DualAppActivity`; WhatsApp clone installs)
- Video playback / hardware codecs (AVC decoder works, verified via Chrome HTML5 video)
- Gallery 15.9.x with T (text recognition), PhotoEditor 3.9.10.15
- Full clean install (TWRP Format Data + INSTALLER) boots to setup screen; first boot ~4 min with one automatic restart (expected Android data preparation)

## Known limitations (port boundaries)

- AI eraser object-selection circles: `AILASSO_TOUCH_MODEL` expects native lib 1.25.0813 while PhotoEditor ships 1.26.x - the interpreter silently fails to load. Model files are identical to the S26 donor. Not fixable at file level.
- Gallery document scan ("Tara"): aborts inside closed-source `libsrib_MQA` (AImoireDetect PreProcess -> OpenCV resize `inv_scale_x > 0`).
- Fingerprint icon size: cannot be overridden - SystemUI exposes no overlayable groups and resources cannot be rebuilt (platform signature).
- DAAgent UI is English-only (no `values-tr` in the shipped APK).
- Carrier apps / Smart Switch edge cases remain under investigation.

## Building

See upstream documentation (`buildenv.sh`, `scripts/`, `target/`) for the build
environment. Our device-specific trees and patches live in this repository.
