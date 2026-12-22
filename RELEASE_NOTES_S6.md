# S10_A17_OneUI9_R12 - S6 (R12.MiCR0.S6)

Based on the upstream YuROM Ultra V35 R37 **r12** package for SM-G973F (beyond1lte), Android 17 / One UI 9.
System image: 5,855,494,144 B, sha256 `6025e2d7f394eaa354b6765aa3060211c83795721d870679cee321d0239691b0`

## This build

| Change | Detail |
|---|---|
| Build identity | `ro.build.display.id = CP2A.260605.016.S942BXXU4ZZH6.R12.MiCR0.S6` in both `system/build.prop` and `product/etc/build.prop`; `ro.yurom.version_code = 37016`; `ro.yurom.github = https://github.com/skizilisik` |
| Telegram video fix | The non-secure Exynos AVC hardware decoder (`OMX.Exynos.avc.dec`) is removed from the vendor `media_codecs.xml` - apps fall back to the software decoder and Telegram videos play. Vendor image included in DATA_6. |
| kmxservice removed | `KmxService` removed from priv-app - the Fabric escrow component cannot work on this device (Fkeymaster is not available on the Exynos 9820 TEE) |
| HashTagService added | `com.samsung.android.service.tagservice` embedded (object-selection test) |
| Cinematic logo removed | The `S10SettingsSignature` overlay (YuROM cinematic card in Settings > Software information) is removed |
| Updater URLs | YuROMUpdater patched to point to `skizilisik/S10_A17_OneUI9_R11` (re-signed) |
| SELinux labels | Full-tree scan after all additions: 0 unlabeled entries |

## Install

TWRP clean install: Format Data, copy all DATA zips + INSTALLER to the device, install the INSTALLER zip.
Device layout: 9 GB system partition (see `REPARTITION_9GB.md`); the package requires the repartitioned layout (system image is larger than the stock partition).

## Root (optional) - KernelSU-Next 3.4.2

| File | Version | Use |
|---|---|---|
| `KernelSU-Next_3.4.2_SM-G973F_r12_boot_Apply.zip` | KSU-Next 3.4.2 | Flash in TWRP to enable root |
| `KernelSU-Next_3.4.2_SM-G973F_r12_boot_Revert.zip` | KSU-Next 3.4.2 | Flash in TWRP to return to clean boot |
| `KernelSU-Next_Manager_3.4.2_33355.apk` | Manager 3.4.2 (33355) | Install as a normal APK |

## Known limits

- VexFwk-based AI features (object selection, Gallery scan) are partially functional - closed-source version coupling.
- No Bixby apps; the Bixby key maps to `ASSIST` and needs an assistant app.
