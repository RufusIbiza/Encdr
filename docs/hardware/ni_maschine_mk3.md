# NI Maschine Mk3 Hardware Reference

## Overview

| Property     | Value                                              |
| ------------ | -------------------------------------------------- |
| Manufacturer | Native Instruments                                 |
| Product      | Maschine Mk3                                       |
| VID:PID      | `0x17cc:0x1600`                                    |
| USB Speed    | High Speed (480 Mbps)                              |
| Interfaces   | 2 (control on interface 4 + screen on interface 5) |
| Screens      | 2x 480 x 272, BGR565 big-endian (left and right)   |

The Maschine Mk3 is a pad-based production controller with two 4.3" color displays, eight touch-sensitive rotary encoders, a large main encoder with directional buttons, 16 velocity-sensitive RGB pads in a 4x4 grid, group selectors A-H, a capacitive touchstrip, transport controls, and extensive mode/navigation buttons.

---

## Getting Started

Because the Mk3 exposes its controls and screens on two completely separate USB interfaces, it requires some special setup compared to other controllers.

### Linux Requirements

The Linux HID subsystem will automatically claim the Mk3's control interface. Before `encdr` can communicate with the device, this kernel driver must be detached.

1. **Udev Rules (Required):** You must have a `udev` rule to allow your user account to access the USB device, otherwise `encdr` will fail with permission errors.
   Create a file `/etc/udev/rules.d/99-ni-controllers.rules`:
   ```bash
   SUBSYSTEM=="usb", ATTR{idVendor}=="17cc", MODE="0666"
   ```
   Then reload the rules:
   ```bash
   sudo udevadm control --reload-rules && sudo udevadm trigger
   ```
2. **Automatic Detachment:** `encdr` uses a `detach_kernel_driver` quirk specifically for this device. As long as the `udev` rule is in place, `encdr` will automatically detach the kernel driver and claim the interface for you.

### Windows & macOS: NI Hardware Service & Instance Switching

On **Windows** and **macOS**, the Maschine Mk3 works alongside Native Instruments' background services (`NIHardwareService` on Windows, `NIHardwareAgent` / `NIHostIntegrationAgent` on macOS) without Zadig or stopping NI services:
- **Control Interface (Interface 4)**: Opened through the OS HID stack (`hidapi`). Zero-padded 64-byte OS HID input reports are automatically matched to the 42-byte buttons report.
- **Screen Interface (Interface 5)**: Configured with `quirks.ni_service` (`product_id: "0x1600"`, `screen_interface: "screen"`). When the raw USB interface is held by NI's driver or service (or `ENCDR_FORCE_SERVICE=1` is set), Encdr routes full and partial screen blits through the NI hardware service (named pipes on Windows, Core Foundation message ports on macOS).
- **Instance Button Hand-off**: Pressing the physical **Instance** (`Shift + Plug-in`) button switches hardware ownership between NI software (e.g. Maschine 3) and Encdr. While NI software owns the hardware (`Encdr::has_control` is `false`), Encdr emits release events for any held inputs, suppresses further input events, and pauses screen/LED writes while retaining state; when control returns to Encdr, both screens are redrawn in full, all LEDs are restored, and inputs resume without encoder jumps.

### Running the Examples

To verify everything is working, run the Mk3 screen test or partial-blit test examples:

```bash
cargo run -p encdr-examples --bin mk3_screen_test
cargo run -p encdr-examples --bin mk3_partial_test -- 15
```

---

## Physical Layout

