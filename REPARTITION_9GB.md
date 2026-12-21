# Repartition guide - 9 GB system layout (SM-G973F, Exynos 9820)

This documents the repartitioning performed on the SM-G973F test device to make room for larger system images.

## What it does

Two TWRP ZIPs are used (adapted from @ExtremeXT / @david42069 Exynos9820 repartition tools):

1. **Exynos9820_Repartition_9GB.zip** - rewrites the GPT:
   - `system` grows from 5.7 GB to **9 GB** (9000 MiB)
   - `vendor` 1.5 GiB, `product` 1.5 GiB, `odm` 4 MiB, `prism` 600 MiB, `optics` 30 MiB,
     `cache` 600 MiB, `omr` 50 MiB, `cp_debug` 5 MiB, `userdata` takes the rest (~106 GiB)
   - Partitions that do not exist on this model (spu, cp2_debug...) are skipped
2. **Exynos9820_Cleaner_ext4.zip** - formats the recreated partitions;
   userdata is formatted as **ext4** (the upstream INSTALLER requires ext4 `/data`).

## Partition table (after)

| Partition | Before | After |
|---|---|---|
| system | 5.7 GB | **9 GB** |
| vendor | 1100 MiB | 1.5 GiB |
| product | 620 MiB | 1.5 GiB |
| userdata | ~108 GB | ~106 GiB |

EFS, keystorage, keydata, keyrefuge, persistent, param, radio, boot, recovery, dtb, dtbo, vbmeta and up_param are NOT touched. IMEI and Knox keys are safe.

## Procedure (TWRP)

1. Back up `product`, `omr`, `cp_debug` first (dd) - they are recreated empty.
2. Flash `Exynos9820_Repartition_9GB.zip` (it reboots recovery itself).
3. Flash `Exynos9820_Cleaner_ext4.zip`.
4. Format Data in TWRP (ext4), then install the ROM package as usual.

## First installation order

The repartition is a ONE-TIME step at first installation. The exact order:

1. `Exynos9820_Repartition_9GB.zip` - rewrites the partition table (auto-reboots to recovery)
2. `Exynos9820_Cleaner_ext4.zip` - formats the new partitions (userdata as ext4)
3. Format Data in TWRP
4. ROM INSTALLER zip (with all DATA parts beside it)
5. Reboot

After this, the layout is permanent: later ROM installs are just Format Data -> INSTALLER -> reboot.

## Warnings

- **All data is destroyed.** GPT is rewritten; restoring the stock layout needs stock firmware + Odin (repartition).
- Do not interrupt the repartition step.
- After repartition, every ROM install is the normal flow: Format Data -> INSTALLER zip -> reboot.
