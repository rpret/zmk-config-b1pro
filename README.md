# zmk-config-b1pro — Keychron B1 Pro with home row mods

Firmware for **Romas's Keychron B1 Pro (ANSI US, USB PID `0x071a`)** that carries the same home row
mods as his Totem, **in the keyboard itself** — so the layout travels to any host, including the work
laptop over the 2.4 GHz receiver.

## Target

| | |
|---|---|
| Board | `keychron` (nRF52840) |
| Shield | `keychron_b1_usn` — the **b1n** revision; its conf carries `CONFIG_USB_DEVICE_PID=0x071a` and `FW_REV v1.0.2`, which is what the keyboard reports |
| ZMK source | `Keychron/zmk` branch `keychron_bpro` (imported via `config/west.yml`) |
| Container | `zmkfirmware/zmk-build-arm:3.2-branch` → Zephyr 3.2.0 + Zephyr SDK 0.15.2 |

**Not** `keychron_b1_us` — that is PID `0x0711`, the older revision. Do not flash a `b1_us` image to
this board, and note that the community `voltaire-toledo/submod-zmk` releases are `b1_us` builds.

## What differs from stock

`config/keychron_b1_usn.keymap` is the upstream shield keymap (kept verbatim in
`upstream/keychron_b1_usn.shield-original.keymap`) with two changes:

1. a global `&mt` override — `tap-preferred`, `tapping-term-ms = <255>`, `quick-tap-ms = <100>`,
   `global-quick-tap` (the Totem's numbers; stock is 200 ms, which turned relaxed presses into
   modifiers);
2. the home row of **both base layers** (Mac `default_layer` and Win `layer_two`) bound as mod-taps:
   `A`=Ctrl, `S`=Alt, `D`=Shift, `F`=GUI, `J`=GUI, `K`=Shift, `L`=Alt, `;`=Ctrl. `G`/`H` stay plain.

Everything else — media row, Bluetooth profiles, 2.4 GHz, Fn layer, long-press recovery keys — is
untouched.

## 2.4 GHz

2.4 GHz is `CONFIG_ZMK_NRF_24G_ECB=y` in the board defconfig plus the `&out OUT_24G` keys, and the
build applies Keychron's own `patches/0001-esb-nrf-fix.patch` to Zephyr before compiling (USB SOF
accounting, BLE LLL radio ISR, BAS). The workflow fails if that patch does not apply, so a green build
means the 2.4 GHz path is the one Keychron ships. The workflow also prints the `CONFIG_ZMK_NRF_24G*`
values and greps the built devicetree for the radio as evidence in the log.

## Building

Push to `main` (or run the workflow manually). The UF2 lands as an asset on a `build-N` release —
release assets are publicly downloadable, workflow artifacts are not.

## Flashing

Keyboard in **cable** mode, then either

- Keychron Launcher → Firmware Update, or
- copy `zmk.uf2` to the mounted bootloader drive (double-tap the reset/enter-bootloader binding).

Keep the previous image; if the keyboard misbehaves, flashing the stock image restores it.

### The flashing route that actually works on this board (2026-11-29)

1. Hold **`Fn` + `-`** (minus) for ~3 s. (Not F11 — that is volume-down; the bootloader is the `Boot`
   entry on the Fn layer's number row, i.e. the minus key.)
2. The board re-enumerates as `239a:0029 Adafruit Keychron DFU` and a **32 MB `NRF52BOOT`** volume appears.
   On Fedora it is not auto-mounted; `sudo mount /dev/sda /mnt/x`, then `sudo cp zmk.uf2 /mnt/x/`
   (the mount is root-owned, a plain `cp` gets permission denied).
3. It auto-ejects and the keyboard comes back as `3434:071a`.

Before the first flash, the bootloader's own **`CURRENT.UF2`** was copied off as the rollback image
(stock V1.0.2). Keep such a dump: it is the only true way back.

## History

- 2026-11-29 — created. Home row mods had first been written into the keyboard's runtime keymap via
  Keychron Launcher, but the tapping term is compile-time only there (`&mt` 200 ms, no UI or HID field),
  so a relaxed press turned into a modifier while touch-typing. Host-side remapping (kanata) was
  rejected: the layout has to travel with the keyboard.
