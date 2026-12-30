# m1sd47 — STAGED, NOT RELEASED (push held)

Adds Remote Controls (infrared) over the phone link to the M1:
the phone's IR library opens the Infrared app in RPC mode and transmits
signals through the M1's IR LED, mirroring the Flipper Zero.

Before go-live:
1. Flash m1sd47.bin to an M1 and confirm IR actually transmits to a device
   (browse a remote in the app's Tools > Remote Controls, send a button).
2. Verify / regenerate the m1sd47 SD apps zip (the night-shift flash-budget
   change may have altered which apps run from the SD card).
3. Flip latest.json's firmware block to m1sd47 and push.

Validated so far: full phone-link simulator (test_phone_link, 162 + 10 new IR
tests, all pass); clean build; privacy scan clean. IR *emission* needs the
on-device check above (the simulator cannot drive the IR LED from the RPC thread).
