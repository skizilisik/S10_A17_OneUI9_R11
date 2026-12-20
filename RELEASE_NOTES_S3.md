# S10_A17_OneUI9_R11 - S3 (R11.MiCR0.S3)

Base: YuROM Ultra r11 for SM-G973F (beyond1lte), Android 17 / One UI 9.
System image: 5,847,662,592 B, sha256 `26a965d5aba04e6cffce590ac5a94c6d45a6c50db82d6c085afa854bec2d3f98`

## Fixes in this build

- **SmartCapture native libraries restored** (46 libs) - fixes the screenshot editor crash ("Edit" after taking a screenshot)
- **STRIDE OCR model set updated to the S26 family** - fixes Gallery text extraction ("T" mode showed "no text found" with the mismatched model set)
- **OCRDataProvider 3.4.01.21 added** + `SEC_FLOATING_FEATURE_CAMERA_CONFIG_STRIDE_OCR_VERSION` flag (inside the XML root element, validated)
- **Secure Folder added** (SecureFolder.apk as priv-app + Knox permission XMLs) - works: setup, lock screen, contents
- **Weather updated** 1.6.45.21 -> 1.7.40.35
- **GalaxyBetaService removed** - the beta notice at boot is gone
- **SamsungSmartSuggestions removed** (free space for the additions above)
- **SELinux labels fixed** on newly added directories - they were unreadable on device (app crash: `Resources` null NPE; SmartCapture lib dir unreadable)

## Known limitations

- `kmxservice` may crash in the background: the Fabric escrow service requires Fkeymaster, which does not exist on the Exynos 9820 TEE (S10 hardware limit). Harmless - no user-facing impact; Secure Folder works without it.
- OCR table conversion warning (`MOCRResult.Page.tables is null`) - text recognition unaffected.
- STRIDE falls back to CPU for inference - works.

## Install

TWRP clean install: Format Data, copy all DATA zips + INSTALLER to the device, install the INSTALLER zip. Userdata is never formatted by the zip.
