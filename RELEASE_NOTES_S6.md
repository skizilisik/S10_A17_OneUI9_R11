# S10_A17_OneUI9_R11 - S6 (R12.MiCR0.S6)

Based on the upstream YuROM Ultra V35 R37 **r12** package for SM-G973F (beyond1lte), Android 17 / One UI 9.
This build keeps the upstream r12 base and adds our fixes on top.

## All fixes in this build

| # | Area | Fix |
|---|---|---|
| 1 | SmartCapture | 46 native libs restored into `/system/app/SmartCapture/lib/arm64` - the screenshot editor ("Edit" after a screenshot) no longer crashes (`c++_shared is not loaded`). r12 still ships none. |
| 2 | Weather | SamsungWeather updated 1.6.45.21 -> 1.7.40.35 |
| 3 | Beta notice | `GalaxyBetaService` removed from priv-app - the beta notice at boot is gone |
| 4 | Telegram video | Vendor `media_codecs.xml`: the non-secure Exynos AVC hardware decoder (`OMX.Exynos.avc.dec`) is removed (in DATA_6) - apps fall back to the software decoder and Telegram videos play. Verified on S10. |
| 5 | OTA updater | `YuROMUpdater` patched to point to `skizilisik/S10_A17_OneUI9_R11` (re-signed) - updates come from this GitHub, not from the upstream developer |
| 6 | ADB access | `ro.adb.secure=0` + `ro.debuggable=1` - `adb` connects without the authorization dialog (handy after Format Data wipes adb keys) |
| 7 | SELinux labels | Full-tree scan on every build; 0 unlabeled entries (unreadable directories caused app crashes in earlier builds) |

Included from upstream r12 (not ours): OCR `T` mode (official OCRDataProvider 3.4.03.4 + 16 models), official SecureFolder 1.9.40.11, Bixby-key assistant persistence, hotspot band fix, PIF off by default, r12 display branding.

## Package files

- `YuROM_Ultra_V35_R37_SM-G973F_r12_INSTALLER.zip` (entry point)
- `YuROM_Ultra_V35_R37_SM-G973F_r12_DATA_1of6.zip` ... `DATA_6of6.zip` (all 7 zips must be copied beside each other)
- `SM-G973F_PACKAGE.json`, `SHA256SUMS.txt` (verification only)
- `yurom-ota-manifest.json` (OTA manifest)

Optional tools also included: `Exynos9820_Repartition_9GB.zip` + `Exynos9820_Cleaner_ext4.zip` (first install only - see `REPARTITION_9GB.md`), `S10_A17_OneUI9_R12_Updater.apk`, KernelSU-Next 3.4.2 (`boot_Apply`, `boot_Revert`, `Manager` APK).

## Install

TWRP clean install: Format Data, copy all DATA zips + INSTALLER to the device, install the INSTALLER zip.
The 9 GB repartition layout is already applied on the test device; the package itself fits the stock layout too.

## Root (optional) - KernelSU-Next 3.4.2

Flash `KernelSU-Next_3.4.2_SM-G973F_r12_boot_Apply.zip` in TWRP, then install `KernelSU-Next_Manager_3.4.2_33355.apk` and open it once. `Revert` zip returns to clean boot.

## Known limits

- `kmxservice` background crash - the Fkeymaster service does not exist on the Exynos 9820 TEE (hardware limit); silence with `pm disable-user com.samsung.android.kmxservice`
- VexFwk-based AI features (object selection, Gallery scan) are partially functional - closed-source version coupling
- Samsung Pass refuses to run on rooted devices; AR Emoji has no entry point on this port
- No Bixby apps; the Bixby key maps to `ASSIST` and needs an assistant app (e.g. the Google app)
