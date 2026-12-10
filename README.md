<p align="center">
  <img src="assets/header-logo.png" alt="Encdr Logo" width="500">
</p>

# Encdr

### What is it?

Encdr is a Rust library that allows you to easily add Native Instruments (NI) controller support to your application. It handles all the low-level USB HID communication and screen rendering for you. It also offers additional helper functions for specific hardware features, such as push encoder detection, light rings, and 7-segment LED displays. Although most HID-based NI controllers are supported at this point, adding support for additional controllers just requires creating a new JSON descriptor file and registering it with the descriptor registry. 

Screen output is achieved in one of three ways:
- **Raw pixel data** (the default) — send raw RGBA pixel data, and Encdr will handle the colour space conversion, GPU-accelerated diffing, encoding, and USB transfer.
- **WebView (`encdr-view`)** — use the wgpu-based WebView implementation in the `encdr-view` crate. This allows you to create your screen UI using HTML/CSS/Canvas and let Encdr handle GPU-accelerated rendering to the device screens.
- **Skia 2D Canvas (`encdr-skia`)** — high-performance 2D vector and raster graphics using Google's Skia library (via `skia-safe`) backed by a headless Vulkan Ganesh GPU context. Draw paths, shapes, typography, and visualizers at 60 FPS directly on the GPU with minimal memory overhead and zero browser runtime dependencies.

