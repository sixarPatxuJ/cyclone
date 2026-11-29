# Cyclone (ZMK Config)
40 key, (10/2)x4, optional split handled in row & column grid wiring. Built on Kailh x Lofree Spectre Switch Line (dimensions to be added).

Handwiring inspiration thanks to ScottoKeebs 
  (https://scottokeebs.com/)
  
Keymap & Keymap layout assistance to nickcoutos 
  Keymap Editor:          https://nickcoutsos.github.io/keymap-editor/
  Keymapp Layout Helper:  https://nickcoutsos.github.io/keymap-layout-tools/

## Branch Note: `feat/pmw3610-trackball`
- **Firmware Recommendation:** Use the `Cyclone.001` branch firmware for daily use until a PMW3610 sensor is physically wired.
- **Operating Without Hardware:** This branch boots and runs the key matrix, USB/BLE, and ZMK Studio normally without a PMW3610 attached (`pmw3610_init` is non-blocking and aborts asynchronously when the sensor self-test fails, with `GPIO_PULL_UP` preventing floating IRQ interrupts). However, keeping `&spi0`, `CONFIG_SPI=y`, `CONFIG_INPUT=y`, and `CONFIG_PMW3610=y` active without the sensor adds unnecessary firmware/power overhead and claims `D0`, `D1`, `D2`, and `P1.01`.
- **Default Pin Mapping (`nice_nano_v2`):**
  - `SCK`: `D0` (`P0.08`)
  - `SDIO`: `D1` (`P0.06`, 3-wire half-duplex MOSI/MISO)
  - `CS`: `D2` (`P0.17`)
  - `MOTION` (IRQ): `P1.01` (`&gpio1 1` mid-board pad)
