# M1LLIMAN-ZERO Firmware

Finished firmware release files for the M1LLIMAN-ZERO device and its ESP32-C6
radio co-processor. This repository holds **only built release artifacts** — no
source code. The companion phone app reads [`latest.json`](latest.json) to find
the newest build (both the firmware and the app itself).

**Current release: m1sd46.**

### New in m1sd46
- Five more apps now work and ship in the firmware **Games** menu: **Blackjack**,
  **SubGHz Remote**, **Midea AC Remote**, **Mitsubishi AC Remote**, and **Flipper Wedge**.
- **Bluetooth on while charging** — the phone link can switch itself on when a charger is
  plugged in. Set it on the M1 under **Settings → Bluetooth** (press **Right** to cycle
  *when charging / always / never*; default is *when charging*).

## What's here

| File | What it is |
|------|------------|
| `m1sd46/m1sd46.bin` | M1 main firmware image (STM32H573) — current build. |
| `m1sd46/m1sd46_sd_apps.zip` | SD-card apps for this build. Unzip so the `apps_m1/` folder sits at the root of the microSD card. Apps must match the firmware build. |
| `app/FlipperM1.apk` | The companion Android app (M1LLIMAN-ZERO). |
| `c6-flip/C6flip.bin` | ESP32-C6 radio co-processor image. |
| `c6-flip/C6flip.md5` | MD5 checksum the M1 updater uses to verify `C6flip.bin`. |
| `latest.json` | Machine-readable pointer to the current release (versions, paths, checksums), including the app build. |
| `m1sd45/` | Previous release, kept as a fallback. |

## The phone app

The app reads `latest.json` and can update both the M1 and itself.

- **Update the app:** open the app and tap **"Update this app"** (on the Device tab).
  It downloads `app/FlipperM1.apk`, checks its SHA-256, and hands it to Android's installer.
- **Update the M1 firmware:** use the app's firmware-update flow, or follow the manual steps below.

## Updating the M1 (manual)

1. Copy `m1sd46/m1sd46.bin` to the M1's microSD card.
2. Unzip `m1sd46/m1sd46_sd_apps.zip` so that `apps_m1/` is at the root of the microSD card (replacing the old `apps_m1/`).
3. Make sure the battery is at **50% or more**.
4. On the M1: **Settings → System → Firmware update → Image File**, pick `m1sd46.bin`, then choose **Firmware update**.
5. The M1 verifies and installs the image, then restarts. Keep it powered during the update.

> The SD apps and the firmware image come from the same build. If you update one, update the other too. Keeping the previous `.bin` on the SD card gives you a fallback if a new build misbehaves.

## Updating the ESP32-C6

Flash `c6-flip/C6flip.bin` to the C6 co-processor. `C6flip.md5` is the checksum
the M1 updater checks the image against before installing.

## Checksums

All checksums are recorded in [`latest.json`](latest.json). Verify a download
before flashing — for example:

```sh
sha256sum m1sd46/m1sd46.bin           # 91a51feafcfd37eae7fb148fb0eeeaf9c2e9fd514301231db10f314f4f125103
sha256sum m1sd46/m1sd46_sd_apps.zip   # 26d797ea55aeefbc0bf7ff0bf3122ef2549cf526901a6d6ee9028a185aa9f4d5
sha256sum app/FlipperM1.apk           # 3e5f7546a894f8a6ef1b5aabc356772226ae6eafe3491c42401d14d02961e9e6
md5sum    c6-flip/C6flip.bin          # compare against c6-flip/C6flip.md5
```