Inspired by the [openAV-Ctlra](https://github.com/openAVproductions/openAV-Ctlra) C library, reimagined in Rust with data-driven device descriptors, zero-copy I/O, and a GPU-accelerated screen pipeline.

`#NativeInstruments` `#NI`

#### Design Philosophy

1. **Exposes hardware truthfully** — every button, slider, encoder, LED, and screen is enumerated and accessible by name. The consuming app decides what each control does.
2. **Data-driven device definitions** — new devices are added via JSON descriptor files, not Rust code. The descriptor defines USB endpoints, byte-level packet layouts, LED mappings, and screen protocols.
3. **Multi-tier screen pipeline** — choose between raw pixel buffers (`encdr::screen`), offscreen WebViews with HTML/CSS (`encdr-view`), or hardware-accelerated 2D vector drawing with Skia (`encdr-skia`). All paths share the same core GPU compute pipeline (`wgpu` WGSL) for dual-screen splitting, format conversion (RGBA → BGR565-BE), dirty-rect diffing, and partial blit extraction directly in VRAM.
4. **Optimizes for latency** — async USB I/O, lock-free event delivery, GPU-side format conversion, dirty-region-only transfers.

### What can it do?

On its own, nothing. Add a sprinkling of imagination, though, and it allows you to use your NI controller for whatever you can dream up. Here are some ideas: 
- A VJ software controller with cue/master outputs on the dual screens
- A fully integrated DAW controller
- A stream deck with camera angle and screen overlay controls
- A control surface for your smart lights
- Color correction controller for photo/video editing

### What can't it do?

- **iPhone/iPad (iOS/iPadOS) support** — Apple does not allow non-standard USB communication with non-MFi certified devices without custom hardware or driver entitlements, which is outside the scope of this library.
- **Audio interface streaming** — Encdr is strictly a control surface, LED, and display driver library. Audio streaming (inputs, outputs, soundcards) is handled directly by standard OS audio subsystems (ALSA/PipeWire on Linux, CoreAudio on macOS, ASIO/WASAPI on Windows).
- **Native Instruments DAW & library integration** — Encdr is an independent hardware communication layer. While it directly integrates with NI's background service daemons (`NIHostIntegrationAgent` / `NIHardwareService`) on Windows and macOS to drive displays and coordinate hardware hand-off via the controller's instance button on supported devices (Maschine Mk3, Maschine Studio, Maschine Plus), it does not interface with Traktor Pro, Maschine, or Komplete Kontrol application software, project files, or proprietary NKS preset databases. It cannot add functionality to those apps or make them support non-NI hardware.
- **Wireless or Bluetooth operation** — All supported controllers communicate strictly over wired USB.

### How do I install it?

If you're asking this question, Encdr is probably not for you. It's a developer tool, and needs to be compiled into a larger application to be useful. It also requires you to be comfortable with Rust programming (although I've tried to make it as easy to use with AI/LLM coding tools as possible — just point your LLM at [this repository](https://github.com/RufusIbiza/Encdr), and it should be able to guide you through the process of building and running an app).

If you're a developer, you can add it to your project using Cargo:

```bash
cargo add encdr
# Or without wgpu (CPU-only / headless / LED-only builds):
cargo add encdr --no-default-features
```

And additionally, if you want to use the WebView-based screen implementation:
```bash
cargo add encdr-view
```

Or if you want to use the GPU-accelerated Skia 2D canvas renderer:
```bash
cargo add encdr-skia
```
### Platform Prerequisites

#### Linux
- **Build dependencies**: `libudev-dev` for USB access (plus `libwebkit2gtk-4.1-dev` and `libgtk-3-dev` if using `encdr-view`).
- **Non-root USB access**: Install the bundled udev rules ([`assets/50-encdr.rules`](assets/50-encdr.rules)), which grant unprivileged access to all Native Instruments controllers (`VID 0x17cc`) via `uaccess`:
  ```bash
  sudo cp assets/50-encdr.rules /etc/udev/rules.d/
  sudo udevadm control --reload-rules && sudo udevadm trigger
  ```
- **USB transport**: Encdr claims raw USB interfaces directly via `nusb`. To test the OS HID fallback path on Linux, build with `--features hid` and run with `ENCDR_FORCE_HID=1`.

#### macOS
- **Build dependencies**: None — `encdr-view` uses the built-in `WKWebView` automatically.
- **Controls & LEDs**: macOS keeps HID-class interfaces bound to its own driver, so Encdr opens them automatically via the native HID stack (`hidapi` / `IOHIDManager`).
- **Color screens & instance switching**: For **Maschine Mk3 / Plus / Studio**, **Komplete Kontrol S-Series Mk2 (S49/S61/S88)**, and **Traktor Kontrol S8 / S5 / D2 / S4 Mk3**, **keep NI's background hardware services running** (`NIHostIntegrationAgent` / `NIHardwareAgent`). Encdr draws screens directly through them via `CFMessagePort` and supports live hand-off with NI software via the controller's instance button — no driver swaps required.
- **Other controllers**: If an NI background daemon holds a non-HID interface on a controller without a service route, stop/suspend the daemon before running your app. If one interface can't be claimed, Encdr continues with the remaining interfaces rather than exiting.

#### Windows
- **Build dependencies**: None — `encdr-view` uses the built-in WebView2 runtime (included with Windows 10/11).
- **Controls & LEDs**: Windows keeps HID-class interfaces bound to `HidUsb`, so Encdr opens them automatically via the native Windows HID stack (`hidapi`).
- **Color screens & instance switching**: For **Maschine Mk3 / Plus / Studio**, **Komplete Kontrol S-Series Mk2 (S49/S61/S88)**, and **Traktor Kontrol S8 / S5 / D2 / S4 Mk3**, **no Zadig / WinUSB driver swap is needed — keep NI's background hardware services running** (`NIHostIntegrationAgent` / `NIHardwareService`). Encdr routes screen frames through them over named pipes and supports instance-button switching with NI software.
- **Older non-HID controllers (e.g. Maschine Mk1)**: Require a WinUSB driver via Zadig (see the [Maschine Mk1 guide](docs/hardware/ni_maschine_mk1.md) and [Usage Guide](docs/usage.md#platform-prerequisites) for details).

See [docs/usage.md](docs/usage.md#platform-prerequisites) for full platform setup notes.

### How can I support this project? 
- **By contributing code** - Feel free to open an issue or submit a pull request.
- **By contributing time** - If you have a Native Instruments device that isn't supported (or properly tested), providing feedback helps us get to the point where all devices are properly supported and tested. 
- **By contributing money** - Figuring out the screen and communication protocols for all the NI controllers has taken over 2 years by this point. If you'd like to support this project's continued development, you can do so through [Ko-fi](https://ko-fi.com/rufuswhite) or [GitHub Sponsors](https://github.com/sponsors/RufusIbiza/).
- **By contributing stars** - If you like Encdr, please consider giving it a star on GitHub!

### I made something with Encdr, what now?

Awesome! Please share it with the community by posting in the ['Show and Tell'](https://github.com/RufusIbiza/Encdr/discussions/categories/show-and-tell) category in the discussions tab here on GitHub, and I'll include it in the list below!

### Projects made using Encdr
- **[encdr-maschine-bitwig](https://github.com/RufusIbiza/encdr-maschine-bitwig)** - A Bitwig Studio controller script for the Maschine Mk3. My hope is to eventually implement as many of the exposed functions of Bitwig as possible.
- **[S4MK3-HID-MIDI-Bridge](https://github.com/jtoronto/S4MK3-HID-MIDI-BRIDGE)** - Native Instruments S4MK3 HID → MIDI Bridge. Allows use of the S4 mk3 in other DJ software, and comes with a mapping for Algoriddim DJay. 
- **[MaschineDoom](https://github.com/RufusIbiza/MaschineDoom)** - Made so that the answer to the age-old question "can it run Doom" is an emphatic YES.
- **[s8-djay-bridge](https://github.com/DavidMrLane/s8-djay-bridge)** - A macOS background app that brings Traktor Kontrol S8 screens and VU meters to Algoriddim djay Pro, with full display support, live waveforms, library browsing, and Neural Mix stems.

## Quick Start

```rust
use std::time::Duration;
use encdr::{Encdr, EncdrConfig, Event, LedValue};

fn main() {
    let mut encdr = Encdr::new(EncdrConfig::default()).unwrap();
    let ids = encdr.scan().unwrap();
    let events = encdr.events().clone();

    loop {
        while let Ok(event) = events.try_recv() {
            match event {
                Event::DeviceConnected { id, descriptor } => {
                    println!("Connected: {}", descriptor.name);
                }
                Event::Button { device, name, pressed } => {
                    println!("{}: {}", name, if pressed { "ON" } else { "OFF" });
                    // Mirror button state to its LED
                    encdr.set_led(device, name, if pressed {
                        LedValue::Single(127)
                    } else {
                        LedValue::Off
                    });
                }
                Event::Slider { device, name, value } => {
                    println!("{}: {:.2}", name, value);
                }
                _ => {}
            }
        }

        // Send a raw RGBA pixel buffer to the screen
        // (Encdr handles GPU conversion to BGR565, diffing, and USB transfer)
        // encdr.submit_screen(device_id, "main", &rgba_pixels);

        std::thread::sleep(Duration::from_millis(8));
    }
}
```

## Architecture

```mermaid
flowchart TD
    App["Consumer App\n(Bitwig · Custom DAW · VJ · Tool)"]

    subgraph Encdr["Encdr Runtime"]
        subgraph Input["Input Path (Lock-Free)"]
            EventChan["Event Channel\n(crossbeam-channel)"]
            Parser["Packet Parser & State Engines\n(Encoders · Pads · Platters)"]
            Parser --> EventChan
        end

        subgraph LEDs["LED & Feedback"]
            LedEngine["LED & Haptic Builder\n(NI Palette · 7-Seg · Rings · Light Guide)"]
        end

        subgraph Screen["Screen Pipeline"]
            Sources["Screen Sources\n(encdr-view WebView · encdr-skia Vulkan · Raw RGBA)"]
            Gpu["GPU Compute (wgpu) / CPU Fallback\n(BGR565 / Mono / Gray5 · Diff · Dirty Rects)"]
            Rle["Screen Protocol & NI RLE Compression\n(40-80% Bandwidth Reduction · Blit Packets)"]
            Sources --> Gpu --> Rle
        end

        Core["JSON Descriptors & Lifecycle\n(Device Layouts · Hotplug Reconnect · Clean Exit Screensaver)"]
        Transport["Cross-Platform Transport Layer\n(Direct USB via nusb · OS HID via hidapi · NI Service IPC for Win/macOS)"]

        Transport -->|"Input Reports"| Parser
        LedEngine -->|"LED / Haptic Reports"| Transport
        Rle -->|"Compressed Blits"| Transport
        Core -.-> Transport
    end

    subgraph Hardware["Native Instruments Hardware"]
        Controls["Controls & Sensors\n(Buttons · Encoders · Pads · Strips)"]
        Indicators["LEDs & Feedback\n(RGB Pads · Light Guides · Rings · Haptics)"]
        Displays["Displays\n(Dual BGR565 · Grayscale · OLED)"]
    end

    EventChan -->|"Named Events"| App
    App -->|"LED / Haptic State"| LedEngine
    App -->|"HTML · Skia · Pixels"| Sources

    Controls -->|"USB / HID"| Transport
    Transport -->|"USB / HID"| Indicators
    Transport -->|"USB Bulk / NI Service"| Displays
```

## Documentation

### Getting Started with Encdr
- [Quick Start Tutorial](docs/quickstart.md) — step-by-step tutorial with Maschine Mk3 dual-screen walkthrough
- [API Reference](docs/api_reference.md) — complete programmer reference for all types, functions, and methods
- [Usage Guide](docs/usage.md) — comprehensive usage guide
- [Examples Guide](examples/README.md) — complete directory of hardware examples, screen tests, and diagnostic utilities
- [NI LED Colour Palette](docs/ni_palette.md) — every colour and intensity byte for palette-based LEDs on NI hardware
- [Workspace Structure](docs/workspace_structure.md) — layout of crates, device descriptors, examples, and documentation

### Hardware Reference
- [NI Kontrol D2](docs/hardware/ni_kontrol_d2.md)
- [NI Kontrol F1](docs/hardware/ni_kontrol_f1.md)
- [NI Kontrol S2 Mk1](docs/hardware/ni_kontrol_s2_mk1.md)
- [NI Kontrol S2 Mk2](docs/hardware/ni_kontrol_s2_mk2.md)
- [NI Kontrol S4 Mk2](docs/hardware/ni_kontrol_s4_mk2.md)
- [NI Kontrol S4 Mk3](docs/hardware/ni_kontrol_s4_mk3.md)
- [NI Kontrol S5](docs/hardware/ni_kontrol_s5.md)
- [NI Kontrol S8](docs/hardware/ni_kontrol_s8.md)
- [NI Kontrol X1 Mk1](docs/hardware/ni_kontrol_x1_mk1.md)
- [NI Kontrol X1 Mk2](docs/hardware/ni_kontrol_x1_mk2.md)
- [NI Kontrol X1 Mk3](docs/hardware/ni_kontrol_x1_mk3.md)
- [NI Kontrol Z1](docs/hardware/ni_kontrol_z1.md)
- [NI Kontrol Z2](docs/hardware/ni_kontrol_z2.md)
- [NI Maschine Jam](docs/hardware/ni_maschine_jam.md)
- [NI Maschine Mikro Mk1](docs/hardware/ni_maschine_mikro_mk1.md)
- [NI Maschine Mikro Mk2](docs/hardware/ni_maschine_mikro_mk2.md)
- [NI Maschine Mikro Mk3](docs/hardware/ni_maschine_mikro_mk3.md)
- [NI Maschine Mk1](docs/hardware/ni_maschine_mk1.md)
- [NI Maschine Mk2](docs/hardware/ni_maschine_mk2.md)
- [NI Maschine Mk3](docs/hardware/ni_maschine_mk3.md)
- [NI Maschine Plus](docs/hardware/ni_maschine_plus.md)
- [NI Maschine Studio](docs/hardware/ni_maschine_studio.md)
- [NI Komplete Kontrol Mk1](docs/hardware/ni_komplete_kontrol_mk1.md)
- [NI Komplete Kontrol Mk2](docs/hardware/ni_komplete_kontrol_mk2.md)
- [NI Komplete Kontrol Mk3](docs/hardware/ni_komplete_kontrol_mk3.md)

## Supported Hardware

| Device                    | VID:PID           | Status      | Controls                                      | LEDs                                        | Screens           |
| ------------------------- | ----------------- | ----------- | --------------------------------------------- | ------------------------------------------- | ----------------- |
| NI Kontrol D2             | `17cc:1400`       | Implemented | 57 buttons/touches, 6 encoders, 9 sliders     | 8 RGB pads, 5 singles, 2 strips             | 480x272 BGR565    |
| NI Kontrol F1             | `17cc:1120`       | Implemented | 8 buttons, 4 faders, 4 rotary knobs, 1 encoder | 16 RGB matrix pads, 8 singles, 7-seg display | —                 |
| NI Kontrol S2 Mk1         | `17cc:1101`       | Implemented | 34 buttons, 2 jogwheels, 7 encoders, 16 faders/knobs | 8 dual-color pads (G/B), 24 singles, VU meters | — |
| NI Kontrol S2 Mk2         | `17cc:1320`       | Implemented | 38 buttons, 2 jogwheels, 7 encoders, 16 faders/knobs | 8 RGB pads, 20 singles, VU meters           | —                 |
| NI Kontrol S4 Mk2         | `17cc:1310`       | Implemented | 48 buttons, 2 jogwheels, 29 faders/knobs      | 8 RGB pads, 24 singles, VU meters, 2x 2-digit 7-seg | — |
| NI Kontrol S4 Mk3         | `17cc:1720`       | Implemented | 72 buttons, 6 encoders, 2 motorized jogwheels, 28 faders/knobs | 16 RGB pads, 45 singles, 8-seg VU, LED rings, Haptic Drive | 2x 320x240 BGR565 |
| NI Kontrol S5             | `17cc:1420`       | Implemented | 70 buttons/touches, 6 encoders, 21 faders/knobs | 16 RGB pads, 34 singles                     | 2x 480x272 BGR565 |
| NI Kontrol S8             | `17cc:1370`       | Implemented | 114 buttons/encoders, 29 faders/knobs         | 16 RGB pads, 100+ singles, EP0 feature LEDs | 2x 480x272 BGR565 |
| NI Kontrol X1 Mk1         | `17cc:2305`/`1000` | Implemented | 30 buttons, 4 endless encoders, 8 potentiometers | 30 single-color LEDs                        | —                 |
| NI Kontrol X1 Mk2         | `17cc:1220`       | Implemented | 31 buttons, 3 endless encoders, 1 touchstrip, 8 potentiometers | 8 RGB hotcue LEDs, 23 singles, 2x 7-seg displays, 22-seg strip | — |
| NI Traktor Kontrol X1 Mk3 | `17cc:2200`       | Implemented | 21 buttons, 4 encoders, 8 knobs               | 14 singles, 8 RGB hotcues, 2 RGB underglow  | 5x 128x64 1-bit OLED |
| NI Kontrol Z1             | `17cc:1210`       | Implemented | 7 buttons, 2 faders, 1 crossfader, 9 potentiometers, 1 encoder | 7 singles, stereo 7-segment VU meters       | —                 |
| NI Kontrol Z2             | `17cc:1230`       | Implemented | 34 buttons, 3 faders, 10 potentiometers, 3 encoders | 8 RGB cue pads, 26 singles, stereo VU meters, 2x 7-seg displays | — |
| NI Maschine Jam           | `17cc:1500`       | Implemented | 103 buttons, 1 encoder, 8 dual-touch strips   | 64 RGB matrix, 16 RGB buttons, 35 singles, 8x 11-seg strip meters, stereo VU | — |
| NI Maschine Mikro Mk1     | `17cc:1110`       | Implemented | 28 buttons, 1 rotary encoder, 16 velocity/pressure pads | 28 single-color LEDs, 16 single-color pad LEDs | 128x64 1-bit mono |
| NI Maschine Mikro Mk2     | `17cc:1200`       | Implemented | 28 buttons, 1 rotary encoder, 16 velocity/pressure pads | 28 single-color LEDs, 16 RGB pads           | 128x64 1-bit mono |
| NI Maschine Mikro Mk3     | `17cc:1700`       | Implemented | 29 buttons, 1 rotary encoder, 1 Smart Strip, 16 velocity/pressure pads | 29 singles, 16 RGB pads, 25-seg dual LED Smart Strip | 128x32 1-bit OLED |
| NI Maschine Mk1           | `17cc:0808`       | Implemented | 41 buttons, 11 endless knobs, 16 pressure pads | 16 pad LEDs, 41 singles, display backlight  | 2x 255x64 5-bit gray / 1-bit mono |
| NI Maschine Mk2           | `17cc:1140`       | Implemented | 47 buttons, 11 encoders, 16 velocity pads     | 16 RGB pads, 31 singles                     | 2x 256x64 1-bit   |
| NI Maschine Mk3           | `17cc:1600`       | Implemented | 63 buttons, 10 touches, 9 encoders, 1 slider, 16 pads | 16 RGB pads, 62 singles, 1 strip     | 2x 480x272 BGR565 |
| NI Maschine Plus          | `17cc:1820`       | Implemented | 63 buttons, 10 touches, 9 encoders, 1 slider, 16 pads | 16 RGB pads, 62 singles, 1 strip     | 2x 480x272 BGR565 |
| NI Maschine Studio        | `17cc:1300`       | Implemented | 64 buttons, 5 touches, 10 encoders, 16 pads   | 16 RGB pads, 8 RGB groups, stereo meters, 32-seg ring | 2x 480x272 BGR565 |
| NI Komplete Kontrol S-Mk1 | `17cc:1340/50/60/1410` | Implemented | 19 buttons, 8 encoders, 8 touch sensors, 2 touchstrips | 14 singles, Light Guide (25/49/61/88 keys) | 8x 128x32 1-bit OLED |
| NI Komplete Kontrol S-Mk2 | `17cc:1610/20/30` | Implemented | 28 buttons, 9 encoders, pitch/mod wheels, touchstrip | 20 singles, Light Guide (RGB per-key)       | 2x 480x272 BGR565 |
| NI Komplete Kontrol S-Mk3 | `17cc:2100/10/20` | Preliminary | Keybed (49/61/88 keys), 4D encoder, touchstrip, high-res encoders | Light Guide RGB strips, RGB button backlights | Full-color wide LCD |

## Dependencies

| Purpose                 | Crate                      | Why                                      |
| ----------------------- | -------------------------- | ---------------------------------------- |
| USB transport           | `nusb`                     | Pure Rust, async, cross-platform         |
| HID fallback (macOS/Win)| `hidapi`                   | Fallback for OS-bound HID interfaces     |
| NI service (Windows)    | `windows-sys`              | Named pipes to the NI hardware service   |
| NI service (macOS)      | `core-foundation-sys`      | Message ports to the NI hardware service |
| GPU compute             | `wgpu`                     | Format conversion + frame diff shaders   |
| Lock-free channel       | `crossbeam-channel`        | SPSC event delivery                      |
| Descriptor parsing      | `serde` + `serde_json`     | JSON device descriptors                  |
| Pixel buffer utils      | `bytemuck`                 | Zero-copy transmutes                     |
| Logging                 | `tracing`                  | Structured, zero-overhead when disabled  |
| Error handling          | `thiserror`                | Typed errors                             |
| Async executor          | `futures-lite`             | Lightweight internal async               |
| WebView (optional)      | `wry` + `tao`              | Offscreen HTML rendering                 |
| 2D Skia (optional)      | `skia-safe` + `ash`        | GPU-accelerated 2D vector graphics (Vulkan)|
| WebKit snapshot (Linux) | `webkit2gtk` + `cairo-rs`  | Pixel capture via WebKit snapshot        |
| Obj-C bridge (macOS)    | `objc2` + `block2`         | WKWebView `takeSnapshot` pixel capture   |
| COM/WebView2 (Windows)  | `webview2-com` + `windows` | WebView2 `CapturePreview` pixel capture  |
| PNG decode (Windows)    | `png`                      | Decode CapturePreview PNG output to RGBA |

## Changelog

### v0.9.19 (contributed by [aleixjf](https://github.com/aleixjf))
- **Traktor Kontrol D2 Pad RGB Channel Order Fix** (contributed by [@aleixjf](https://github.com/aleixjf) in [#20](https://github.com/RufusIbiza/Encdr/pull/20)):
  - Corrected `pad_1`–`pad_8` LED offsets in `encdr/descriptors/ni_kontrol_d2.json` from BGR (`r: 2, g: 1, b: 0`) to RGB (`r: 0, g: 1, b: 2`, `+3` per pad), fixing swapped red and blue channels on physical D2 hardware.
  - Updated the RGB pad offset table in [`docs/hardware/ni_kontrol_d2.md`](docs/hardware/ni_kontrol_d2.md) and added regression test `d2_pad_leds_are_rgb_order`.

### v0.9.18 (contributed by [DavidMrLane](https://github.com/DavidMrLane))
- **macOS MoltenVK GPU Rendering in `encdr-skia`** (contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#18](https://github.com/RufusIbiza/Encdr/pull/18)):
  - Added macOS fallback loading of `libMoltenVK.dylib` (including Apple Silicon `/opt/homebrew` and Intel `/usr/local` Homebrew paths) in `VulkanContext::new()` when the standard Vulkan loader is unavailable.
  - Enabled `VK_KHR_portability_enumeration` (`ENUMERATE_PORTABILITY_KHR`) and `VK_KHR_portability_subset` extensions when advertised by the Vulkan driver, while preserving automatic CPU rendering fallback if GPU initialization fails.

### v0.9.17 (contributed by [DavidMrLane](https://github.com/DavidMrLane))
- **`Encdr::reassert_led` Forced LED Resend** (contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#17](https://github.com/RufusIbiza/Encdr/pull/17)):
  - Added `Encdr::reassert_led(&self, device_id, name, value)` to queue the matching LED group or HID feature report for resend even when Encdr's cached value is unchanged — useful when hardware toggles an LED independently (such as Traktor Kontrol S8 Direct Thru / standalone mode switches).
  - Preserved duplicate-write suppression for standard `set_led` calls.
  - Documented `reassert_led` in [`docs/api_reference.md`](docs/api_reference.md).

### v0.9.16 (based on hardware findings contributed by [DavidMrLane](https://github.com/DavidMrLane))
- **Traktor Kontrol S8 Mixer VU Meters & Startup Unlock (`ni_kontrol_s8.json`)** (building on hardware findings contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#16](https://github.com/RufusIbiza/Encdr/pull/16), corroborated against `NIHardwareService`):
  - **4× 11-Segment Channel VU Meters**: Added `meter_c` (`offset: 0`), `meter_a` (`offset: 11`), `meter_b` (`offset: 22`), and `meter_d` (`offset: 33`) LED strips to the `mixer` (`0x82`) LED group.
  - **Mixer Status Byte Default**: Added `mixer_status` at payload offset `72` with `"default": 127` (`0x7f`), matching `NIHardwareService`'s mandatory `0x7f` value on every `0x82` flush.
  - **Mixer LED Startup Handshake**: Added `[0xf3, 0x01]` to `quirks.init_writes` on the `control` interface to unlock computer control of the mixer LEDs on connect.
  - Extended `load_builtin_s8_mixer` unit test to verify the meter strips, offset 72 default, and `0xf3` startup write.
- **Documentation Updates**:
  - Documented `quirks.init_writes[].feature_report` in [`docs/api_reference.md`](docs/api_reference.md) and [`docs/usage.md`](docs/usage.md), and updated the `0x82` mixer LED summary table in [`docs/hardware/ni_kontrol_s8.md`](docs/hardware/ni_kontrol_s8.md) to reflect the newly mapped VU meters, `mixer_status` default, and `[0xf3, 0x01]` startup write.

### v0.9.15 (with contributions from [DavidMrLane](https://github.com/DavidMrLane))
- **HID Feature Report Startup Writes** (contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#15](https://github.com/RufusIbiza/Encdr/pull/15)):
  - Added an optional `feature_report: bool` flag (`#[serde(default)]`) to `quirks.init_writes` so descriptors can transmit startup HID feature reports (such as the Kontrol S8 `0xf4` startup report) via the existing HID/USB `SET_REPORT` transport rather than an OUT endpoint.
- **`FontMgr` Re-export in `encdr-skia`** (contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#14](https://github.com/RufusIbiza/Encdr/pull/14)):
  - Re-exported `skia_safe::FontMgr` alongside `Font`, `FontStyle`, and `Typeface` so downstream consumers can look up system fonts directly through `encdr-skia`.
- **Kontrol S8 Hardware-Tested Meter & LED Documentation** (contributed by [@DavidMrLane](https://github.com/DavidMrLane) in [#16](https://github.com/RufusIbiza/Encdr/pull/16)):
  - Documented hardware-verified Kontrol S8 mixer `0x82` short-report channel VU meter ranges (C `0–10`, A `11–21`, B `22–32`, D `33–43`), mixer button LED offsets (`44–53`), deck FX offsets (`24–28`), and loop encoder ring offsets (`60–67`) in [`docs/hardware/ni_kontrol_s8.md`](docs/hardware/ni_kontrol_s8.md).
- **Maschine Mk3 4D Encoder Direction LED Levels**: `encoder_up`, `encoder_left`, `encoder_right` and `encoder_down` follow the same colour and brightness sequence as `sampling` across bytes 0–127, so `ni_maschine_mk3.json` now sets `backlight_value` 69, `dim_value` 70 and `bright_value` 71 on them. `LedValue::Dim` was previously darker than `LedValue::Backlight` on these LEDs.
- **NI LED Colour Palette Reference**: Added [`docs/ni_palette.md`](docs/ni_palette.md), listing every palette byte with its colour name, RGB match and measured appearance. Corrected the colour ID list in the API reference and the magenta ID in the Mk3 hardware doc.

### v0.9.11
- **Maschine Mk3 Sampling Button LED Fix**:
  - **Palette LED, Not PWM**: `sampling` takes an NI packed palette byte (`(colour << 2) | intensity`), so the linear 7-bit levels lit it in colours instead of white. `ni_maschine_mk3.json` now declares it as `indexed`.
  - **Measured White Levels**: The white intensities are not in brightness order on this LED (dimmest first: 69, 68, 70, 71), so the descriptor sets `backlight_value` 69, `dim_value` 70 and `bright_value` 71. `LedValue::Single` now writes a palette byte to this LED; 68 matches a single-colour button at 20.
  - **Per-LED Level Overrides**: `single` and `indexed` LED items accept optional `backlight_value`, `dim_value` and `bright_value`, which take precedence over the group's levels (`single`) or the white palette defaults (`indexed`).
  - Documented the measured values in [`docs/hardware/ni_maschine_mk3.md`](docs/hardware/ni_maschine_mk3.md).

### v0.9.10 (reported, tested, and contributed by [TVBene](https://github.com/TVBene))
- **Komplete Kontrol S-Series Mk2 macOS Service & Descriptor Fixes**:
  - **NI Service Family ID (`0x1610`)**: Updated `quirks.ni_service.product_id` to `0x1610` across `ni_komplete_kontrol_s49_mk2.json`, `ni_komplete_kontrol_s61_mk2.json`, and `ni_komplete_kontrol_s88_mk2.json` (while preserving each model's real top-level USB PID), matching `NIHostIntegrationAgent`'s family registration ID.
  - **Service-First Initialization & Raw USB Skip**: Updated `DeviceHandle::spawn`, `run_device`, and `claim_interface` (`Option<&nusb::Device>`) so service+HID devices on macOS/Windows (when NI background services are running or `ENCDR_FORCE_SERVICE=1` is set) skip opening the raw composite USB device and register the NI-service instance *before* opening the HID control interface and reader — preventing instance ownership changes from silencing HID input.
  - **Physically Verified Input Descriptor**: Added the complete 32-byte control report button map (`auto`, `quantize`, `arp`, `scale`, `loop` renamed from `restart`, `undo`, `shift`, `tempo`, `pattern`, `track`, `key_mode`, `mixer`, `browser`, `instance`, `octave_down`, `octave_up`, `fixed_velocity`), moved `encoder_1`–`encoder_8` into the 32-byte report as 16-bit `wrap1000` `encoder_fine` controls (`bytes: [10, 11]`..`[24, 25]`, `scale: 1000.0`), and cleared the old 8-bit encoder entries from the 51-byte packet (keeping the 51-byte packet entry for pitch/mod/touchstrip data).
  - **Corrected Raw LED Offsets**: Fixed the off-by-one NHL2 button LED offsets (`top_1`–`top_8` at `2..9`, plus corroborated transport, page, browser, mixer, plugin, instance, midi, setup, and fixed-velocity offsets).
  - **`kk_mk2_vegas` & Example Discovery Fixes**: Switched `kk_mk2_vegas` (plus `plus_vegas`, `studio_vegas`, `d2_vegas`, `s4_mk3_vegas`, `s5_vegas`, `s8_vegas`, `kk_mk1_vegas`, and `kk_mk3_vegas`) from a single racy `scan()` to deterministic `wait_for_controller()`, and added `--telemetry-only` to `kk_mk2_vegas` to disable LED animations during hardware testing.
- **Traktor Kontrol D2 Screen Encoder Wrap-Around Fix**:
  - Updated `screen_encoder_1`–`screen_encoder_4` in `ni_kontrol_d2.json` from `signed16` to `wrap1000` (matching their 0..999 ring) to prevent direction-reversal jumps across the boundary.

### v0.9.9
- **Stability, Memory Safety & FFI Hardening**:
  - **Clean-Exit Screensaver & LED Clear Fix**: Separated physical USB disconnect tracking (`physically_disconnected`) from user-initiated shutdown in `device_thread.rs`, fixing a bug where `Encdr::shutdown()` / `Drop` skipped the exit screensaver and LED clear. Added a 2-second timeout with `cancel_all()` on USB OUT transfers so a stalled device cannot deadlock shutdown, and marked `is_connected = false` when `interfaces.is_empty()` exits early.
  - **Skia Drop Order UAF & Vulkan Lifecycle (`encdr-skia`)**: Reordered `surface` before `gpu` in `SkiaScreenView` and `SkiaDualScreenView` so Skia surfaces always drop before `DirectContext` and `VkDevice`. Added `device_wait_idle()` in `VulkanContext::drop` and fixed a `VkInstance` leak on `enumerate_physical_devices()` failure.
  - **Windows & macOS NI Service FFI**: Replaced leaked Windows notification threads and named-pipe `HANDLE`s with a `Drop`-managed `NotificationServer` using `CancelIoEx`, reusable read buffers, and proper `ReadFile` error handling. Added `NULL` checks and `catch_unwind` to macOS `CFMessagePort` callbacks, and `checked_add` bounds checks to wire-length parsing in `ni_service::protocol`.
  - **Control Hand-off & Lock Contention**: Retained submitted frames while `!has_control()` so `ScreenManager` redraws the latest frame when control returns. Released the `devices` write lock before `DeviceHandle::spawn()` in `scan()` and `run_hotplug_monitor()` to prevent stalling other connected controllers.
  - **Input, LED & GPU Safety Fixes**: Fixed `LedBuilder::set` RGB-to-Single brightness (`r.max(g).max(b)`) and `Indexed` default values; fixed 16-bit signed encoder wraparound in `EncoderState::update_signed16`; stopped clamping unnormalized sliders to `1.0` in `PacketParser`; fixed `JogRing::spinner` overflow and `JogWheelTracker` `NaN`/`Inf` poisoning; switched string interning in `DescriptorRegistry` to a global `OnceLock` pool; hashed non-Linux `bus_id()` strings to avoid `DeviceId` collisions; hardened `wgpu` buffer alignment, staging-buffer unmapping, and `on_uncaptured_error` handling; and fixed `encdr-view` mid-capture `frame_ready` races, macOS `autoreleasepool` leaks, and Windows PNG color-type expansion.
- **Speed & Latency Optimizations**:
  - **Fused Single-Submission VRAM-Resident GPU Pipeline**: Kept `prev_frame` permanently resident in VRAM and chained `convert -> diff -> extract_bounds -> prev_frame update` into a single `CommandEncoder` submission and a single `device.poll` (`GpuConvertPipeline::submit_frame_fused`). Static frames read back only 20 bytes (zero pixel copies), partial frames read back only the dirty sub-rectangle, and `diff.wgsl` now uses 256-thread workgroup shared-memory reduction (cutting global atomic contention by 256×). Also rewrote CPU fallback `rgba8_to_bgr565_be` / `rgb8_to_bgr565_be` without per-pixel division/modulo.
  - **Frame Coalescing & Zero-Copy Submission**: Coalesced queued screen frames per screen/dual-screen pair in `run_screens` to eliminate multi-frame queue backlog latency. Added `submit_screen_owned`, `submit_screen_owned_with_format`, `submit_dual_screen_owned`, and `submit_dual_screen_owned_with_format` on `Encdr` and updated `encdr-view` to submit owned buffers without extra copies.
  - **Zero-Allocation Real-Time Input Parsing**: Removed per-packet `Vec` allocations, redundant `Instant::now()` calls, and all `HashMap` lookups from the 1 kHz USB input hot path in `PacketParser` by pre-compiling descriptor items and `&'static str` names.
  - **LED Change Filtering & Lock-Free Flags**: Skipped marking `LedBuilder` dirty on unchanged byte writes to avoid redundant USB OUT flushes, and replaced `Arc<Mutex<bool>>` with `Arc<AtomicBool>` for `frame_ready` across all `encdr-view` backends.
- **Developer Experience, Cargo Features & CI**:
  - **Optional GPU & Vulkan Features**: Added a default-on `gpu` feature to `encdr` (`--no-default-features` drops `wgpu`/`bytemuck` for headless/LED-only builds), fixed the `hid` feature for non-Linux `--all-features` builds, replaced `once_cell` with Rust 2024 `std::sync::LazyLock`, wired the `vulkan` feature in `encdr-skia` to gate `ash` and `skia-safe/vulkan`, and removed unused dependencies from `encdr-view`.
  - **Logging, API Parity & Docs**: Replaced library `println!`/`eprintln!` calls with `tracing`, added `set_device_id()` to `SkiaScreenView`/`SkiaDualScreenView` and `pump_events()` to `DualScreenView`, and replaced hardcoded local `file://` paths in `docs/api_reference.md` with relative links.
  - **Cross-Platform CI & Clippy Hygiene**: Added `.github/workflows/ci.yml` covering Linux, macOS, and Windows across default, `--no-default-features`, and `--all-features`, and resolved all `clippy` warnings across `encdr`, `encdr-view`, and `encdr-skia`.

### v0.9.6 (contributed by [ybelonozhkin](https://github.com/ybelonozhkin))
- **Graceful Disconnect on Full Worker Queues** (contributed by [@ybelonozhkin](https://github.com/ybelonozhkin) in [#11](https://github.com/RufusIbiza/Encdr/pull/11)):
  - Prevented shutdown deadlocks when bounded input, LED, or screen command queues are full by closing the sender channel (`signal_disconnect`), ensuring worker threads drain pending commands and exit cleanly.
  - Added regression test `disconnect_wakes_full_worker_queues`.
- **Packed Monochrome & Grayscale Dual-Screen Splitting** (contributed by [@ybelonozhkin](https://github.com/ybelonozhkin) in [#13](https://github.com/RufusIbiza/Encdr/pull/13)):
  - Added `split_dual_frame` to properly split native 1bpp monochrome (`PixelFormat::Mono`, e.g., Maschine Mk2) and 5-bit grayscale (`PixelFormat::St7529Gray5`, e.g., Maschine Mk1) dual-screen frames, including bit/word repacking when screen boundaries cross packing groups and strict format validation.
  - Fixed `ScreenDesc::byte_size()` for `PixelFormat::Mono` to account for row-end byte padding (`width.div_ceil(8) * height`).
  - Added unit tests `split_native_maschine_frames` and `split_packed_frames_inside_a_group`.
- **Maschine Mikro Mk3 Vegas Example Discovery Fix** (contributed by [@ybelonozhkin](https://github.com/ybelonozhkin) in [#12](https://github.com/RufusIbiza/Encdr/pull/12)):
  - Updated `mikro_mk3_vegas` to check `encdr.connected_devices()` after `scan()`, fixing a race condition where the background hotplug thread connected the controller before `scan()` ran.

### v0.9.5 (contributed by [demastri](https://github.com/demastri))
- **Maschine Mk1 Windows Support & Hardware Documentation** (contributed by [@demastri](https://github.com/demastri) in [#9](https://github.com/RufusIbiza/Encdr/pull/9), closing [#8](https://github.com/RufusIbiza/Encdr/issues/8)):
  - **Windows Setup Guide**: Added detailed Windows setup instructions for the original non-HID Maschine Mk1 (`0x17cc:0x0808`) using WinUSB via Zadig, noting reversibility through Device Manager and coexistence with NI background helper processes.
  - **Hardware Characteristics & Measurements**: Documented 7-bit display backlight behavior (`0..127`), pad LED brightness ceiling (~100), usable grayscale levels (13–14 distinguishable shades), pad strike velocity dynamics (~3 ms peak detection window), and visible display column boundaries.
  - **Demo Connection Race Fix**: Updated `mk1_vegas` to use `wait_for_controller`, resolving a connection race where background hotplug threads claimed the Mk1 before a bare `scan()` completed.
  - **LED Unmasked Transmission Test**: Added unit test `single_values_reach_the_wire_unmasked` confirming unmasked 8-bit LED values (`0..=255`) reach the wire byte-for-byte.
  - **Quickstart Documentation**: Added Windows guidance for non-HID controllers in `docs/quickstart.md`.

### v0.9.4 (contributed by [nans1906](https://github.com/nans1906))
- **Maschine Mk2 Master Volume Encoder & Display Encoder Mapping Fix** (reported and investigated by [@nans1906](https://github.com/nans1906) in [#5](https://github.com/RufusIbiza/Encdr/issues/5)):
  - **Sizing & Collision Resolution**: Corrected Report `0x01` input packet size from 24 to 25 bytes.
  - **Master Volume Encoder**: Added `volume_encoder` at Byte 8 (`wrap16`, 4-bit nibble relative encoder), eliminating event overlap and value collision with display encoders.
  - **Screen Encoders Alignment**: Shifted `screen_encoder_1` through `screen_encoder_8` from bytes `[8, 9]..[22, 23]` to bytes `[9, 10]..[23, 24]` (`wrap16_wide`) to align with hardware wire reports.
  - **Transport Button Bitmask**: Corrected Byte 5 transport button bit order (`restart`, `step_left`, `step_right`, `grid`, `play`, `rec`, `erase`, `shift`) to match physical controller layout.
  - Added regression test `test_maschine_mk2_button_and_encoder_parsing` verifying independent operation of `volume_encoder`, `screen_encoder_1`, and transport buttons.

### v0.9.2 (contributed by [ybelonozhkin](https://github.com/ybelonozhkin))
- **Maschine Mikro Mk3 Controls, Unified LEDs & OLED Frame Protocol** (analyzed, measured, and contributed by [@ybelonozhkin](https://github.com/ybelonozhkin) in [#7](https://github.com/RufusIbiza/Encdr/pull/7)):
  - **Accurate Control Mappings & Sizing**: Corrected input packet size to 64 bytes (Report `0x01`), fixing dropped controls on raw USB reads. Accurately mapped all 40 buttons across bytes 1–5, encoder rotation at byte 7 (`wrap16`), encoder press, and capacitive touch.
  - **Smart Strip Dual-Contact Tracking**: Integrated touchstrip positions directly into Report `0x01` (bytes 10–13), normalized to `0..200`. Added second finger contact tracking (`touchstrip_dual` and `touchstrip_dual_touch`) with left-to-right positional ordering.
  - **Pad Event Tuples**: Routed Report `0x02` to `PadFormat::NiEventTuples` for velocity strikes, 12-bit continuous polyphonic aftertouch pressure, and explicit releases across 16 pads.
  - **Unified Output LED Buffer**: Consolidated all LEDs (39 function buttons, 16 RGB pads, and 25-segment Smart Strip) into a single 81-byte Report `0x80`, eliminating invalid split report handling.
  - **OLED Page Framing Protocol (`ScreenProtocol::NiMikroMk3`)**: Added 128×32 monochrome OLED page framing via two 265-byte transfers (`0xE0` report ID + 8-byte LE header + 256 data bytes) with inverted pixel data (`0` = lit) matching SSD1306/similar controller requirements.
- **Maschine Mikro Mk1 Monochrome Display Protocol**:
  - Configured `ni_maschine_mikro_mk1.json` with `ScreenProtocol::NiMikroMk2` to packetize the 128×64 1bpp monochrome framebuffer into four 265-byte page transfers matching the hardware specification.

### v0.9.0
- **Native Instruments Color Screen Command Stream & RLE Compression (`ScreenProtocol::NiColorRle`)**:
  - Implemented dynamic 16-byte viewport header framing with 4-byte stream opcodes (`0x00` raw pixel pairs, `0x01` RLE compression for runs $\ge 4$ pairs, `0x02` pixel skip, `0x03` swap buffer / blit, and `0x40` end of transfer).
  - Run-length encoding slashes USB bulk transfer saturation by 40%–80% on typical UI panels, waveforms, and solid backgrounds.
  - Enabled across all supported Native Instruments color display controllers:
    - **Maschine Studio**, **Maschine Mk3**, and **Maschine Plus**
    - **Komplete Kontrol S-Series Mk2** (S49, S61, S88 Mk2)
    - **Traktor Kontrol S8**, **Traktor Kontrol S5**, **Traktor Kontrol D2**, and **Traktor Kontrol S4 Mk3**
  - Added `NiColorDecoder` for automated protocol verification and stream round-trip testing.
- **Display Backlight Brightness Control via USB HID Feature Reports**:
  - Added hardware display backlight brightness control via HID feature reports `0xf8` / `0xf9` on control interface 4.
  - Connected controllers auto-initialize display brightness to 100% on connect (overriding the dim 20% hardware default).
  - Added [`Encdr::set_display_brightness(device_id, level)`](docs/api_reference.md) method for runtime backlight adjustment (0–100%).
  - Added `DisplayBrightnessQuirkDesc` to `QuirksDesc` for declarative descriptor configuration.
- **Enhanced LED Precision & Hardware Backlight Option**:
  - Added `LedValue::Backlight` (`0x09` / 9) for subtle button backlight illumination.
  - Updated linear 7-bit values to accurate hardware thresholds: `NI_DIM = 0x22` (34) and `NI_BRIGHT = 0x7F` (127) for controllers using active-high comparators.
  - Updated `ni_maschine_mk3.json` and `ni_maschine_plus.json` button LED arrays to use `"protocol": "linear_7bit"`.
  - Added `default_backlight_byte()` and backlight byte resolution across single, indexed, and RGB LEDs in `LedBuilder`.
- **Pad Strike Velocity Peak Tracking & Mechanical Spring-back Rejection**:
  - Implemented a 4 ms / 3-report deceleration window tracking initial pad strikes to capture true physical velocity peaks before emitting `PadEvent::Strike` / `Event::Grid`.
  - Added a 50 ms mechanical spring-back suppression window following pad releases, eliminating spurious aftertouch pressure re-triggering while preserving soft touches and rapid taps.
- **Encoder Directional Boundary Hysteresis**:
  - Implemented zero-lag directional hysteresis in `update_erp()`, suppressing 1-count boundary oscillation and parameter flicker when an encoder rests on a detent transition.
- **Linux Udev Device Access Rules**:
  - Added `assets/50-encdr.rules` granting unprivileged desktop user access via `TAG+="uaccess"` across all Native Instruments controllers (VID `0x17cc`).

### v0.8.5 (contributed by [TVbene](https://github.com/TVBene))
- **Maschine Mk3 & Maschine Plus Screen Encoder Wrap-around Fix** (reported, analyzed, and contributed by [TVbene](https://github.com/TVBene)):
  - Fixed an issue where continuous rotation of screen encoders 1 through 8 caused parameter values to jump to opposite endpoints when passing through 0 / 999.
  - The hardware reports a direct little-endian position on a 1,000-step ring (`0..999`). Previously configured with `signed16`, crossing the boundary produced large opposite-direction deltas (~ `-0.98` or `+0.98`) rather than smooth continuous movement.
  - Added `EncoderEncoding::Wrap1000` to `encdr::core::descriptor` to handle direct 16-bit positions on a 1,000-step ring via shortest-path wrap arithmetic (`wrap_delta_erp`).
  - Updated all 8 screen encoders in both `ni_maschine_mk3.json` and `ni_maschine_plus.json` descriptors from `signed16` to `wrap1000`.
  - Added regression test `maschine_mk3_screen_encoder_wraps_without_direction_reversal` verifying continuous forward and reverse wrapping across the boundary.

### v0.8.4
- **Traktor & Komplete Kontrol NI Hardware Service Screen Route (Windows & macOS)**:
  - Extended the `quirks.ni_service` background screen pathway to support **Komplete Kontrol S-Series Mk2** and **Traktor Kontrol** color screen controllers:
    - **Komplete Kontrol S49 Mk2** (`0x17cc:0x1610`)
    - **Komplete Kontrol S61 Mk2** (`0x17cc:0x1620`)
    - **Komplete Kontrol S88 Mk2** (`0x17cc:0x1630`)
    - **Traktor Kontrol S8** (`0x17cc:0x1370`)
    - **Traktor Kontrol S5** (`0x17cc:0x1420`)
    - **Traktor Kontrol D2** (`0x17cc:0x1400`)
    - **Traktor Kontrol S4 Mk3** (`0x17cc:0x1720`)
  - **Zero Driver Swap Requirement**:
    - On Windows, Native Instruments' kernel drivers own the bulk screen interface on these devices. Encdr automatically routes screen frames through NI's running hardware services (`com.native-instruments.NIHostIntegrationAgent` or `NIHWMainHandler`) via named pipes on Windows and `CFMessagePort`s on macOS, eliminating any need for WinUSB driver replacement (Zadig) or stopping background services.
  - **Multi-Resolution & Multi-Display Packaging**:
    - Validated and tested screen command packaging across dual 480×272 BGR565-BE displays (KK Mk2, S8, S5), single 480×272 displays (D2), and dual 320×240 BGR565-BE displays (Traktor S4 Mk3).
  - **Hardware Instance Switching & Exclusive Input Ownership**:
    - Full support for Native Instruments instance switching: pressing the controller's instance or setup button smoothly transfers hardware ownership between NI software (Komplete Kontrol, Traktor Pro) and Encdr. Encdr safely releases held inputs, pauses display/LED updates while NI software is active, and restores both screens and all LEDs in full when control returns.
  - **Hardware Documentation Updates**:
    - Updated hardware guides for Komplete Kontrol Mk2, Traktor S8, Traktor S5, Traktor D2, and Traktor S4 Mk3 documenting the NI hardware service screen route and instance switching.

### v0.8.3
- **Maschine Mikro Mk2 Hardware Fixes & Shared Endpoint Multiplexing** (reported, measured, and contributed by [@lockstock73](https://github.com/lockstock73) in [#4](https://github.com/RufusIbiza/Encdr/issues/4)):
  - **Continuous Pad Stream Timing & Chatter Fix**:
    - Fixed pad chatter across all controllers using the continuous 16-channel 12-bit ADC pad stream (Report `0x20`): **Maschine Mikro Mk2**, **Maschine Mk2**, and **Maschine Studio**.
    - Actively held pads now update `last_update` and increment `aftertouch_count`, preventing `check_pad_timeouts` from falsely force-releasing held pads during periodic 40 ms sweeps.
  - **Shared OUT Endpoint Multiplexing**:
    - Resolved concurrent endpoint claim collision (`endpoint already in use`) where both screen transfers and LED reports share OUT endpoint `0x01` on the same physical USB interface.
    - Added an actor-based shared endpoint worker in `device_thread.rs` that multiplexes writes safely across threads while preserving atomic frame blit delivery.
    - Fixes startup crashes across 9 controllers sharing an OUT endpoint between displays and LEDs: **Maschine Mikro Mk1/Mk2/Mk3**, **Maschine Mk2**, **Komplete Kontrol S-Series Mk1 (S25/S49/S61/S88)**, and **Traktor Kontrol X1 Mk3**.
  - **Descriptor Corrections for Maschine Mikro Mk2 (`17cc:1200`)**:
    - **Buttons & Encoder**: Corrected input packet size to 6 bytes (Report `0x01`), fixing dropped button and encoder events. Corrected byte/mask mappings for all 29 buttons and mapped the push encoder to byte 5 (low nibble, `wrap16`).
    - **LEDs**: Updated to Report `0x80`, 78 bytes payload (`linear_7bit`), mapped `group` as an RGB LED at offsets 8, 9, 10, and arranged the 16 pad RGB triples starting at offset 30 in hardware pad-index order (`pad_13` .. `pad_4`).
    - **Monochrome Display**: Implemented `ScreenProtocol::NiMikroMk2` in `encdr::screen::protocol` to re-packetize the 128×64 1bpp mono framebuffer into four 265-byte page transfers (`0xE0` report ID + 8-byte LE header + 256 data bytes).
  - Special thanks to [@lockstock73](https://github.com/lockstock73) for detailed hardware measurements, root cause analysis, and report descriptor captures!

### v0.8.2
- **Controller Connection & Disconnection Lifecycle Handling**:
  - Graceful connection waiting: programs can now specify supported controllers and wait gracefully if not yet connected, rather than exiting or failing:
    - [`Encdr::wait_for_controller(filter)`](docs/api_reference.md#pub-fn-wait_for_controllerfilter---resultdeviceid-encdrerror): prints a friendly console notice (`Waiting for a compatible controller to be connected (supported: ...)...`), monitors the USB bus, and returns the connected `DeviceId` once available.
    - [`Encdr::wait_for_controller_timeout(filter, timeout)`](docs/api_reference.md#pub-fn-wait_for_controller_timeoutfilter-timeout---resultdeviceid-encdrerror): waits up to a specified duration.
    - [`Encdr::wait_for_any_controller()`](docs/api_reference.md#pub-fn-wait_for_any_controllerself---resultdeviceid-encdrerror): waits for any recognized hardware controller.
  - **Flexible Controller Filtering (`ControllerFilter`)**:
    - Match by controller name, substring, or normalized alphanumeric name (`"Maschine Mk3"`, `"mk3"`).
    - Match by USB Vendor and Product ID (`(0x17cc, 0x1600)`).
    - Match across multiple controllers (`&["Maschine Mk3", "Maschine Studio"]`).
    - Custom predicate closure (`ControllerFilter::Custom`).
  - **Automatic Hotplug Background Monitoring**:
    - Automatically discovers reconnected controllers and emits `Event::DeviceConnected { id, descriptor }`.
    - Automatically detects disconnection and emits `Event::DeviceDisconnected { id }`.
    - Can be configured or toggled via `EncdrConfig::auto_hotplug` and `set_supported_controllers()`.
  - **Graceful Hardware Disconnection Handling**:
    - **Stuck Input Prevention**: On USB disconnect, immediately synthesizes release events for all held buttons, capacitive touch sensors, and pads so musical notes and UI controls never get stuck down in downstream applications.
    - **Safe Frame and LED Swallowing**: Screen and LED submissions (`submit_screen`, `submit_dual_screen`, `set_led`) are safely dropped while disconnected or when control is surrendered (matching the Maschine instance button handoff), preventing deadlocks or unbounded queue growth.
    - **View Re-targeting**: Added `set_device_id(id)` on `ScreenView` and `DualScreenView` in `encdr-view` to easily re-bind active WebView rendering contexts when a controller reconnects under a new USB bus address.
    - Added [`Encdr::is_connected(device_id)`](docs/api_reference.md#pub-fn-is_connectedself-device_id-deviceid---bool) query method.
- **Ordered 4x4 Bayer Dithering for 16-bit Displays**:
  - Added spatial ordered Bayer dithering to eliminate color banding and posterization artifacts on 16-bit color screens (`BGR565` / `RGB565`).
  - Implemented across both CPU format conversion and GPU compute shaders (`convert.wgsl` and `split_convert.wgsl`).
  - Configurable via `set_dithering(bool)` and `dithering()` across `ScreenManager`, `GpuContext`, and `GpuScreenPipeline`.

### v0.8.1
- **Frame Queue Limiting & Latency Control (`screen_backlog`)**:
  - Added [`Encdr::screen_backlog(device_id)`](docs/api_reference.md#pub-fn-screen_backlogself-device_id-deviceid---usize) and `DeviceHandle::screen_backlog()` reporting the count of submitted frames pending transfer in the screen worker queue.
  - Enables high-framerate rendering loops (such as Skia 60 FPS visualizers or WebView capture loops) to monitor USB transfer latency and pace frame submissions when `screen_backlog > 1`, ensuring the controller displays render the freshest interaction state with minimal latency without buffering stale frames.

### v0.8.0
- **`encdr-skia`: 2D GPU Vector & Raster Screen Renderer (Skia / Vulkan)**:
  - Added dedicated workspace crate `encdr-skia` providing high-performance 2D hardware-accelerated rendering powered by Google's Skia graphics engine (`skia-safe 0.153`) and headless Vulkan (Ganesh) direct contexts.
  - Features `SkiaScreenView` for single displays and `SkiaDualScreenView` for seamless double-width rendering (e.g. 960×272 on Maschine Mk3, Maschine Studio, Traktor S8) across dual screens with zero browser runtime overhead.
  - Automatic display name and geometry autodetection via `SkiaDualScreenView::for_device`.
  - Added interactive 60 FPS GPU demo [`examples/maschine_mk3/mk3_skia.rs`](examples/maschine_mk3/mk3_skia.rs) featuring real-time audio oscilloscope, 8-channel animated peak meters, and vector dials modulated by hardware knobs and touch strip.
- **End-to-End GPU Screen Compute Pipeline (`wgpu` WGSL)**:
  - Moved all remaining post-render screen processing stages onto the GPU via custom WGSL compute shaders for both Skia and WebView pipelines up until USB bus dispatch:
    - **Dual Split & Conversion (`split_convert.wgsl`)**: Double-width $960\times 272$ RGBA frame split and packed into native 16-bit `BGR565_BE` left and right displays in a single parallel GPU compute pass.
    - **Dirty-Rect Frame Diffing (`diff.wgsl`)**: Current vs. previous frame comparison executed entirely on the GPU with workgroup atomic reduction (`atomicMin` / `atomicMax`), evaluating Clean, Partial, or Full dirty bounding boxes.
    - **Sub-Rectangle Extraction (`extract_region.wgsl`)**: Changed rectangular regions are extracted in GPU memory matching device coordinate alignment constraints (`x_align`), transferring only the dirty byte slice over USB.
  - `Encdr::new` now auto-detects and initializes the high-performance GPU context (`GpuContext`) if none is explicitly provided.
  - Full transparent CPU fallback for systems without GPU adapters or CI environments.
- **Documentation & Architectural Updates**:
  - Updated API reference, quickstart guide, and architectural diagrams documenting the three rendering options (raw pixels, WebViews, and Skia).

### v0.7.60
- **Maschine Studio & Maschine Plus NI Hardware Service Screen Route (Windows & macOS)**:
  - Added `quirks.ni_service` for **Maschine Plus** (`0x17cc:0x1820`) and **Maschine Studio** (`0x17cc:0x1300`), allowing dual 480×272 color displays to render through Native Instruments' background service daemon (`NIHostIntegrationAgent` or `NIHardwareService`) on Windows (named pipes) and macOS (Core Foundation message ports) without driver replacement (Zadig) or stopping background services.
  - Added multi-bootstrap endpoint support: `ServiceSession::connect` queries `com.native-instruments.NIHostIntegrationAgent` first (Maschine Mk3, Maschine Plus), falling back to `NIHWMainHandler` (`NIHardwareService` on Windows, `NIHardwareAgent` on macOS) for Maschine Studio and standalone hardware service installations.
  - Full support for exclusive input ownership, synthetic release on loss of control, silent background relative encoder tracking, and full screen/LED restoration on regain of control across all three dual-screen Maschine models.
  - Verified and cross-checked against Ghidra decompilation of Native Instruments binaries (`NIHardwareService.exe` and `NIHostIntegrationAgent.exe`).
- **Hardware Reference & Documentation**:
  - Updated hardware references for Maschine Plus (`docs/hardware/ni_maschine_plus.md`) and Maschine Studio (`docs/hardware/ni_maschine_studio.md`) with NI hardware service and instance-switching setup.
  - Updated `docs/usage.md`, `docs/quickstart.md`, and `docs/api_reference.md` to document the NI service route for Maschine Mk3, Maschine Plus, and Maschine Studio.

### v0.7.52 (reported and verified by [TVbene](https://github.com/TVBene))
- **Exclusive Input Ownership on NI Service Hand-off (Windows and macOS)**:
  - Gated HID/USB input event emission on NI hardware service instance ownership (`has_control`). When another client (such as Maschine software) takes control of the hardware via the controller's instance button, Encdr immediately emits release events (`ButtonReleased`, `PadReleased`, `TouchStripReleased`, `EncoderTouched { touched: false }`) for any currently held inputs and suppresses further input events until control returns.
  - Physical button, pad, touch strip, and relative encoder state continues tracking silently in the background while inactive so returning to Encdr does not produce false encoder jumps or stuck buttons.
- **macOS Build Fix & Thread Safety (`ServiceSession`)** (contributed by [TVbene](https://github.com/TVBene)):
  - Implemented `Sync` for `RemotePort` (`CFMessagePortRef`) on macOS (`encdr/src/usb/ni_service/macos.rs`) and `ClientPipe` (`HANDLE`) on Windows (`encdr/src/usb/ni_service/windows.rs`), fixing `Arc<ServiceSession>: Send` compilation on macOS (`error[E0277]: *mut __CFMessagePort cannot be shared between threads safely`).
- **macOS Hardware Verification & Documentation**:
  - Verified the macOS Core Foundation message-port NI hardware service screen route, zero-padded 64-byte HID input reports, and instance hand-off on Apple Silicon with Maschine Mk3.
  - Clarified NI background service guidance in `README.md`, `docs/usage.md`, `docs/quickstart.md`, and `docs/api_reference.md` to distinguish between the Maschine Mk3 (where NI services should remain running for the service route and instance switching) and other controllers.

### v0.7.50
- **Maschine Mk3 screens through the NI hardware service (Windows and macOS)**: when the screen interface can't be claimed over USB (NI's driver or services hold it), Encdr now draws the screens through the NI hardware service instead: named pipes on Windows, message ports on macOS. Zadig isn't needed and the NI services can stay running. Opt-in per descriptor with the new `quirks.ni_service` field (set for the Maschine Mk3); `ENCDR_FORCE_SERVICE=1` forces the route. Inputs and LEDs use the OS HID stack. Verified on hardware on both Windows and macOS (Maschine Mk3, with the NI services running). Linux keeps using USB.
- The service route retries its connection a few times; failures now name the step that failed.
- Fixed the service connection failing every time on Windows (error 233): the service closes the bootstrap pipe right after replying, and polling for the reply could lose it. The reply is now read with a blocking `ReadFile`. The macOS transport gets its reply back with each request, so it isn't affected.
- Partial screen updates work over the service route: only the changed rectangle is sent when a frame differs from the last in a small area (about 5-11 KB against 261 KB for a full frame on the Mk3). The new `mk3_partial_test` example shows this.
- Internal: the service-route serial selection is shared between the Windows and macOS transports.
- `mk3_vegas` example: animates both screens and writes controller input to `mk3-input-log.txt` instead of the console.
- **Fixed Maschine Mk3 buttons, encoders, knobs and touch strip not working over the Windows/macOS HID stack**: the OS delivers every input report zero-padded to the longest report (64 bytes), so the 42-byte buttons report matched no parser and was silently dropped (pads still worked). A report with no exact size match is now parsed as the longest declared packet that fits, provided everything after it is padding. Verified on Windows and macOS (Maschine Mk3).
- **Sharing the Maschine Mk3 with NI's software**: the controller's instance button hands the hardware between NI's software and Encdr, and the NI service refuses Encdr's frames while NI's software has it. Encdr now learns of the change from the service's own notification (rejected frames remain a fallback), stops sending frames and LEDs while keeping the latest frame and LED state, and when control returns redraws both screens in full and rewrites every LED. The exit screensaver and LED clear are skipped while NI's software has the hardware.
- **`Encdr::has_control(device_id)` and `encdr-view` pausing**: reports whether Encdr currently has the device. `ScreenView` and `DualScreenView` use it to skip the WebView capture (and its conversion work) while NI's software has the hardware; a pending frame stays flagged, so the first capture after control returns shows the page as it is then.
- Internal: `LedBuilder::invalidate`, `ScreenManager::current_blit`, and the raw service notifications are logged in hex at `trace` level. The `mk3_partial_test` example sets static pad and button LEDs and takes its run time in seconds as an argument.

### v0.7.10
- **Windows WebView Fix**:
  - Fixed Windows build failure in `encdr-view` by importing `ICoreWebView2CapturePreviewCompletedHandler_Impl`, aligning `webview2-com` (0.39) and `windows`/`windows-core` (0.62) dependencies with `wry 0.57`, and updating COM stream operations for Windows 0.62 types and Rust 2024 compliance.

### v0.7.9
- **macOS & Windows HID Control Surfaces**:
  - macOS (`AppleUserUSBHostHIDDevice`) and Windows (`HidUsb`) keep their own driver bound to HID-class USB interfaces, which `nusb` cannot claim. Encdr now falls back to the native HID stack (`hidapi`: IOHIDManager on macOS, native HID on Windows) for interrupt-only interfaces such as the Maschine Mk3 control surface. Report framing matches the raw endpoints, so existing parsers, LED builders, and feature-report LEDs work unchanged.
  - On Linux the HID backend is opt-in via the `hid` feature; set `ENCDR_FORCE_HID=1` to force it for testing.
  - Not yet verified on physical macOS or Windows hardware.
- **Fault-Tolerant Interface Claiming**:
  - A single interface that cannot be claimed no longer aborts the device. Remaining interfaces keep working (e.g. screens without controls) and Encdr logs which interfaces are unavailable. The device thread only exits if no interface can be claimed.
- **macOS WebView Fix** (contributed by [TVbene](https://github.com/TVBene)): 
  - Fixed `WKWebView snapshot timed out` in `encdr-view` by using the typed `takeSnapshotWithConfiguration:completionHandler:` binding and pumping the CoreFoundation run loop so WebKit can deliver callbacks.

### v0.7.8
- **Clean Exit & Screensaver Support**:
  - Implemented automatic clean shutdown handling across all connected controllers via `Encdr::clean_exit()`, `Encdr::shutdown()`, and on `Drop`.
  - When disconnecting or exiting, Encdr submits the bundled screensaver image (`assets/screensaver.png`) as the final frame across all color screens (or clears monochrome displays).
  - Automatically turns off all illuminated LEDs on disconnect, flushing zero-filled buffers to all standard LED groups and sending zero-mask reports for all feature-report quirk LEDs.
  - Added compile-time embedded screensaver asset decoding and dynamic resolution adaptation in `encdr::screen::screensaver`.
  - Synchronously joins worker threads (`screen_thread` and `led_thread`) before releasing USB interface handles to ensure all exit frames and LED packets are fully transmitted to the hardware.
- **Branding & Assets**:
  - Added official project logo and assets to documentation and repository.

### v0.7.7
- **Unified Dual-Screen Support & `DualScreenView`**:
  - Added `DualScreenView` to `encdr-view`: hosts a single double-width offscreen WebView sized to `(left_width + right_width) x height` (e.g. 960×272 on Maschine Mk3 / KK Mk2 / Traktor S8, or 640×240 on Traktor S4 Mk3).
  - Cuts WebKit/WebView2 process, memory, and CPU overhead in half by rendering both displays in a single browser instance and shared DOM tree.
  - Added `split_horizontal` zero-cost row-by-row horizontal frame splitter (~0.02ms) in `encdr::screen`.
  - Added `Encdr::submit_dual_screen` and `Encdr::submit_dual_screen_with_format` with `DeviceCmd::SubmitDualScreen`.
  - Encdr splits the double-width frame before the diffing stage so each screen independently performs format conversion, keyframe tracking, and dirty-rect diffing. If only one screen's content changes, zero USB packets are sent to the other display.
  - Hardened bridge IPC notifications and JavaScript bridge bindings to prevent object overwrite and eliminate frame dispatch latency.
  - Added `mk3_dual_screen` example demonstrating single 960×272 WebView rendering on Maschine Mk3.

### v0.7.5
- **Komplete Kontrol S-Series Mk1 Hardware Support**:
  - Added hardware descriptors and built-in registry support for all four Komplete Kontrol Mk1 keyboard models:
    - **S25 Mk1** (`0x17cc:0x1340`, 25 keys)
    - **S49 Mk1** (`0x17cc:0x1350`, 49 keys)
    - **S61 Mk1** (`0x17cc:0x1360`, 61 keys)
    - **S88 Mk1** (`0x17cc:0x1410`, 88 keys)
  - Full support for 19 transport, mode, and navigation buttons; 8 rotary encoders with 4-bit `wrap16` relative tracking; capacitive knob touch sensors; and dual touch strips.
  - Supported all 8 dedicated 128×32 monochrome OLED parameter displays (`display_1` .. `display_8`) with 1-bit monochrome blit commands.
  - Added button LED brightness controls (`linear_7bit`) and per-key Light Guide strip illumination (`0x81`).
  - Added `kk_mk1_vegas` interactive demo example and hardware reference documentation (`docs/hardware/ni_komplete_kontrol_mk1.md`).
- **Background Hardware Service Conflict Detection**:
  - Added diagnostic detection for active Native Instruments background helper processes (`NIHardwareService`, `NIHostIntegrationAgent`, `NIHardwareConnectionService`) on Windows and macOS.
  - Automatically emits informative warnings during device scan or USB interface claim failures with platform-specific instructions on how to suspend or terminate conflicting background services.

### v0.7.4
- **Descriptor-Driven Multi-Controller `LedProtocol` Architecture**:
  - Introduced `LedProtocol` (`nhl2`, `linear_7bit`, `linear_8bit`) in hardware descriptors allowing each controller's LED layouts to declare their native brightness protocol:
    - `nhl2` (Maschine Mk3, Plus, Mikro Mk3, KK Mk2/Mk3, X1 Mk3): Dual physical LEDs with active-low comparator — `Dim` = `228` (`0xE4`, single LED illuminated), `Bright` = `158` (`0x9E`, dual LEDs illuminated).
    - `linear_7bit` (Maschine Jam, Traktor S2 Mk2, S4 Mk3, etc.): 7-bit linear PWM (`0..127`) — `Dim` = `38` (~30%), `Bright` = `127` (100%).
    - `linear_8bit` (Maschine Studio, Maschine Mk2, Mikro Mk2, Mk1, Traktor S4 Mk2, S5, S8, D2, F1, Z1, Z2, S2 Mk1): 8-bit linear PWM (`0..255`) — `Dim` = `76` (~30%), `Bright` = `255` (100%).
  - Added optional `dim_value` and `bright_value` override bytes in `LedLayoutDesc` for granular group-level hardware tuning.
  - Updated `LedBuilder` to automatically resolve `LedValue::Dim` and `LedValue::Bright` per descriptor layout across all target types: monochrome button LEDs, RGB LEDs (`64` / `255`), and NI indexed palette LEDs (intensity `1` / intensity `3` white).
  - Updated `JogRing::set_led()` and USB device thread feature report handlers to support `Dim` and `Bright` states.
- **Hardware Button Brightness Calibration & Verification Example**:
  - Calibrated active-low comparator thresholds (`NI_DIM = 228`, `NI_BRIGHT = 158`) ensuring buttons idle at dim half-brightness and illuminate at full brightness when pressed.
  - Added interactive verification example `mk3_button_brightness` for Maschine Mk3 / Maschine Plus testing all 47 control buttons with real-time dim-to-bright press elevation.
  - Added comprehensive unit tests in `encdr/src/device/led_builder.rs` validating protocol resolution across all protocol variants and overrides.

### v0.7.3
- **Native Instruments Discrete LED Brightness & Half-Brightness Support**:
  - **Button LED Protocol Handling**: Added Native Instruments button LED brightness protocol handling, supporting discrete levels and PWM duty cycle encoding on Report `0x80`:
    - `0x00`: **Off**
    - `0xE4` (228): **Dim / Half-brightness** (idle state, illuminating 1 LED under the button)
    - `0x9E` (158): **Bright / Active** (active state, illuminating both LEDs under the button)
    - `0xFF` (255): **Max drive**
  - **Core LED Engine Enhancements**:
    - Added `LedValue::Dim` and `LedValue::Bright` enum variants with constants (`LedValue::OFF`, `LedValue::DIM`, `LedValue::BRIGHT`, `LedValue::MAX`, `LedValue::NI_OFF`, `LedValue::NI_DIM`, `LedValue::NI_BRIGHT`, `LedValue::NI_MAX`).
    - Added helper methods `LedValue::to_ni_single_byte(pct)` and `LedValue::single_percent(pct)` for setting arbitrary duty cycle percentages ($0..100\%$).
    - Updated `LedValue::brightness()` to return standard levels.
  - **Documentation & Hardware Reference Updates**:
    - Updated hardware references for NI Maschine Mk3 ([`docs/hardware/ni_maschine_mk3.md`](docs/hardware/ni_maschine_mk3.md)), Maschine Plus ([`docs/hardware/ni_maschine_plus.md`](docs/hardware/ni_maschine_plus.md)), Maschine Mikro Mk3 ([`docs/hardware/ni_maschine_mikro_mk3.md`](docs/hardware/ni_maschine_mikro_mk3.md)), Komplete Kontrol Mk2 ([`docs/hardware/ni_komplete_kontrol_mk2.md`](docs/hardware/ni_komplete_kontrol_mk2.md)), and Komplete Kontrol Mk3 ([`docs/hardware/ni_komplete_kontrol_mk3.md`](docs/hardware/ni_komplete_kontrol_mk3.md)).
    - Updated [`docs/api_reference.md`](docs/api_reference.md) with complete `LedValue` documentation, constants, helper methods, and multi-target mapping semantics.

### v0.7.2
- **Traktor Kontrol S4 MK3 Jog Wheel LED Ring Support & Real-Time Sync**:
  - **Descriptor Enhancements**: Split the shared Report `0x32` mapping into independent `left_wheel_leds` and `right_wheel_leds` groups with dedicated 32-element `strip` arrays (`left_wheel_ring`, `right_wheel_ring`) and individually addressable segment controls (`left_ring_1..32`, `right_ring_1..32`).
  - **Input Position Mapping**: Mapped `left_jog_pos` (bytes `[15, 16]`) and `right_jog_pos` (bytes `[43, 44]`) in Report 3 to deliver 16-bit absolute platter positions (`0..2879` ticks per revolution).
  - **Core Types & Helpers**: Introduced `JogDeck`, `JogRingMode`, `JogRing` (32-segment buffer helper with spinner and arc meter generators), and `JogWheelTracker` (angular displacement tracker across manual spin and motorized turntable rotations).
  - **High-Level API**: Added `set_jog_ring_needle()`, `set_jog_ring_mode()`, `set_jog_ring_leds()`, `set_jog_ring()`, and `set_jog_ring_off()` on `Encdr`.
  - **Real-Time Hardware Synchronization**: Added `sync_jog_ring_from_event()`, `sync_jog_ring_normalized()`, `sync_jog_ring_radians()`, and `sync_jog_ring_position()` enabling ring spots to lock in 1:1 physical synchronization with the wheel under both manual manipulation and motorized turntable rotation.
  - **Vegas Demo & Documentation**: Updated `s4_mk3_vegas` demo with live spinning needle tracking, capacitive touch response, and 32-segment animated rainbow spinner chase; updated hardware reference, API reference, and usage documentation.

### v0.7.0
- **NI Maschine Mk1 Hardware Support**:
  - Added full hardware support for the original **NI Maschine (Mk1)** (`17cc:0808`), contributed by [@nullobject](https://github.com/nullobject) in [PR #2](https://github.com/RufusIbiza/Encdr/pull/2).
  - **Inputs**: Mapped all 41 buttons, 16 pressure-sensitive velocity pads (`pad_format: "id_pressure_words"`), and 11 endless rotary potentiometers (`encoding: "erp"`, with analog calibration and deadband filtering).
  - **LEDs**: Mapped all 58 LEDs across two dimming banks (`0x0c, 0x00` and `0x0c, 0x1e`), including startup initialisation for the LCD backlight.
  - **ST7529 Dual Displays & Protocol**: Added controller initialization and chunked packet framing for the dual $255 \times 64$ Sitronix ST7529 displays.
  - **Engine Features**: Added support for multi-endpoint round-robin input polling, `report_id` and `pad_format` packet routing, multi-byte LED prefixes, typed one-shot connect `init_writes`, and load-time descriptor validation.
  - **Monochrome & Mk2 Cross-Compatibility**: Added bidirectional `PixelFormat::Mono` $\leftrightarrow$ `PixelFormat::St7529Gray5` conversion in the screen pipeline, enabling standard 1-bit monochrome framebuffers (such as those from Maschine Mk2 and X1 Mk3) to render directly on Mk1 with automatic 32-byte scanline stride alignment and clipping. Native 5-bit grayscale (`PixelFormat::Rgba8888` / `Rgb888`) remains fully supported.
  - **Documentation & Example**: Added complete hardware documentation in [`docs/hardware/ni_maschine_mk1.md`](docs/hardware/ni_maschine_mk1.md) and interactive Vegas / telemetry demo in [`examples/maschine_mk1/mk1_vegas.rs`](examples/maschine_mk1/mk1_vegas.rs).

### v0.6.1
- **Maschine Studio Pad Stream Fix**:
  - Added missing `pads` input packet descriptor (Report `0x20` continuous 16-channel 12-bit ADC stream) to [`encdr/descriptors/ni_maschine_studio.json`](encdr/descriptors/ni_maschine_studio.json).
  - Enables the active pad streaming state machine, sliding median filter, and hysteresis thresholds for NI Maschine Studio controllers (`17cc:1300`), ensuring full pad responsiveness parity across all Maschine family devices.

### v0.6.0
- **New Hardware Controller Support (8 New Controllers & KK Mk3 Series)**:
  - **Traktor Kontrol Series**: Added JSON descriptors, built-in loader support, and documentation for **Traktor Kontrol F1** (`17cc:1120`), **X1 Mk1** (`17cc:2305`/`1000`), **X1 Mk2** (`17cc:1220`), **Z1** (`17cc:1210`), and **Z2** (`17cc:1230`).
  - **Maschine Mikro Series**: Added full hardware support for **Maschine Mikro Mk1** (`17cc:1110`), **Mikro Mk2** (`17cc:1200`), and **Mikro Mk3** (`17cc:1700`).
  - **Komplete Kontrol Mk3 Series**: Added preliminary descriptor definitions for **Komplete Kontrol S49 / S61 / S88 Mk3** (`17cc:2100`, `2110`, `2120`) including Light Guide keybed strips (49/61/88 keys), 4D encoder, touchstrip, and high-resolution encoders.
- **Dedicated Interactive Vegas / Telemetry Example Suite**:
  - Every single controller supported by Encdr now has a dedicated interactive Vegas demo and telemetry example in the `examples/` directory (`f1_vegas`, `x1_mk1_vegas`, `x1_mk2_vegas`, `z1_vegas`, `z2_vegas`, `s2_mk1_vegas`, `s2_mk2_vegas`, `s4_mk2_vegas`, `s4_mk3_vegas`, `s5_vegas`, `s8_vegas`, `d2_vegas`, `mikro_mk1_vegas`, `mikro_mk2_vegas`, `mikro_mk3_vegas`, `mk2_vegas`, `mk3_vegas`, `plus_vegas`, `studio_vegas`, `kk_mk2_vegas`, `kk_mk3_vegas`).
  - Features real-time animated LED wave / VU meter patterns and complete console telemetry reporting for every button, fader, encoder, and pad strike.
- **Documentation & Platform Guides**:
  - Added dedicated hardware reference documents in [`docs/hardware/`](docs/hardware/) for all newly added devices.
  - Added centralized example directory documentation in [`examples/README.md`](examples/README.md).
  - Added macOS and Windows platform setup guidance in [`docs/usage.md`](docs/usage.md) and [`docs/quickstart.md`](docs/quickstart.md) for managing Native Instruments background services (`NIHardwareAgent` / `NIHardwareService`).

### v0.5.2
- **NI Maschine Jam Hardware Support**:
  - Added full hardware support for Maschine Jam (`17cc:1500`).
  - Added data-driven descriptor [`encdr/descriptors/ni_maschine_jam.json`](encdr/descriptors/ni_maschine_jam.json) with 103 buttons (including the full 64-pad $8\times 8$ Click-Pad matrix `matrix_1_1` through `matrix_8_8`), 1 notched endless encoder with capacitive touch detection, and 8 dual-touch Smart Strips (`touchstrip_1` through `touchstrip_8` with 10-bit position resolution, dual-touch tracking, and touch state detection).
  - Added complete LED output support across 3 distinct USB reports: Report `0x80` for surrounding mode/transport buttons and stereo 8-segment VU meters, Report `0x81` for the $8\times 8$ RGB Click-Pad matrix and top/group buttons via NI packed color palette, and Report `0x82` for the 8 Smart Strip 11-segment LED bar graph meters.
  - Added hardware reference documentation in [`docs/hardware/ni_maschine_jam.md`](docs/hardware/ni_maschine_jam.md).
  - Added built-in loader registration and unit test coverage in [`encdr/src/device/loader.rs`](encdr/src/device/loader.rs).
- **New Examples**:
  - Added `jam_scroller` for the NI Maschine Jam, featuring smooth "Encdr" right-to-left text scrolling in purple over orange on the 8x8 Click-Pad matrix, phase-synchronized scrolling sine waves on the 8 Smart Strip 11-segment LED meters, and full console telemetry / visual feedback for all buttons, encoder, and touchstrips.
  - Added `mk3_reddit`, demonstrating interactive HTML/Canvas dual-screen rendering, 4D encoder navigation, touchstrip scrolling, and live media feed browsing on the Maschine Mk3.


### v0.5.0
- **nusb 0.2 Upgrade**:
  - Upgraded `nusb` from `0.1` to `0.2` (0.2.7) in `encdr` and `encdr-examples`.
  - Migrated to the 0.2 API: blocking calls via `MaybeFuture::wait()`, `Endpoint<Interrupt/Bulk, In/Out>` transfers with recycled zero-copy buffers, and `busnum()` / `bus_id()` for device IDs.
  - `EncdrError::Io` now converts from `std::io::Error` via `#[from]`.
- **Pad Responsiveness Fix (Maschine Mk3 / Plus)**:
  - Fixed quick pad taps being dropped, aftertouch updating at ~1 Hz, and pad releases arriving late enough to hit the tap timeout. Interrupt IN reads used a fixed 1024-byte buffer, but a USB transfer only completes on a short packet or a full buffer. The Mk3's 64-byte pad report exactly fills its 64-byte endpoint packet, so pad reports piled up in the kernel until 16 had arrived or a short button report flushed them, and reports were glued together so the parser could not dispatch them.
  - The read buffer in [`run_device`](encdr/src/usb/device_thread.rs) is now sized to the largest input report in the descriptor, rounded up to the endpoint's max packet size, so every report completes its own transfer. The read queue depth went from 4 to 8.
  - The Mk3 pad parser now decodes all 21 tuples a 64-byte set can hold (previously 16), and per-tuple `eprintln!` logging on the real-time read thread has been replaced with `tracing::trace!`.
- **New Example**:
  - Added `mk3_pad_response`, a pad latency and aftertouch demo with dual-screen pad matrix and pressure monitor views.

### v0.4.5
- **wgpu v30 Compute Pipeline Upgrade**:
  - Upgraded `wgpu` from `23` to `30.0.1` in `encdr`.
  - Adapted GPU compute pipeline layout descriptors (`immediate_size: 0`, `Option<&BindGroupLayout>`), device polling (`PollType::wait_indefinitely()`), and mapped buffer range error handling.
  - Added unit tests verifying GPU compute RGBA $\rightarrow$ BGR565-BE conversion bit-exact matching against the CPU reference.
- **WebView Ecosystem Upgrades**:
  - Upgraded `wry` to `0.57` and `tao` to `0.37` in `encdr-view`.
- **Screen Pipeline Diffing & Initial Frame Fix**:
  - Fixed a critical bug in [`ScreenManager::submit`](encdr/src/screen/mod.rs) where `self.prev_frame` was copied before evaluating `DirtyRect::Full`, causing full screen updates and initial WebView renders to be dropped as duplicates on non-keyframe ticks.
  - Ensured frame 1 is always forced as a full keyframe blit.
  - Added [`test_screen_manager_lifecycle`](encdr/src/screen/mod.rs) verifying forced initial frames, identical frame suppression, and full/partial dirty blits.
- **Maschine MK3 Hardware Validation**:
  - Validated physical hardware dual-display rendering and real-time event interaction with Native Instruments Maschine MK3.

### v0.4.1
- **7-Segment Display Subsystem & Helpers**:
  - Added [`SevenSegment`](encdr/src/core/seven_segment.rs) abstraction for multi-segment numeric/alphanumeric displays (Traktor Kontrol S4 MK2, X1 MK2, F1).
  - Implemented segment bitmask constants (`SEG_A`..`SEG_G`, `SEG_DP`), alphanumeric translation (`from_char`, `from_digit`), raw bitmask manipulation, and per-segment brightness arrays (`to_brightness_array`).
  - Added string encoding (`encode_str`) with automatic decimal point merging.
  - Added DJ loop length encoding (`encode_loop_length`) adhering to Traktor hardware notation: whole beats (`32`..`1`) and fractional sub-beats (`.2`, `.4`, `.8`, `1.6`, `3.2`) with active loop status indication.
- **Traktor Kontrol S4 MK2 Loop Displays**:
  - Added USB Output Report `0xd5` (32 bytes) mapping in `ni_kontrol_s4_mk2.json` for Deck A/C (`left_loop_digit_1`, `left_loop_digit_2`, `left_loop_dot`) and Deck B/D (`right_loop_digit_1`, `right_loop_digit_2`, `right_loop_dot`).
  - Added high-level helper methods to `Encdr`: `set_seven_segment`, `set_seven_segment_in_group`, `set_seven_segment_str`, `set_loop_display`, and `set_loop_display_with_dot`.
- **Documentation Updates**:
  - Updated [`docs/hardware/ni_kontrol_s4_mk2.md`](docs/hardware/ni_kontrol_s4_mk2.md) with Report `0xd5` layout, segment bitmasks, Traktor display notation table, and legacy MIDI CC mappings.
  - Updated [`docs/api_reference.md`](docs/api_reference.md) with Section 6 for `SevenSegment` and new facade methods.

### v0.4.0
- **Quick Start Tutorial**:
  - Added a dedicated, comprehensive tutorial in [`docs/quickstart.md`](docs/quickstart.md).
  - Expanded on the Native Instruments Maschine Mk3 dual-screen walkthrough, event handling, RGB pad control, and platform prerequisites.
- **Programmer Reference / API Documentation**:
  - Added complete reference documentation in [`docs/api_reference.md`](docs/api_reference.md) detailing every public struct, enum, trait, and function across `encdr` and `encdr-view`.
- **Documentation Restructuring**:
  - Streamlined `README.md` and added cross-navigation links across guides.

### v0.3.4
- **Traktor Kontrol S5 Support**:
  - Added hardware descriptor for NI Kontrol S5 (`17cc:1420`).
  - Added support for dual 480x272 BGR565 color displays via USB Bulk transfer (Interface 4, EP `0x03`).
  - Mapped 70 buttons/touches, 6 encoders, 21 faders/EQs/touchstrips, 16 RGB pads, and single-color LEDs.
  - Added hardware reference documentation in `docs/hardware/ni_kontrol_s5.md`.
- **Traktor Kontrol S4 MK3 Support**:
  - Added hardware descriptor for NI Kontrol S4 MK3 (`17cc:1720`).
  - Added support for dual 320x240 BGR565 color displays via USB Bulk transfer (Interface 4, EP `0x03`).
  - Implemented Motorized Jogwheel Haptic Drive protocol (Output Report `0x31`, 10 bytes: directional torque, velocity, and zero-speed force feedback per deck).
  - Implemented Jog Wheel LED Ring protocol (Output Report `0x32`, 40 bytes: position needle, flash/spot modes, and individually addressable LEDs).
  - Mapped 72 buttons, 6 encoders, 28 faders/knobs/EQs, 14-segment channel level meters (Report `0x81`), RGB pads, and backlights (Report `0x80`).
  - Added hardware reference documentation in `docs/hardware/ni_kontrol_s4_mk3.md`.
- **Traktor Kontrol S4 MK2 Support**:
  - Added hardware descriptor for NI Kontrol S4 MK2 (`17cc:1310`).
  - Mapped 48 buttons, 2 high-resolution jogwheels (32-bit position counters), 29 faders/knobs, RGB pads, and VU meters.
  - Added hardware reference documentation in `docs/hardware/ni_kontrol_s4_mk2.md`.
- **Traktor Kontrol S2 MK2 & MK1 Support**:
  - Added hardware descriptor for NI Kontrol S2 MK2 (`17cc:1320`) with 8-bit jogwheel counters, 4-bit nibble encoders, and RGB pads.
  - Added hardware descriptor for NI Kontrol S2 MK1 (`17cc:1101`) with standard USB HID, 32-bit jogwheels, and dual-color (Green/Blue) pads.
  - Added hardware reference documentation in `docs/hardware/ni_kontrol_s2_mk2.md` and `docs/hardware/ni_kontrol_s2_mk1.md`.
- **Core Engine & Parser Improvements**:
  - Fixed bitmask shift overflow in `encdr/src/device/parser.rs` for encoders configured with 8-bit resolution.
  - Embedded all new descriptors into compile-time built-ins in `DescriptorRegistry::load_builtins`.
  - Added automated unit test suite covering descriptor validation and event parsing for all 5 new controllers.
- Bumped workspace crates to `v0.3.4`.

### v0.3.3
- Documentation and metadata updates: refined crate description and keywords.

### v0.3.2
- **Maschine Plus & Maschine Studio Support**:
  - Added hardware descriptor for NI Maschine Plus (`17cc:1820`) running in USB Controller Mode.
  - Added hardware descriptor for NI Maschine Studio (`17cc:1300`) with 4-report LED engine (`0x80`, `0x81`, `0x82`, `0x83`).
  - Mapped 64 buttons, 10 encoders (including 32-segment optical jogwheel with `wrap16_wide` decoding), and 5 capacitive knob touch sensors for Maschine Studio.
  - Added multi-report LED handling for stereo 16-segment audio level meters and 32-segment circular jogwheel LED ring.
  - Added comprehensive hardware documentation for both controllers in `docs/hardware/`.
  - Updated `docs/usage.md` with multi-report LED guidance and modern device listings.

### v0.3.1
- **Traktor Kontrol X1 MK3 Support**:
  - Added hardware descriptor for NI Traktor Kontrol X1 MK3 (`17cc:2200`).
  - Added support for 5 concurrent 128x64 1-bit monochrome OLED screens (`left_fx`, `left_loop`, `center_mode`, `right_loop`, `right_fx`) via Interrupt OUT Report IDs `0xE0`..`0xE4`.
  - Mapped 21 buttons, 4 continuous push encoders (`wrap16`), and 8 analog FX potentiometers.
  - Implemented 49-byte LED feedback protocol in Report `0x80` for button backlights, RGB hotcues, and RGB underglow light guides.
  - Added interactive demonstration application (`examples/kontrol_x1_mk3/x1_mk3_test.rs`).
  - Added comprehensive hardware documentation (`docs/hardware/ni_kontrol_x1_mk3.md`).
- **Monochrome & Shared Interface Screen Engine**:
  - Fixed packed buffer calculation in `ScreenDesc::byte_size()` for `PixelFormat::Mono` to prevent buffer size mismatch panics.
  - Added Interrupt OUT transfer support in `run_screens()` for devices with interrupt-driven screen endpoints.
  - Implemented interface handle cloning in `device_thread.rs` to allow multiple screens and input loops to safely share USB interface handles.
  - Added static frame change detection in `ScreenManager::submit()` to suppress redundant duplicate full frames on monochrome displays.
- Bumped workspace crates to `v0.3.1`.

### v0.3.0
- **Komplete Kontrol S-Series Mk2 Keyboards**:
  - Added support for S49 Mk2 (`17cc:1610`), S61 Mk2 (`17cc:1620`), and S88 Mk2 (`17cc:1630`).
  - Added dual-interface support (Interface 2 for controls/LEDs, Interface 3 for dual 480x272 screens) using `dual_handle` and `detach_kernel_driver` quirks.
  - Mapped 28 buttons, 8 screen encoders + 1 4D directional joystick/push encoder, and transport controls.
  - Implemented RGB Light Guide per-key LED arrays and button LEDs.
  - Added hardware reference documentation (`docs/hardware/ni_komplete_kontrol_mk2.md`).
- **Maschine Mk3 Velocity & Pressure Pads**:
  - Implemented Report `0x02` pad packet decoding with double-pumped 128-byte packet handling (Set A & Set B 64-byte chunks).
  - Implemented 3-byte tuple decoding (`pad_index`, `d1`, `d2`) with 12-bit pressure extraction (`((d1 & 0xf) << 8) | d2`).
  - Implemented state-machine event dispatch matching NI's hardware service: `0x00` (Switch ON), `0x10` (Hit attack velocity ON), `0x20`/`0x30` (Switch/Hit OFF release), and `0x40` (continuous Aftertouch).
  - Added 16 RGB Pad LED control via indexed palette and brightness levels in Report `0x81`.
  - Added `examples/maschine_mk3/pad_rainbow.rs` demonstration and HTML screen visualizers (`screens/mk3_pad_matrix.html`, `screens/mk3_group_status.html`).
- **Maschine Mk2 Support**:
  - Added descriptor and hardware documentation for NI Maschine Mk2 (`17cc:1200`).
- **Kontrol S8 Mixer Protocol Implementation**:
  - Added all 20 analog mixer knobs across channels A, B, C, D (Gain, Hi EQ, Mid EQ, Low EQ, and Filter) to Report ID 2 (`sliders` packet).
  - Implemented 4-bit 1-byte resolution handling for Low EQ on Channels C and D (`max_value: 15`).
  - Added Master Tempo rotary encoder (`tempo_encoder`, Report 1 byte 3, 4-bit `wrap16`) and `mixer_tempo` button (byte 23 mask `0x04`).
  - Implemented `feature_report_leds` quirk architecture in core descriptor and background USB device thread (`device_thread.rs`) using EP0 Control Transfers (`SET_REPORT`, `0xF4`) for Cue/PFL (`0x26`), Filter On (`0x25`), and Direct Thru (`0x24`) LEDs.
  - Updated Kontrol S8 hardware documentation with complete mixer input/output and quirk details.
- **Core & LED Enhancements**:
  - Added `LedBuilder` for fluent and type-safe LED state construction.
  - Added multi-group LED batching and background worker thread dispatch.
- Bumped workspace crates to `v0.3.0`.

### v0.2.0
- Added GPU-accelerated screen diffing and blitting pipeline.
- Added WebView screen renderer via `encdr-view`.
- Initial Kontrol S8, D2, and Maschine Mk3 controller support.

## License

[GPL-3.0-or-later](LICENSE)
