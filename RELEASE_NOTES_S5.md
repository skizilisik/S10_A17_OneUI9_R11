# S10_A17_OneUI9_R11 - S5 (R12.MiCR0.S5)

Based on the upstream YuROM Ultra V35 R37 **r12** package for SM-G973F (beyond1lte), Android 17 / One UI 9.
System image: 5,857,882,112 B, sha256 `19fc86b05727cf0d712aded29c0ee86923bf978f9582dcddbb4bf06c4844c021`

## This build

r12 upstream already contains most of our previous fixes (OCR `T` mode with official OCRDataProvider 3.4.03.4 + 16 models, official SecureFolder 1.9.40.11, Bixby-key assistant persistence, hotspot band fix, PIF off by default, display branding). On top of r12 we applied:

| Fix | Detail |
|---|---|
| SmartCapture native libs | 46 libs restored into `/system/app/SmartCapture/lib/arm64` - r12 still ships none; fixes the screenshot editor crash |
| Weather | 1.6.45.21 -> 1.7.40.35 |
| Beta notice | `GalaxyBetaService` removed |
| Updater URLs | YuROMUpdater patched to point to `skizilisik/S10_A17_OneUI9_R11` instead of the upstream developer (re-signed) |
| SELinux labels | every newly added entry labeled; full-tree scan 0 unlabeled |

## Known limits

- `kmxservice` background crash: Fkeymaster service does not exist on the Exynos 9820 TEE (hardware limit) - harmless.
- No Bixby apps in the ROM; the Bixby key maps to `ASSIST` and needs an assistant app.

## Install

TWRP clean install: Format Data, copy all DATA zips + INSTALLER to the device, install the INSTALLER zip.
The 9 GB repartition layout is already applied on the test device (`REPARTITION_9GB.md`); the package itself fits the stock layout too.

## Root (optional) - KernelSU-Next 3.4.2

| File | Version | Use |
|---|---|---|
| `KernelSU-Next_3.4.2_SM-G973F_r12_boot_Apply.zip` | KSU-Next 3.4.2 (r12 boot) | Flash in TWRP to enable root |
| `KernelSU-Next_3.4.2_SM-G973F_r12_boot_Revert.zip` | KSU-Next 3.4.2 (r12) | Flash in TWRP to return to clean boot |
| `KernelSU-Next_Manager_3.4.2_33355.apk` | Manager 3.4.2 (33355) | Install as a normal APK |

After flashing the Apply zip, install the Manager APK and open it once. Modules (Zygisk Next 1.5.3, AlwaysStrong 1.0.6.1) can then be installed from the Manager and activate on the next reboot.
