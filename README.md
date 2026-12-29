# M1LLIMAN-ZERO Firmware

Finished firmware release files for the M1LLIMAN-ZERO device and its ESP32-C6
radio co-processor. This repository holds **only built release artifacts** — no
source code. The companion phone app reads [`latest.json`](latest.json) to find
the newest build.

## What's here

| File | What it is |
|------|------------|
| `m1sd44/m1sd44.bin` | M1 main firmware image (STM32H573). |
| `m1sd44/m1sd44_sd_apps.zip` | SD-card apps for this build. Unzip so that the `apps_m1/` folder sits at the root of the microSD card. Apps must match the firmware build. |
| `c6-flip/C6flip.bin` | ESP32-C6 radio co-processor image. |
| `c6-flip/C6flip.md5` | MD5 checksum the M1 updater uses to verify `C6flip.bin`. |
| `latest.json` | Machine-readable pointer to the current release (versions, paths, checksums). |

## Updating the M1

1. Copy `m1sd44/m1sd44.bin` to the M1's microSD card.
2. Unzip `m1sd44/m1sd44_sd_apps.zip` so that `apps_m1/` is at the root of the microSD card (replacing the old `apps_m1/`).
3. Make sure the battery is at **50% or more**.
4. On the M1: **Settings → System → Firmware update → Image File**, pick `m1sd44.bin`, then choose **Firmware update**.
5. The M1 verifies and installs the image, then restarts. Keep it powered during the update.

> The SD apps and the firmware image come from the same build. If you update one, update the other too.

## Updating the ESP32-C6

Flash `c6-flip/C6flip.bin` to the C6 co-processor. `C6flip.md5` is the checksum
the M1 updater checks the image against before installing.

## Checksums

All checksums are recorded in [`latest.json`](latest.json). Verify a download
before flashing — for example:

```sh
sha256sum m1sd44/m1sd44.bin      # 4ab4577d36777bffda0591857247329ad639a7eabda4803ce4c26b679ca39ba2
sha256sum m1sd44/m1sd44_sd_apps.zip
md5sum    c6-flip/C6flip.bin     # compare against c6-flip/C6flip.md5
```

## Current release

**m1sd44** — see [`latest.json`](latest.json) for exact paths, sizes and checksums.
