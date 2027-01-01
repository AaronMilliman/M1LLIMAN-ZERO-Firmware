# M1LLIMAN-ZERO Firmware

Ready-to-install firmware for the M1LLIMAN-ZERO device (a MonstaTek M1 running
Flipper-compatible firmware) and its ESP32-C6 radio chip. This repository holds
**only finished release files**, with no source code. The companion phone app
reads [`latest.json`](latest.json) to find the newest build.

**Current release: m1sd52.**

## Install it: step by step

You need: the M1, its microSD card, a computer (or phone) that can write to the
card, and the battery at **50% or more**.

### 1. Download the files

From this page, download these three files (click each one, then the download
button on the right):

- `m1sd52/m1sd52.bin`: the M1 firmware
- `m1sd52/m1sd52_sd_apps.zip`: the apps that go with it
- `c6-flip/C6flip.bin` **and** `c6-flip/C6flip.md5`: the radio-chip firmware

### 2. Copy them to the microSD card

1. Switch the M1 off and take out the microSD card. Put it in your computer.
2. Copy `m1sd52.bin` to the card (anywhere; the top level is easiest).
3. Unzip `m1sd52_sd_apps.zip`. It holds a folder called `apps_m1`. Put that
   folder at the **top level** of the card, replacing the old `apps_m1` if
   there is one.
4. Copy `C6flip.bin` and `C6flip.md5` to the card, **side by side in the same
   folder**.
5. Eject the card safely, put it back in the M1, and switch the M1 on.

### 3. Update the M1 firmware

1. On the M1 go to **Settings → System → Firmware update → Image File** and pick
   `m1sd52.bin`.
2. Choose **Firmware update**.
3. Wait. The M1 checks the file, installs it and restarts by itself. Don't
   switch it off while it works.

### 4. Update the radio chip (ESP32-C6)

1. On the M1 go to **Settings → System → ESP32 update → Image File** and pick
   `C6flip.bin`.
2. Leave **Start Address** at `0x0000`.
3. Choose **Firmware Update** and wait until it says it's done.

### 5. First start

The first time m1sd52 starts on a device with no saved name, it picks a random
name and shows it. Press **OK** to keep it, or **Right** to type your own. The
phone sees the M1 as `Flipper M1<name>` (for example `Flipper M1Nova`).

### 6. Connect the phone app (optional)

1. Install the app: download `app/FlipperM1.apk` on your Android phone and open
   it (allow "install unknown apps" when Android asks).
2. On the M1, switch Bluetooth on: press **Up** on the home screen, then the
   **Bluetooth** button (or **Settings → Bluetooth**).
3. In the app, pair with the M1 when it appears.

After a radio-chip update (step 4) the M1 forgets its paired phones. If the
app can't connect, accept the phone's pairing request, or forget the M1 in the
app and connect it again.

If something goes wrong, keep the previous `.bin` on the card. You can always
install it again the same way (step 3).

## New in m1sd52

- **Phone sync fixed:** the app no longer stalls while reading the M1's files
  after it reconnects.
- **Radio chip fix:** pairing no longer fails after several phones have
  connected ("insufficient authorization").
- **Bluetooth on while charging** now also works on a computer's USB port.
- **Your own device name:** a random name on first start; keep it or type your own.
- **Home screen Up menu:** Power (off / reboot), a working Bluetooth switch,
  and quick links into the tool menus.
- **Infrared universal remote:** after you stop a scan, the M1 steps back
  through the last 20 codes slowly. Press OK when your device reacts to lock
  that code, then save it as a remote. **Learn New Remote** can now save what
  it reads.
- **Wi-Fi Drop Box** (Wi-Fi > Drop Box): the M1 opens its own Wi-Fi network;
  join it from any phone or laptop and open 192.168.4.1 to download or upload
  files on the SD card. No app needed.
- **Send to M1:** in the Archive (home screen Down), hold OK on a file and pick
  **Send to M1** to send it to another M1 nearby over Bluetooth. It lands in
  `received/` on the other M1's SD card. The other M1 only needs Bluetooth on
  and its home screen showing.

## What's here

| File | What it is |
|------|------------|
| `m1sd52/m1sd52.bin` | M1 main firmware (current build). |
| `m1sd52/m1sd52_sd_apps.zip` | SD-card apps for this build (`apps_m1/` folder). |
| `c6-flip/C6flip.bin` | ESP32-C6 radio-chip firmware. |
| `c6-flip/C6flip.md5` | Checksum the M1 checks `C6flip.bin` against. |
| `app/FlipperM1.apk` | The Android companion app. |
| `latest.json` | Versions, paths and checksums of the current release (the app reads it). |
| `m1sd44/` ... `m1sd50/` | Older builds, kept as fallbacks. |

## Checksums

All checksums are in [`latest.json`](latest.json). To check a download:

```sh
sha256sum m1sd52/m1sd52.bin           # 7dd6459b0b6f4e8e84f66714939223f21e46796a586d5c17e943a68aeb94c7a5
sha256sum m1sd52/m1sd52_sd_apps.zip   # 26d797ea55aeefbc0bf7ff0bf3122ef2549cf526901a6d6ee9028a185aa9f4d5
md5sum    c6-flip/C6flip.bin          # 0f068ce7d6f6a9aec4b85421b7e54772 (same as C6flip.md5)
```
