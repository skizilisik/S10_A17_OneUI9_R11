# S10_A17_OneUI9_R11 - S4 (R11.MiCR0.S4)

Based on the upstream YuROM Ultra r11 package for SM-G973F (beyond1lte), Android 17 / One UI 9.
System image is rebuilt from the upstream r11 image; only the items below are changed.

## Added

| Item | Source | Status |
|---|---|---|
| SmartCapture native libs (46) | our S2 image | Verified on device (screenshot editor works) |
| STRIDE OCR model set (S26 family, 36 files) | S26 firmware | Verified on device (Gallery "T" works) |
| OCRDataProvider 3.4.01.21 + `STRIDE_OCR_VERSION` flag | our S2 image | Verified |
| Secure Folder (SecureFolder.apk + 2 Knox permission XMLs) | our S2 image | Verified on device |
| Weather 1.7.40.35 | our S2 image | Installed |
| Samsung Smart Suggestions + 4 config XMLs (includes Now Brief) | S26 firmware | In image - to test |
| Patched YuROMUpdater (URLs -> skizilisik GitHub) | apktool + aosp_testkey | In image |

## Removed

- **GalaxyBetaService** (APK + oat) - removes the beta notice at boot
- Samsung Smart Suggestions was removed in S3 for space; S4 re-adds it thanks to the 9 GB layout

## Fixed

- **Missing SELinux xattrs** on newly added directories - made them unreadable on device (crashes: `Resources` null NPE in SecureFolder/OCRDataProvider; unreadable SmartCapture lib dir). Full-tree scan: 57 entries corrected, 0 unlabeled remaining.
- **floating_feature.xml** - STRIDE flag inserted inside the root element (XML validated).
- **Updater URLs** - now point to `skizilisik/S10_A17_OneUI9_R11` (also fixed in the updater source, commit `46bf89a4`).

## Device / partitioning

- **9 GB system repartition** (permanent GPT change; EFS/Knox partitions untouched) - see `REPARTITION_9GB.md`
- The S3 package was validated end-to-end on the new layout (TWRP INSTALLER -> block readback -> boot)
- KernelSU-Next 3.4.2 root restored on the test device

## Known limits (documented, not fixable in software)

- AI Eraser object circles, Gallery "Scan" - closed-source VexFwk/OpenCV mismatch
- `kmxservice` background crash - Fkeymaster service does not exist on the Exynos 9820 TEE
- Bixby - not included in the ROM; the Bixby key maps to `ASSIST` and needs an assistant app (e.g. the Google app)

## Pending

- HashTagService (`com.samsung.android.service.tagservice`) - next build (object-selection test)