```
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│  [Channel] [Plugin]  [Top1][Top2][Top3][Top4][Top5][Top6][Top7][Top8]   │
│  [Arranger][Mixer ]                                                      │
│  [Browser] [Sampling]                                                    │
│                                                                          │
│  ┌───────────────────────┐  ┌───────────────────────┐                   │
│  │                       │  │                       │                    │
│  │     LEFT SCREEN       │  │     RIGHT SCREEN      │    [◄] [▲] [►]   │
│  │      480 x 272        │  │      480 x 272        │        (Main)     │
│  │                       │  │                       │        [▼]        │
│  └───────────────────────┘  └───────────────────────┘                   │
│  (enc1) (enc2) (enc3) (enc4) (enc5) (enc6) (enc7) (enc8)              │
│                                                                          │
│  [◄Left ] [◄Right]  [Notes]  [Volume] [Swing] [Tempo]                  │
│  [File  ] [Settings]                                                     │
│  [Auto  ] [Macro   ]                                                     │
│                                                                          │
│  [NoteRpt] [Lock]  [PadMode] [Keyboard] [Chords] [Step]                │
│  [Pitch]   [Mod]   [FixdVel] [Scene]    [Pattern][Events]              │
│  [Perform]         [Variation][Duplicate][Select] [Solo] [Mute]         │
│                                                                          │
│  ═══════════════════ TOUCHSTRIP ═══════════════════                      │
│                                                                          │
│  [Grp A] [Grp B] [Grp C] [Grp D]                                       │
│  [Grp E] [Grp F] [Grp G] [Grp H]                                       │
│                                                                          │
│  [Pad13] [Pad14] [Pad15] [Pad16]   [Restart] [Erase] [Tap] [Follow]   │
│  [Pad 9] [Pad10] [Pad11] [Pad12]   [Play]    [Rec]   [Stop]           │
│  [Pad 5] [Pad 6] [Pad 7] [Pad 8]                                       │
│  [Pad 1] [Pad 2] [Pad 3] [Pad 4]   [Shift]                            │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## USB Interfaces

| Interface | ID        | Number | Endpoint In        | Endpoint Out       | Type                                |
| --------- | --------- | ------ | ------------------ | ------------------ | ----------------------------------- |
| Control   | `control` | 4      | `0x83` (interrupt) | `0x03` (interrupt) | Buttons, encoders, touchstrip, LEDs |
| Screen    | `screen`  | 5      | —                  | `0x04` (bulk)      | Screen pixel data                   |

**Quirk: `dual_handle`** — The Mk3 requires separate USB interface handles (one per interface). Both are claimed from the same USB device.

**Quirk: `detach_kernel_driver`** — On Linux, the HID kernel driver must be detached before claiming the interface.

**Quirk: `ni_service`** (`product_id: "0x1600"`, `screen_interface: "screen"`) — On Windows and macOS, when raw USB interface 5 cannot be claimed directly (or `ENCDR_FORCE_SERVICE=1` is set), Encdr routes screen blits through the NI hardware service and tracks instance-button ownership hand-offs (`Encdr::has_control`).

---

## Input Controls

The Mk3 sends two packet types on the control interface, discriminated by size:

### Buttons Packet (32 bytes)

Sent on the control interface interrupt endpoint when any button, touch sensor, encoder, or touchstrip state changes.

#### Buttons (63 total)

| Name                 | Byte | Mask   | Description                             |
| -------------------- | ---- | ------ | --------------------------------------- |
| `channel`            | 1    | `0x01` | Channel button (left column)            |
| `plugin`             | 1    | `0x02` | Plugin button (right column)            |
| `arranger`           | 1    | `0x04` | Arranger button (left column)           |
| `mixer`              | 1    | `0x08` | Mixer button (right column)             |
| `browser`            | 1    | `0x10` | Browser button (left column)            |
| `sampling`           | 1    | `0x20` | Sampling button (right column)          |
| `arrow_left`         | 1    | `0x40` | Left arrow button (left column)         |
| `arrow_right`        | 1    | `0x80` | Right arrow button (right column)       |
| `file`               | 2    | `0x01` | File button (left column)               |
| `settings`           | 2    | `0x02` | Settings button (right column)          |
| `auto`               | 2    | `0x04` | Auto button (left column)               |
| `macro`              | 2    | `0x08` | Macro button (right column)             |
| `top_0`              | 2    | `0x10` | Top button 1 (leftmost, above screens)  |
| `top_1`              | 2    | `0x20` | Top button 2                            |
| `top_2`              | 2    | `0x40` | Top button 3                            |
| `top_3`              | 2    | `0x80` | Top button 4                            |
| `top_4`              | 3    | `0x01` | Top button 5                            |
| `top_5`              | 3    | `0x02` | Top button 6                            |
| `top_6`              | 3    | `0x04` | Top button 7                            |
| `top_7`              | 3    | `0x08` | Top button 8 (rightmost, above screens) |
| `encoder_main_press` | 3    | `0x10` | Main encoder push                       |
| `encoder_main_up`    | 3    | `0x20` | Main encoder D-pad up                   |
| `encoder_main_down`  | 3    | `0x40` | Main encoder D-pad down                 |
| `encoder_main_left`  | 3    | `0x80` | Main encoder D-pad left                 |
| `encoder_main_right` | 4    | `0x01` | Main encoder D-pad right                |
| `notes`              | 4    | `0x02` | Notes button                            |
| `volume`             | 4    | `0x04` | Volume button                           |
| `swing`              | 4    | `0x08` | Swing button                            |
| `tempo`              | 4    | `0x10` | Tempo button                            |
| `note_repeat`        | 4    | `0x20` | Note Repeat button                      |
| `lock`               | 4    | `0x40` | Lock button                             |
| `pitch`              | 4    | `0x80` | Pitch button                            |
| `mod`                | 5    | `0x01` | Mod button                              |
| `perform`            | 5    | `0x02` | Perform button                          |
| `pad_mode`           | 5    | `0x04` | Pad Mode button                         |
| `keyboard`           | 5    | `0x08` | Keyboard button                         |
| `chords`             | 5    | `0x10` | Chords button                           |
| `step`               | 5    | `0x20` | Step button                             |
| `fixed_vel`          | 5    | `0x40` | Fixed Velocity button                   |
| `scene`              | 5    | `0x80` | Scene button                            |
| `pattern`            | 6    | `0x01` | Pattern button                          |
| `events`             | 6    | `0x02` | Events button                           |
| `variations`         | 6    | `0x04` | Variations button                       |
| `duplicate`          | 6    | `0x08` | Duplicate button                        |
| `select`             | 6    | `0x10` | Select button                           |
| `solo`               | 6    | `0x20` | Solo button                             |
| `mute`               | 6    | `0x40` | Mute button                             |
| `group_a`            | 6    | `0x80` | Group A selector                        |
| `group_b`            | 7    | `0x01` | Group B selector                        |
| `group_c`            | 7    | `0x02` | Group C selector                        |
| `group_d`            | 7    | `0x04` | Group D selector                        |
| `group_e`            | 7    | `0x08` | Group E selector                        |
| `group_f`            | 7    | `0x10` | Group F selector                        |
| `group_g`            | 7    | `0x20` | Group G selector                        |
| `group_h`            | 7    | `0x40` | Group H selector                        |
| `restart`            | 7    | `0x80` | Restart transport                       |
| `erase`              | 8    | `0x01` | Erase button                            |
| `tap`                | 8    | `0x02` | Tap tempo button                        |
| `follow`             | 8    | `0x04` | Follow button                           |
| `play`               | 8    | `0x08` | Play transport                          |
| `rec`                | 8    | `0x10` | Record transport                        |
| `stop`               | 8    | `0x20` | Stop transport                          |
| `shift`              | 8    | `0x40` | Shift modifier                          |

#### Touch Sensors (9 total)

Touch sensors emit `Event::Touch` with `touched: bool`.

| Name                 | Byte | Mask   | Description            |
| -------------------- | ---- | ------ | ---------------------- |
| `encoder_main_touch` | 9    | `0x01` | Main encoder touch     |
| `encoder_touch_0`    | 9    | `0x02` | Screen encoder 1 touch |
| `encoder_touch_1`    | 9    | `0x04` | Screen encoder 2 touch |
| `encoder_touch_2`    | 9    | `0x08` | Screen encoder 3 touch |
| `encoder_touch_3`    | 9    | `0x10` | Screen encoder 4 touch |
| `encoder_touch_4`    | 9    | `0x20` | Screen encoder 5 touch |
| `encoder_touch_5`    | 9    | `0x40` | Screen encoder 6 touch |
| `encoder_touch_6`    | 9    | `0x80` | Screen encoder 7 touch |
| `encoder_touch_7`    | 10   | `0x01` | Screen encoder 8 touch |

#### Encoders (9 total)

##### Main Encoder (1)

Notched push-encoder with 4-bit wraparound counter. Emits `Event::Encoder` with `delta: i32` (typically +1 or -1).

| Name           | Byte | Bits | Bit Offset | Encoding |
| -------------- | ---- | ---- | ---------- | -------- |
| `encoder_main` | 11   | 4    | 0          | `wrap16` |

##### Screen Encoders (8)

Smooth, touch-sensitive encoders below the screens. Emit `Event::EncoderFine` with `delta: f32` (high resolution, scaled by 1000.0).

| Name               | Bytes    | Encoding   | Scale  |
| ------------------ | -------- | ---------- | ------ |
| `screen_encoder_0` | [12, 13] | `signed16` | 1000.0 |
| `screen_encoder_1` | [14, 15] | `signed16` | 1000.0 |
| `screen_encoder_2` | [16, 17] | `signed16` | 1000.0 |
| `screen_encoder_3` | [18, 19] | `signed16` | 1000.0 |
| `screen_encoder_4` | [20, 21] | `signed16` | 1000.0 |
| `screen_encoder_5` | [22, 23] | `signed16` | 1000.0 |
| `screen_encoder_6` | [24, 25] | `signed16` | 1000.0 |
| `screen_encoder_7` | [26, 27] | `signed16` | 1000.0 |

#### Touchstrip (1 slider + 1 touch)

The touchstrip is a horizontal capacitive strip. It emits both a position slider and a touch event. Touch is detected as the 16-bit position value being non-zero.

| Name               | Type            | Bytes    | Description                             |
| ------------------ | --------------- | -------- | --------------------------------------- |
| `touchstrip_touch` | `Event::Touch`  | [30, 31] | Multi-byte touch (value > 0)            |
| `touchstrip`       | `Event::Slider` | [30, 31] | Position, normalized 0.0-1.0 (max 1024) |

Emits `Event::Slider` with `value: f32` normalized 0.0-1.0.

### Pads Packet (Report 0x02, 128 bytes, double-pumped)

The 16 velocity-sensitive pads transmit pressure and hit events in Report ID `0x02` on the control interface (64 bytes, or 128 bytes "double-pumped").

A 128-byte packet is **two independent 64-byte sub-messages** ("Set A" = bytes `[0..64)`, "Set B" = bytes `[64..128)`), each starting with its own leading marker byte (also `0x02`) followed by a dynamic stream of 3-byte hit/pressure event tuples:

- **Byte `1 + 3n` (relative to the start of the 64-byte set):** Pad Index `0..15`. End of this set's tuple list is signaled by **all three** bytes of a tuple being zero (`pad_index == 0 && d1 == 0 && d2 == 0`). A 2-byte check (`pad_index == 0 && d1 == 0`) is insufficient: hardware pad index 0 (`pad_13`) can legitimately send `d1 == 0x00` as part of a real low-pressure event, so `d2` must also be checked or that event is misread as end-of-list and the rest of the set is silently dropped.
- **Byte `2 + 3n`:** `d1`. Lower 4 bits: high 4 bits of a 12-bit pressure reading. Upper 4 bits: an event-type tag (see table below).
- **Byte `3 + 3n`:** `d2`, the low 8 bits of the 12-bit pressure reading.

`pressure_raw = ((d1 & 0xf) << 8) | d2` (12-bit, 0..4095). This formula and the 3-byte tuple layout match both [openAV/Ctlra's `ni_maschine_mk3_pads_decode_set`](https://github.com/openAVproductions/openAV-Ctlra/blob/master/ctlra/devices/ni_maschine_mk3.c) and NI's own official decoder.

`encdr` does **not** apply one flat threshold to every tuple — it dispatches on the event-type tag in `d1`'s upper 4 bits, cross-verified against NI's own decoder (Ghidra reverse-engineering of `NIHardwareService.exe`, the Windows service that owns real HID I/O for NI's Maschine 2 app; function `FUN_1400b4df0`):

| Tag    | Name                        | Meaning                                                |
| ------ | --------------------------- | ------------------------------------------------------- |
| `0x00` | `Pad.Switch.Event` (ON)     | Digital switch closure, carries a real pressure value    |
| `0x10` | `Pad.Hit.Event` (ON)        | Strike/velocity event, carries attack pressure           |
| `0x20` | `Pad.Switch.Event` (OFF)    | Explicit release                                         |
| `0x30` | `Pad.Hit.Event` (OFF)       | Explicit release                                         |
| `0x40` | `Pad.Pressure.Event`        | Continuous aftertouch while held                         |

- `0x10` (Hit ON) always transitions to pressed immediately, at any `pressure_raw`.
- `0x20`/`0x30` (explicit OFF) always transition to released immediately, ignoring residual pressure.
- `0x40` (Aftertouch) and `0x00` (Switch ON) both use hysteresis rather than a flat cutoff, since both can carry low-value settling noise as well as real presses: press fires at `pressure_raw >= 32`, release fires at `pressure_raw <= 16` (suppressed for 30ms after a strike, to absorb mechanical rebound), and values in the 16..32 deadband while already held retain the pressed state and just update reported pressure.
- Any other tag value is treated as unreachable (Ghidra confirms only these 5 tags exist) and falls back to a flat hysteresis (press `>= 64`, release `<= 48`) as a defensive safety net.

In all ON cases, `pressure = pressure_raw as f32 / 4095.0`. The per-tag hysteresis logic itself is `encdr`-specific — cross-checked against NI's own decoder, not carried over from Ctlra (which uses a flat threshold).

Maschine+ (`0x17cc:0x1820`) and Maschine Studio (`0x17cc:0x1300`) appear to route pad events through the same shared, non-PID-gated dispatcher in `NIHardwareService.exe` as the Mk3 — consistent with these three sharing a pad protocol (the Mk2 is confirmed structurally different: a separate report format entirely — see `docs/hardware/ni_maschine_mk2.md`). `encdr`'s pad parser does not branch on PID for this logic, so it should already be structurally reusable if/when Maschine+/Studio descriptors are added — unconfirmed against real hardware, and out of scope until those descriptors exist.

**Both sets must be decoded**, in order (A then B), carrying pad state forward from A into B. NI's firmware sometimes reports a pad's release only in Set B — for example, a real capture showed Set A still reporting a pad held (`d1=0x41 d2=0x75`, pressure 373) in the same packet where Set B reported it released (`d1=0x30 d2=0x00`, pressure 0). Scanning only Set A would silently drop that release, leaving the pad's LED and on-screen state stuck.

#### Hardware Pad Index to Name Mapping

Native Instruments hardware indexes pads row-major from top-left to bottom-right:

| Hardware Index | Pad Name | Grid Position               |
| -------------- | -------- | --------------------------- |
| 0              | `pad_13` | Row 1, Col 1 (top-left)     |
| 1              | `pad_14` | Row 1, Col 2                |
| 2              | `pad_15` | Row 1, Col 3                |
| 3              | `pad_16` | Row 1, Col 4 (top-right)    |
| 4              | `pad_9`  | Row 2, Col 1                |
| 5              | `pad_10` | Row 2, Col 2                |
| 6              | `pad_11` | Row 2, Col 3                |
| 7              | `pad_12` | Row 2, Col 4                |
| 8              | `pad_5`  | Row 3, Col 1                |
| 9              | `pad_6`  | Row 3, Col 2                |
| 10             | `pad_7`  | Row 3, Col 3                |
| 11             | `pad_8`  | Row 3, Col 4                |
| 12             | `pad_1`  | Row 4, Col 1 (bottom-left)  |
| 13             | `pad_2`  | Row 4, Col 2                |
| 14             | `pad_3`  | Row 4, Col 3                |
| 15             | `pad_4`  | Row 4, Col 4 (bottom-right) |

`encdr` automatically decodes the event stream into both `Event::Button { name, pressed }` and `Event::Grid { name, index, pressure }`.

**Pedal input:** The Mk3 has a 1/4" pedal jack for sustain. Pedal state is reported in the buttons packet.


---

## LED Output

The Mk3 uses two separate LED output buffers, each sent on the control interface interrupt out endpoint (`0x03`).

### Button LEDs (62 bytes, prefix `0x80`)

Controls backlighting for function, transport, edit, and mode buttons. Each button features two LEDs underneath to provide distinct idle (half-brightness / dim) and active (full bright) visual feedback.

The controller decodes button LED bytes using a linear 7-bit protocol (`0..127`):

| State | Level | Raw Byte | API Constant / Variant | Visual Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Off** | 0% | `0x00` (0) | `LedValue::Off` / `LedValue::OFF` | LEDs off |
| **Backlight** | Backlight | `0x09` (9) | `LedValue::Backlight` / `LedValue::BACKLIGHT` | Subtle backlight illumination |
| **Dim** | Idle / dim | `0x22` (34) | `LedValue::Dim` / `LedValue::DIM` | Idle illumination |
| **Bright** | Active state | `0x7F` (127) | `LedValue::Bright` / `LedValue::BRIGHT` | Active state illumination |

#### Hardware Encoding Details
- **Linear 7-Bit Active-High Comparator:** The hardware uses a 7-bit scale (`0..127`):
  - Backlight $\rightarrow 0\text{x}09 = 9$ (`LedValue::Backlight`)
  - Dim (idle) $\rightarrow 0\text{x}22 = 34$ (`LedValue::Dim`)
  - Bright (active) $\rightarrow 0\text{x}7\text{F} = 127$ (`LedValue::Bright`)
  - Always use `LedValue::Backlight`, `LedValue::Dim`, `LedValue::Bright`, or direct `LedValue::Single(val)`.

#### Sampling Button and 4D Encoder Direction LEDs (Palette LEDs)
`sampling`, `encoder_up`, `encoder_left`, `encoder_right` and `encoder_down` are `indexed` LEDs: the byte is a palette value, not a PWM level. See the [NI LED Colour Palette](../ni_palette.md) for every byte from 0 to 127.

The white levels run 69, 68, 70, 71 from dimmest, so the descriptor sets `backlight_value` 69, `dim_value` 70 and `bright_value` 71 for these five LEDs.

| Name            | Offset | Type      | Description                     |
| --------------- | ------ | --------- | ------------------------------- |
| `channel`       | 0      | `single`  | Channel button                  |
| `plugin`        | 1      | `single`  | Plugin button                   |
| `arranger`      | 2      | `single`  | Arranger button                 |
| `mixer`         | 3      | `single`  | Mixer button                    |
| `browser`       | 4      | `single`  | Browser button                  |
| `sampling`      | 5      | `indexed` | Sampling button                 |
| `arrow_left`    | 6      | `single`  | Left arrow button               |
| `arrow_right`   | 7      | `single`  | Right arrow button              |
| `file`          | 8      | `single`  | File button                     |
| `settings`      | 9      | `single`  | Settings button                 |
| `auto`          | 10     | `single`  | Auto button                     |
| `macro`         | 11     | `single`  | Macro button                    |
| `top_1`         | 12     | `single`  | Top button 1 (leftmost)         |
| `top_2`         | 13     | `single`  | Top button 2                    |
| `top_3`         | 14     | `single`  | Top button 3                    |
| `top_4`         | 15     | `single`  | Top button 4                    |
| `top_5`         | 16     | `single`  | Top button 5                    |
| `top_6`         | 17     | `single`  | Top button 6                    |
| `top_7`         | 18     | `single`  | Top button 7                    |
| `top_8`         | 19     | `single`  | Top button 8 (rightmost)        |
| `volume`        | 20     | `single`  | Volume button                   |
| `swing`         | 21     | `single`  | Swing button                    |
| `note_repeat`   | 22     | `single`  | Note Repeat button              |
| `tempo`         | 23     | `single`  | Tempo button                    |
| `lock`          | 24     | `single`  | Lock button                     |
| `pitch`         | 25     | `single`  | Pitch button                    |
| `mod`           | 26     | `single`  | Mod button                      |
| `perform`       | 27     | `single`  | Perform button                  |
| `notes`         | 28     | `single`  | Notes button                    |
| `group_a`       | 29     | `indexed` | Group A button                  |
| `group_b`       | 30     | `indexed` | Group B button                  |
| `group_c`       | 31     | `indexed` | Group C button                  |
| `group_d`       | 32     | `indexed` | Group D button                  |
| `group_e`       | 33     | `indexed` | Group E button                  |
| `group_f`       | 34     | `indexed` | Group F button                  |
| `group_g`       | 35     | `indexed` | Group G button                  |
| `group_h`       | 36     | `indexed` | Group H button                  |
| `restart`       | 37     | `single`  | Restart button                  |
| `erase`         | 38     | `single`  | Erase button                    |
| `tap`           | 39     | `single`  | Tap button                      |
| `follow`        | 40     | `single`  | Follow button                   |
| `play`          | 41     | `single`  | Play button                     |
| `rec`           | 42     | `single`  | Rec button                      |
| `stop`          | 43     | `single`  | Stop button                     |
| `shift`         | 44     | `single`  | Shift button                    |
| `fixed_vel`     | 45     | `single`  | Fixed Velocity button           |
| `pad_mode`      | 46     | `single`  | Pad Mode button                 |
| `keyboard`      | 47     | `single`  | Keyboard button                 |
| `chords`        | 48     | `single`  | Chords button                   |
| `step`          | 49     | `single`  | Step button                     |
| `scene`         | 50     | `single`  | Scene button                    |
| `pattern`       | 51     | `single`  | Pattern button                  |
| `events`        | 52     | `single`  | Events button                   |
| `variations`    | 53     | `single`  | Variations button               |
| `duplicate`     | 54     | `single`  | Duplicate button                |
| `select`        | 55     | `single`  | Select button                   |
| `solo`          | 56     | `single`  | Solo button                     |
| `mute`          | 57     | `single`  | Mute button                     |
| `encoder_up`    | 58     | `indexed` | 4D encoder direction LED, up    |
| `encoder_left`  | 59     | `indexed` | 4D encoder direction LED, left  |
| `encoder_right` | 60     | `indexed` | 4D encoder direction LED, right |
| `encoder_down`  | 61     | `indexed` | 4D encoder direction LED, down  |

Offsets are relative to the first byte after the `0x80` prefix, as in [`ni_maschine_mk3.json`](../../encdr/descriptors/ni_maschine_mk3.json).

`single` LEDs take a brightness level. `indexed` LEDs (`sampling`, `group_a`–`group_h` and the 4D encoder direction LEDs) take an [NI palette byte](../ni_palette.md); setting them via `LedValue::Rgb { r, g, b }` maps to the closest palette colour.

### Pad & Touchstrip LEDs (prefix `0x81`)

Report `0x81` controls the 25 touchstrip LEDs and 16 RGB Pad LEDs. The report payload is 41 bytes long (padded to 80 bytes for interrupt transfer).

- **Offsets 0..24 (25 bytes):** Touchstrip monochrome LED array (left to right, brightness 0-255).
- **Offsets 25..40 (16 bytes):** 16 RGB Pad LEDs (1 byte per pad).

#### Color Encoding (1 Byte per Pad)

Each pad is controlled by a **single byte** that packs the palette color and 2-bit intensity:

- `0x00`: Pad LED off
- **Bits 7..2:** Palette color ID (`1..17`, where 1 = Red, 5 = Yellow, 7 = Green, 9 = Cyan, 11 = Blue, 14 = Magenta, 17 = White; full table in [NI LED Colour Palette](../ni_palette.md))
- **Bits 1..0:** Intensity level (`0..3`, where 0 is dimmest and 3 is full brightness)

Formula: `packed_byte = (color_id << 2) | (intensity & 0x03)`

`encdr` natively supports setting pads via either `LedValue::Rgb { r, g, b }` (which automatically computes the closest palette color and intensity) or `LedValue::Single(packed_byte)` for direct hardware register control.

#### Pad LED Offsets and Physical Layout

| Name     | Offset | Hardware Index | Grid Position               |
| -------- | ------ | -------------- | --------------------------- |
| `pad_13` | 25     | 0              | Row 1, Col 1 (top-left)     |
| `pad_14` | 26     | 1              | Row 1, Col 2                |
| `pad_15` | 27     | 2              | Row 1, Col 3                |
| `pad_16` | 28     | 3              | Row 1, Col 4 (top-right)    |
| `pad_9`  | 29     | 4              | Row 2, Col 1                |
| `pad_10` | 30     | 5              | Row 2, Col 2                |
| `pad_11` | 31     | 6              | Row 2, Col 3                |
| `pad_12` | 32     | 7              | Row 2, Col 4                |
| `pad_5`  | 33     | 8              | Row 3, Col 1                |
| `pad_6`  | 34     | 9              | Row 3, Col 2                |
| `pad_7`  | 35     | 10             | Row 3, Col 3                |
| `pad_8`  | 36     | 11             | Row 3, Col 4                |
| `pad_1`  | 37     | 12             | Row 4, Col 1 (bottom-left)  |
| `pad_2`  | 38     | 13             | Row 4, Col 2                |
| `pad_3`  | 39     | 14             | Row 4, Col 3                |
| `pad_4`  | 40     | 15             | Row 4, Col 4 (bottom-right) |


---

## Screens

| Property               | Value                                    |
| ---------------------- | ---------------------------------------- |
| Count                  | 2 (left and right)                       |
| Resolution             | 480 x 272 pixels each                    |
| Pixel Format           | BGR565 big-endian                        |
| Bytes per pixel        | 2                                        |
| Full frame size        | 261,120 bytes (480 * 272 * 2) per screen |
| Interface              | `screen` (interface 5)                   |
| Endpoint               | `0x04` (bulk out)                        |
| Partial update support | Yes                                      |
| Partial X alignment    | 4 pixels                                 |
| Partial Y alignment    | 2 pixels                                 |

### Screen Addressing

Both screens share the same endpoint (`0x04` bulk out on interface 5). The target screen is selected by header byte[2]:

| Screen | Byte[2] Value | Description        |
| ------ | ------------- | ------------------ |
| Left   | `0x00`        | Left 4.3" display  |
| Right  | `0x01`        | Right 4.3" display |

### Full Blit Protocol

A full screen update is sent as:

```
[20-byte header] [261,120 bytes pixel data] [8-byte footer]
```

The header is the same format as the D2, with the addition of the screen index in byte[2]:

Header (left): `84 00 00 60 00 00 00 00 00 00 00 00 01 E0 01 10 00 00 FF 00`
Header (right): `84 00 01 60 00 00 00 00 00 00 00 00 01 E0 01 10 00 00 FF 00`
Footer: `03 00 00 00 40 00 00 00`

### Partial Blit Protocol

Partial updates send only a rectangular region, identical to the D2 protocol but with the screen index in byte[2]:

```
[20-byte header with screen index and coordinates] [region pixel data] [8-byte footer]
```

The header template uses coordinate substitution:
- `{x_hi}`, `{x_lo}` -- X offset (big-endian u16)
- `{y_hi}`, `{y_lo}` -- Y offset
- `{w_hi}`, `{w_lo}` -- Width
- `{h_hi}`, `{h_lo}` -- Height
- `{px_half_hi}`, `{px_half_lo}` -- Half the pixel count (region_w * region_h / 2)

Coordinates must be aligned to 4 pixels horizontally and 2 pixels vertically.

---

## Controls Grouped by Screen Proximity

For building screen UIs, here are the controls physically adjacent to the screens:

### Above the Screens

| Position      | Button  | Screen |
| ------------- | ------- | ------ |
| 1 (far left)  | `top_0` | Left   |
| 2             | `top_1` | Left   |
| 3             | `top_2` | Left   |
| 4             | `top_3` | Left   |
| 5             | `top_4` | Right  |
| 6             | `top_5` | Right  |
| 7             | `top_6` | Right  |
| 8 (far right) | `top_7` | Right  |

### Below the Screens

| Position      | Encoder            | Touch             | Screen |
| ------------- | ------------------ | ----------------- | ------ |
| 1 (far left)  | `screen_encoder_0` | `encoder_touch_0` | Left   |
| 2             | `screen_encoder_1` | `encoder_touch_1` | Left   |
| 3             | `screen_encoder_2` | `encoder_touch_2` | Left   |
| 4             | `screen_encoder_3` | `encoder_touch_3` | Left   |
| 5             | `screen_encoder_4` | `encoder_touch_4` | Right  |
| 6             | `screen_encoder_5` | `encoder_touch_5` | Right  |
| 7             | `screen_encoder_6` | `encoder_touch_6` | Right  |
| 8 (far right) | `screen_encoder_7` | `encoder_touch_7` | Right  |

These are the controls most relevant for screen-interactive UIs, as users expect the on-screen display to reflect what these controls are doing. The first four encoders and top buttons correspond to the left screen; the last four correspond to the right screen.
