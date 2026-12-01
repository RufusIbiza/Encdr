# NI LED Colour Palette

Many colour LEDs on Native Instruments hardware take a single byte that picks one of 17 colours and one of 4 intensities. In an Encdr descriptor these are the `indexed` LEDs.

## Choosing a Colour

```text
byte = (colour_id << 2) | intensity      colour_id 1..17, intensity 0..3, 0 = off
```

```rust
use encdr::LedValue;

// By palette byte: green (colour 7) at intensity 2 = 30
encdr.set_led(device_id, "group_a", LedValue::Single((7 << 2) | 2));

// By RGB: Encdr picks the nearest palette colour (this is byte 31)
encdr.set_led(device_id, "group_a", LedValue::Rgb { r: 0, g: 255, b: 0 });
```

## Palette

The four intensity columns hold the byte to pass to `LedValue::Single`. "RGB match" is the reference colour that `LedValue::to_ni_palette_byte` compares against. "Appearance" is what was seen on the Maschine Mk3 (see [Measurements](#measurements)).

| ID | Name | 0 | 1 | 2 | 3 | Hex | RGB match | Appearance |
| ---: | :--- | ---: | ---: | ---: | ---: | :--- | :--- | :--- |
| | Off | 0 | 1 | 2 | 3 | `00`–`03` | `0, 0, 0` | Off |
| 1 | Red | 4 | 5 | 6 | 7 | `04`–`07` | `255, 0, 0` | Red, more orange at 3 |
| 2 | Orange-Red | 8 | 9 | 10 | 11 | `08`–`0B` | `255, 63, 0` | Orange |
| 3 | Orange | 12 | 13 | 14 | 15 | `0C`–`0F` | `255, 127, 0` | Yellow |
| 4 | Warm Yellow / Amber | 16 | 17 | 18 | 19 | `10`–`13` | `255, 207, 0` | Yellow |
| 5 | Yellow | 20 | 21 | 22 | 23 | `14`–`17` | `255, 255, 0` | Yellow |
| 6 | Lime | 24 | 25 | 26 | 27 | `18`–`1B` | `127, 255, 0` | Lime green |
| 7 | Green | 28 | 29 | 30 | 31 | `1C`–`1F` | `0, 255, 0` | Green |
| 8 | Mint | 32 | 33 | 34 | 35 | `20`–`23` | `0, 255, 127` | Teal, off-white green at 3 |
| 9 | Cyan | 36 | 37 | 38 | 39 | `24`–`27` | `0, 255, 255` | Light blue / aqua, off-white blue at 3 |
| 10 | Sky Blue | 40 | 41 | 42 | 43 | `28`–`2B` | `0, 127, 255` | Indigo, off-white purple at 3 |
| 11 | Blue | 44 | 45 | 46 | 47 | `2C`–`2F` | `0, 0, 255` | Navy blue |
| 12 | Indigo | 48 | 49 | 50 | 51 | `30`–`33` | `63, 0, 255` | Dark purple, pink at 2, off-white purple at 3 |
| 13 | Violet / Purple | 52 | 53 | 54 | 55 | `34`–`37` | `127, 0, 255` | Fuchsia, neon pink at 2, off-white pink at 3 |
| 14 | Magenta / Pink | 56 | 57 | 58 | 59 | `38`–`3B` | `255, 0, 255` | Dark pink, neon pink at 2, off-white pink at 3 |
| 15 | Rose | 60 | 61 | 62 | 63 | `3C`–`3F` | `255, 0, 127` | Dark red, reddish pink at 2 and 3 |
| 16 | Crimson | 64 | 65 | 66 | 67 | `40`–`43` | `255, 0, 63` | Dark red, bright red at 2, reddish orange at 3 |
| 17 | White | 68 | 69 | 70 | 71 | `44`–`47` | `255, 255, 255` | White (see below) |

Within a colour, brightness generally rises from intensity 0 to 3, and at 3 several colours wash out towards white. The hardware appearance differs from the colour's name in places (IDs 3 and 10, for example), so pick by the Appearance column when the exact shade matters.

### White

Bytes 68–127 are all white, repeating the same four levels every four bytes (72 looks like 68, 73 like 69, and so on).

The white levels are **not** in brightness order:

| Dimmest | | | Brightest |
| :---: | :---: | :---: | :---: |
| 69 | 68 | 70 | 71 |

Byte 68 looks as bright as a Maschine Mk3 single-colour button at `LedValue::Single(20)`.

Descriptors can set `backlight_value`, `dim_value` and `bright_value` on an LED so that the named levels follow this order. The Mk3 `sampling` and encoder direction LEDs use 69, 70 and 71. Other `indexed` LEDs default to `Backlight` 68, `Dim` 69, `Bright` 71.

## RGB Conversion

`LedValue::Rgb` on an `indexed` LED goes through `LedValue::to_ni_palette_byte`:

- The colour is the nearest "RGB match" entry after scaling the brightest channel to 255.
- The intensity comes from the brightest channel: 1–31 gives 0, 32–95 gives 1, 96–191 gives 2, 192–255 gives 3.

Because of the white order above, a white `Rgb` value with a brightest channel of 32–95 (byte 69) looks dimmer than one of 1–31 (byte 68).

## Controls That Use the Palette

| Device | `indexed` LEDs |
| :--- | :--- |
| [Maschine Mk3](hardware/ni_maschine_mk3.md) | `pad_1`–`pad_16`, `group_a`–`group_h`, `sampling`, `encoder_up` / `left` / `right` / `down` |
| [Maschine Plus](hardware/ni_maschine_plus.md) | Pads, group buttons, encoder direction LEDs |
| [Maschine Studio](hardware/ni_maschine_studio.md) | Pads |
| [Maschine Mikro Mk3](hardware/ni_maschine_mikro_mk3.md) | Pads |
| [Maschine Jam](hardware/ni_maschine_jam.md) | Top buttons, 8x8 matrix, group buttons |
| [Traktor Kontrol S4 Mk3](hardware/ni_kontrol_s4_mk3.md) | Pads, wheel colour, wheel rings |
| [Komplete Kontrol Mk2](hardware/ni_komplete_kontrol_mk2.md) | Light Guide key LEDs (same byte format) |

LEDs declared as `rgb` in a descriptor have separate red, green and blue bytes and do not use this palette.

## Measurements

Bytes 0–131 were stepped through one at a time on the Maschine Mk3 `sampling` button. The Mk3 encoder direction LEDs were observed to follow the same sequence in colour and brightness over 0–127. The other devices and controls share the byte format, but their appearance has not been compared against this table.
