# Encdr Programmer Reference & API Documentation

This document provides a comprehensive API reference for [`encdr`](../encdr/src/lib.rs) and [`encdr-view`](../encdr-view/src/lib.rs). It covers every public struct, enum, trait, and function, accompanied by signatures, field breakdowns, error states, and working code examples.

---

## Table of Contents

1. [Core Facade: `Encdr`](#1-core-facade-encdr)
2. [Configuration: `EncdrConfig`](#2-configuration-encdrconfig)
3. [Device Identifiers: `DeviceId`](#3-device-identifiers-deviceid)
4. [Hardware Events: `Event`](#4-hardware-events-event)
5. [LED Values & NI Palette: `LedValue`](#5-led-values--ni-palette-ledvalue)
6. [Seven-Segment Displays: `SevenSegment`](#6-seven-segment-displays-sevensegment)
7. [Jog Wheel LED Rings: `JogRing`, `JogDeck`, `JogRingMode`](#7-jog-wheel-led-rings-jogring-jogdeck-jogringmode)
8. [Pixel Formats: `PixelFormat`](#8-pixel-formats-pixelformat)
9. [GPU Acceleration: `GpuContext`](#9-gpu-acceleration-gpucontext)
10. [Custom Packet Decoders: `PacketHook`](#10-custom-packet-decoders-packethook)
11. [Error Handling: `EncdrError`](#11-error-handling-encdrerror)
12. [Device Descriptors & Runtime Introspection](#12-device-descriptors--runtime-introspection)
13. [WebView Offscreen Renderer: `encdr-view`](#13-webview-offscreen-renderer-encdr-view)
14. [Skia 2D Canvas Renderer: `encdr-skia`](#14-skia-2d-canvas-renderer-encdr-skia)

---

## 1. Core Facade: `Encdr`

Defined in [`encdr::Encdr`](../encdr/src/lib.rs#L36-L42).

`Encdr` is the top-level facade managing USB discovery, descriptor registries, background I/O threads, and event dispatch channels.

### Methods

#### `pub fn new(config: EncdrConfig) -> Result<Self>`
Initializes the runtime. Registers built-in hardware descriptors (unless disabled via config) and any directories specified in `config.descriptor_dirs`.

```rust
use encdr::{Encdr, EncdrConfig};

let mut encdr = Encdr::new(EncdrConfig::default())?;
```

#### `pub fn scan(&mut self) -> Result<Vec<DeviceId>>`
Enumerates active USB devices using `nusb`. Matches connected devices against loaded descriptors by `vendor_id` and `product_id`. For each matching controller:
1. Detaches host OS kernel drivers if required by descriptor quirks (`detach_kernel_driver` on Linux).
2. Claims control and screen interfaces with automatic platform fallbacks:
   - **Raw USB (`nusb`)**: Used first whenever the OS allows claiming the USB interface directly.
   - **OS HID Stack (`hidapi`)**: On macOS (`IOHIDManager`), Windows (`HidUsb`), and Linux (when built with `--features hid` or forced via `ENCDR_FORCE_HID=1`), interrupt-only HID interfaces that the OS keeps bound to its own driver are opened automatically through the native HID stack. Zero-padded OS HID input reports (e.g. 42-byte reports padded to 64 bytes) are automatically matched to the longest declared packet that fits.
   - **NI Hardware Service (`quirks.ni_service`)**: On Windows (named pipes) and macOS (`CFMessagePort`s), if a bulk screen interface cannot be claimed over raw USB (or `ENCDR_FORCE_SERVICE=1` is set) and the descriptor declares `quirks.ni_service` (e.g. Maschine Mk3), Encdr connects to the running `NIHardwareService` / `NIHardwareAgent` and routes full and partial screen blits through it.
   - **Fault-Tolerant Partial Claiming**: If an individual interface cannot be opened, Encdr logs a warning and continues with the remaining interfaces rather than aborting the device connection (only failing if no interface can be claimed at all).
3. Spawns dedicated background worker threads for input polling, screen blitting, LED flushing, and (when using the NI service route) instance control-state monitoring.
4. Emits an `Event::DeviceConnected` event.

Returns a vector of newly connected [`DeviceId`](#3-device-identifiers-deviceid)s.

```rust
let new_devices = encdr.scan()?;
println!("Discovered {} new controllers", new_devices.len());
```

#### `pub fn wait_for_controller(&mut self, filter: impl Into<ControllerFilter>) -> Result<DeviceId>`
Waits until a controller matching the specified [`ControllerFilter`](#controllerfilter) is connected.

- If a compatible controller is already connected at the time of call, returns its `DeviceId` immediately without blocking.
- If not connected, logs an informational message via `tracing::info!` specifying which controllers are supported:
  `Waiting for a compatible controller to be connected (supported: NI Maschine Mk3)...`
- Blocks gracefully (yielding the CPU) while monitoring USB hotplug events until a matching controller is plugged in.
- Once connected, logs `Controller connected: <Name> (<VID>:<PID>)` via `tracing::info!`, emits [`Event::DeviceConnected`](#4-hardware-events-event) onto the event channel, and returns the new [`DeviceId`].

```rust
// Match by name or substring:
let device_id = encdr.wait_for_controller("Maschine Mk3")?;

// Match by multiple supported models:
let device_id = encdr.wait_for_controller(&["Maschine Mk3", "Maschine Plus"])?;

// Match by USB VID/PID:
let device_id = encdr.wait_for_controller((0x17cc, 0x1600))?;

// Match any supported hardware:
let device_id = encdr.wait_for_any_controller()?;
```

#### `pub fn wait_for_controller_timeout(&mut self, filter: impl Into<ControllerFilter>, timeout: Duration) -> Result<DeviceId>`
Same as [`wait_for_controller`](#pub-fn-wait_for_controller), but times out with `Err(EncdrError::DeviceNotFound(...))` if no compatible controller connects within `timeout`.

```rust
use std::time::Duration;

let device_id = encdr.wait_for_controller_timeout(&["Maschine Mk3"], Duration::from_secs(10))?;
```

#### `pub fn is_connected(&self, device_id: DeviceId) -> bool`
Returns `true` if the specified controller is currently physically connected to USB and actively communicating, or `false` if it has been unplugged or disconnected.

```rust
if encdr.is_connected(device_id) {
    encdr.set_led(device_id, "play", LedValue::Bright);
}
```

#### `pub fn set_supported_controllers(&self, filter: impl Into<ControllerFilter>)`
Sets or updates the filter used by the background hotplug thread to determine which controllers to connect automatically.

#### `pub fn clear_supported_controllers(&self)`
Clears any controller filter, allowing all supported hardware recognized by loaded descriptors to auto-connect on hotplug.

#### `pub fn events(&self) -> &crossbeam_channel::Receiver<Event>`
Returns a reference to the lock-free SPSC/MPSC crossbeam channel receiver. All input events from all connected hardware devices are delivered here.

```rust
let events = encdr.events().clone();
while let Ok(event) = events.try_recv() {
    // Process event
}
```

#### `pub fn set_led(&self, device_id: DeviceId, name: &str, value: LedValue)`
Updates an LED state by control name. Matches against the first LED group containing a control with that name.

- `device_id`: Target device.
- `name`: Identifier as declared in the device descriptor JSON (e.g. `"play"`, `"pad_1"`).
- `value`: State to assign ([`LedValue::Off`](#5-led-values--ni-palette-ledvalue), [`LedValue::Dim`](#5-led-values--ni-palette-ledvalue), [`LedValue::Bright`](#5-led-values--ni-palette-ledvalue), [`LedValue::Single`](#5-led-values--ni-palette-ledvalue), or [`LedValue::Rgb`](#5-led-values--ni-palette-ledvalue)).

```rust
use encdr::LedValue;

// Single-color LED
encdr.set_led(device_id, "play", LedValue::Single(255));

// RGB LED (automatically mapped to hardware palette or direct RGB offsets)
encdr.set_led(device_id, "pad_1", LedValue::Rgb { r: 255, g: 0, b: 0 });
```

#### `pub fn reassert_led(&self, device_id: DeviceId, name: &str, value: LedValue)`
Sets an LED and forces its matching LED group or HID feature report to be resent even if Encdr's cached value is unchanged. Useful when the hardware can alter an LED independently of Encdr's state cache (e.g., switching a Traktor Kontrol S8 channel between software control and Direct Thru). Repeated `set_led` calls continue to suppress identical writes.

```rust
encdr.reassert_led(device_id, "mixer_direct_thru_a", LedValue::Bright);
```

#### `pub fn set_led_in_group(&self, device_id: DeviceId, group: &str, name: &str, value: LedValue)`
Targeted LED update specifying both the report/buffer group and control name. Essential for controllers with overlapping names across separate USB output reports (such as Maschine Studio or Traktor Kontrol S4 Mk3).

```rust
encdr.set_led_in_group(device_id, "buttons", "play", LedValue::Single(255));
encdr.set_led_in_group(device_id, "pad_leds", "group_a", LedValue::Rgb { r: 0, g: 255, b: 0 });
```

#### `pub fn set_led_strip(&self, device_id: DeviceId, name: &str, values: &[u8])`
Updates an array of single-color LEDs (e.g. touchstrips, level meters, or jogwheel LED rings).

- `name`: Name of the strip control (e.g. `"touchstrip_blue"`, `"jogwheel_ring"`).
- `values`: Slice of brightness bytes (0–255) corresponding to each segment.

```rust
let ring_pattern = [255u8; 32];
encdr.set_led_strip(device_id, "jogwheel_ring", &ring_pattern);
```

#### `pub fn set_led_strip_in_group(&self, device_id: DeviceId, group: &str, name: &str, values: &[u8])`
Sets a multi-segment strip within an explicit buffer group.

```rust
let left_meter = [128u8; 16];
encdr.set_led_strip_in_group(device_id, "master_meters", "meter_left", &left_meter);
```

#### `pub fn set_display_brightness(&self, device_id: DeviceId, level: u8)`
Sets the screen backlight brightness on supported color screen controllers (such as Maschine Mk3 and Maschine Plus) via USB HID feature reports `0xf8` / `0xf9`.

- `device_id`: Target device.
- `level`: Backlight brightness percentage (0–100). The hardware default is 20%; Encdr automatically initializes to 100% on connection.

```rust
encdr.set_display_brightness(device_id, 100);
```

#### `pub fn set_seven_segment(&self, device_id: DeviceId, name: &str, seg: SevenSegment)`
Updates a 7-segment display control by name, writing the raw segment bitmask (`bit 0 = a` .. `bit 6 = g`, `bit 7 = dp`) to the hardware.

```rust
use encdr::SevenSegment;

// Display digit '8' with decimal point
encdr.set_seven_segment(device_id, "left_loop_digit_1", SevenSegment::from_char('8').with_dot(true));
```

#### `pub fn set_seven_segment_in_group(&self, device_id: DeviceId, group: &str, name: &str, seg: SevenSegment)`
Sets a 7-segment display control within an explicit LED buffer group.

```rust
encdr.set_seven_segment_in_group(device_id, "loop_displays", "left_loop_digit_1", SevenSegment::from_char('4'));
```

#### `pub fn set_seven_segment_str(&self, device_id: DeviceId, digit_left: &str, digit_right: &str, text: &str)`
Sets a dual-digit 7-segment display from a text string. Decimal points attached to characters (e.g. `"1."` or `"1.6"`) are automatically merged onto the preceding digit's decimal point.

```rust
// Displays '1.' on left digit and '6' on right digit
encdr.set_seven_segment_str(device_id, "left_loop_digit_1", "left_loop_digit_2", "1.6");
```

#### `pub fn set_loop_display(&self, device_id: DeviceId, digit_left: &str, digit_right: &str, beats: f32, active: bool)`
Encodes standard DJ loop lengths (e.g., `32`, `16`, `8`, `4`, `2`, `1`, `0.5`, `0.25`, `0.125`) across two digits. If `active` is true, the decimal point on the right digit is illuminated.

```rust
// Displays '.2.' indicating an active 1/2 beat loop (or '.2' if inactive)
encdr.set_loop_display(device_id, "left_loop_digit_1", "left_loop_digit_2", 0.5, true);
```

```

#### `pub fn set_jog_ring_needle(&self, device_id: DeviceId, deck: JogDeck, position: u16, color: LedValue)`
Sets the motorized / haptic jog wheel LED ring on a Traktor Kontrol S4 Mk3 to single needle indicator mode.
- `deck`: [`JogDeck::Left`](#jogdeck) or [`JogDeck::Right`](#jogdeck)
- `position`: Needle tick offset (`0..2879`, where 2880 is a full revolution)
- `color`: [`LedValue::Rgb`](#ledvalue) (automatically converted to NI packed palette byte) or [`LedValue::Single`](#ledvalue)

```rust
use encdr::{JogDeck, LedValue};

encdr.set_jog_ring_needle(device_id, JogDeck::Left, 720, LedValue::Rgb { r: 0, g: 255, b: 255 });
```

#### `pub fn set_jog_ring_mode(&self, device_id: DeviceId, deck: JogDeck, mode: JogRingMode, position: u16, color: LedValue)`
Sets an S4 Mk3 jog wheel LED ring to an explicit hardware mode:
- `mode`: [`JogRingMode`](#jogringmode) (`Off`, `DimFlash`, `Needle`, `RingFlash`, `DimSpot`, or `Addressable`)

```rust
use encdr::{JogDeck, JogRingMode, LedValue};

encdr.set_jog_ring_mode(device_id, JogDeck::Right, JogRingMode::RingFlash, 0, LedValue::Rgb { r: 255, g: 0, b: 0 });
```

#### `pub fn set_jog_ring_leds(&self, device_id: DeviceId, deck: JogDeck, leds: &[u8])`
Sets the 32 individually addressable LEDs on an S4 Mk3 jog wheel ring (mode 5).

```rust
let ring = [0x7Fu8; 32];
encdr.set_jog_ring_leds(device_id, JogDeck::Right, &ring);
```

#### `pub fn set_jog_ring(&self, device_id: DeviceId, deck: JogDeck, ring: &JogRing)`
Convenience method setting an S4 Mk3 jog wheel ring from a [`JogRing`](#jogring) buffer helper.

```rust
use encdr::{JogDeck, JogRing};

let spinner = JogRing::spinner(16, 8, 0x7F);
encdr.set_jog_ring(device_id, JogDeck::Left, &spinner);
```

#### `pub fn set_jog_ring_off(&self, device_id: DeviceId, deck: JogDeck)`
Turns off the jog wheel ring for the specified deck.

```rust
encdr.set_jog_ring_off(device_id, JogDeck::Left);
```

#### `pub fn sync_jog_ring_from_event(&self, event: &Event, color: LedValue) -> Option<(JogDeck, u16)>`
Synchronizes the jog wheel ring needle spot directly with an incoming jog wheel event in real time.
- Handles both manual spin and motorized turntable platter rotation.
- Automatically matches `"left_jog_pos"` and `"right_jog_pos"` absolute position events.
- Returns `Some((deck, ticks))` if the event was an S4 Mk3 jog wheel event and updated the ring, or `None` otherwise.

```rust
// Inside event processing loop:
if let Some((deck, ticks)) = encdr.sync_jog_ring_from_event(&event, LedValue::Rgb { r: 0, g: 255, b: 255 }) {
    // LED needle is updated in 1:1 hardware sync with the physical wheel!
}
```

#### `pub fn sync_jog_ring_normalized(&self, device_id: DeviceId, deck: JogDeck, normalized: f32, color: LedValue)`
Synchronizes the jog wheel needle position from a normalized angle (`0.0 .. 1.0`, where 0.0 is 12 o'clock and 1.0 is 360°).

```rust
encdr.sync_jog_ring_normalized(device_id, JogDeck::Left, 0.25, LedValue::Rgb { r: 0, g: 255, b: 0 }); // 3 o'clock (90°)
```

#### `pub fn sync_jog_ring_radians(&self, device_id: DeviceId, deck: JogDeck, radians: f32, color: LedValue)`
Synchronizes the jog wheel needle position from an angle in radians (`0.0 .. 2*PI`).

```rust
encdr.sync_jog_ring_radians(device_id, JogDeck::Right, std::f32::consts::PI, LedValue::Rgb { r: 255, g: 0, b: 0 }); // 6 o'clock (180°)
```

#### `pub fn sync_jog_ring_position(&self, device_id: DeviceId, deck: JogDeck, ticks: u16, color: LedValue)`
Synchronizes the jog wheel needle spot directly with an absolute tick position (`0..2879`).

```rust
encdr.sync_jog_ring_position(device_id, JogDeck::Left, 1440, LedValue::Rgb { r: 255, g: 255, b: 0 });
```



#### `pub fn has_control(&self, device_id: DeviceId) -> bool`
Returns `true` if this process currently owns the hardware device (inputs, screens, and LEDs), or `false` while another client (such as Native Instruments' Maschine software) has focus on the hardware.

On Windows and macOS, when the Maschine Mk3 is connected alongside NI's background hardware service (`NIHardwareService` / `NIHardwareAgent`), pressing the controller's **Instance** button hands the hardware back and forth between NI software and Encdr:
- **When control is lost (`has_control` becomes `false`)**:
  - **Inputs**: Encdr immediately emits synthetic release events (`Event::Button { pressed: false }`, `Event::Touch { touched: false }`, `Event::Grid { pressure: 0.0 }`) for any currently held buttons, capacitive touches, touch strips, or pads so the application cannot be left with stuck notes or modifiers. Further incoming HID/USB input events are suppressed while the other client owns the hardware, while physical state (including relative encoder raw positions) continues tracking silently in the background.
  - **Screens & LEDs**: Submitted screen frames and LED updates continue to be recorded in `ScreenManager` and `LedBuilder` state, but no USB/service transfers are sent to the hardware.
- **When control is regained (`has_control` becomes `true`)**:
  - **Inputs**: Input event delivery resumes cleanly without false relative encoder jumps or duplicate presses for controls that remained held across the hand-off.
  - **Screens & LEDs**: Encdr automatically redraws every screen in full from its latest retained frame and rewrites all LED groups and feature-report LEDs.

Returns `true` for controllers that do not share hardware via the NI service and for unknown `DeviceId`s. [`ScreenView::poll`](#pub-fn-pollself-encdr-encdr) and [`DualScreenView::poll`](#pub-fn-pollself-encdr-encdr-1) check `has_control` automatically to skip expensive WebView snapshots while another application owns the hardware.

```rust
if encdr.has_control(device_id) {
    // Render and submit custom CPU/GPU frame only when Encdr owns the displays
    encdr.submit_screen(device_id, "left", &rgba_pixels);
}
```

#### `pub fn screen_backlog(&self, device_id: DeviceId) -> usize`
Returns the number of submitted screen frames waiting in the background device thread queue for the specified controller (returns `0` for unknown `DeviceId`s).

Each queued frame represents one additional frame of display latency. Producers (such as 60 FPS Skia render loops or WebView poll cycles) that generate frames faster than the USB bus drains can query `screen_backlog`:
- If `screen_backlog > 1`, skip or throttle frame generation until the queue clears to 0 or 1.
- Guarantees the controller screens always render the freshest interaction state rather than lagging behind a backlog of stale buffered frames.

```rust
// Render loop queue pacing:
if encdr.screen_backlog(device_id) <= 1 {
    dual_screen.draw(&encdr, |canvas| {
        // Draw 60 FPS oscilloscope / visualizer
    })?;
}
```

#### `pub fn submit_screen(&self, device_id: DeviceId, screen: &str, pixels: &[u8])`
Submits a raw frame of `RGBA8888` pixel bytes to a specified display. The frame is fed through the GPU compute pipeline, converted to the display's native format (e.g., BGR565 or 1-bit Mono), dirty-rect diffed against the previous frame, and transferred via USB.

```rust
let rgba = vec![0u8; 480 * 272 * 4]; // Black frame
encdr.submit_screen(device_id, "left", &rgba);
```

#### `pub fn submit_screen_with_format(&self, device_id: DeviceId, screen: &str, pixels: &[u8], format: PixelFormat)`
Submits a raw frame with an explicit [`PixelFormat`](#6-pixel-formats-pixelformat). Supplying the display's native format directly bypasses GPU format conversion.

```rust
use encdr::PixelFormat;

let bgr_pixels = vec![0u8; 480 * 272 * 2]; // Native BGR565-BE
encdr.submit_screen_with_format(device_id, "left", &bgr_pixels, PixelFormat::Bgr565Be);
```

#### `pub fn submit_screen_owned(&self, device_id: DeviceId, screen: &str, pixels: Vec<u8>)`
#### `pub fn submit_screen_owned_with_format(&self, device_id: DeviceId, screen: &str, pixels: Vec<u8>, format: PixelFormat)`
Zero-copy variants of `submit_screen` / `submit_screen_with_format` that accept an owned `Vec<u8>`, avoiding an extra per-frame buffer copy when the caller already owns the pixel buffer.

#### `pub fn submit_dual_screen(&self, device_id: DeviceId, left_screen: &str, right_screen: &str, pixels: &[u8])`
Submits a single combined double-width frame of `RGBA8888` pixels (e.g. `960x272` for dual `480x272` screens or `640x240` for dual `320x240` screens).

Encdr splits the frame horizontally before feeding each half independently through format conversion, frame diffing, and USB transfer. If one display's content is unchanged, zero USB packets are transmitted for that screen.

```rust
let dual_rgba = vec![0u8; 960 * 272 * 4]; // 960x272 double-width canvas
encdr.submit_dual_screen(device_id, "left", "right", &dual_rgba);
```

#### `pub fn submit_dual_screen_with_format(&self, device_id: DeviceId, left_screen: &str, right_screen: &str, pixels: &[u8], format: PixelFormat)`
Submits a single combined double-width frame with an explicit [`PixelFormat`](#6-pixel-formats-pixelformat).

```rust
use encdr::PixelFormat;

let dual_bgr = vec![0u8; 960 * 272 * 2];
encdr.submit_dual_screen_with_format(device_id, "left", "right", &dual_bgr, PixelFormat::Bgr565Be);
```

#### `pub fn submit_dual_screen_owned(&self, device_id: DeviceId, left_screen: &str, right_screen: &str, pixels: Vec<u8>)`
#### `pub fn submit_dual_screen_owned_with_format(&self, device_id: DeviceId, left_screen: &str, right_screen: &str, pixels: Vec<u8>, format: PixelFormat)`
Zero-copy variants of `submit_dual_screen` / `submit_dual_screen_with_format` taking an owned `Vec<u8>` pixel buffer.

> **Cargo features**: `encdr` enables the `gpu` feature (`wgpu` + `bytemuck`) by default. For headless, MIDI-bridge, or LED-only apps that do not need GPU acceleration, build with `default-features = false` to drop `wgpu` completely and use the CPU conversion fallback.

#### `pub fn load_descriptor_dir(&mut self, path: impl AsRef<Path>) -> Result<()>`
Loads all JSON device descriptors located in a directory.

```rust
encdr.load_descriptor_dir("./custom_hardware/")?;
```

#### `pub fn load_descriptor_json(&mut self, json: &str) -> Result<Arc<DeviceDescriptor>>`
Parses and registers an individual device descriptor from a JSON string. Returns a reference-counted handle to the loaded descriptor.

```rust
let desc = encdr.load_descriptor_json(include_str!("my_controller.json"))?;
```

#### `pub fn device_descriptor(&self, device_id: DeviceId) -> Option<&Arc<DeviceDescriptor>>`
Returns the cached [`DeviceDescriptor`](#10-device-descriptors--runtime-introspection) of an active device.

```rust
if let Some(desc) = encdr.device_descriptor(device_id) {
    println!("Device: {} ({} screens)", desc.name, desc.screens.len());
}
```

#### `pub fn connected_devices(&self) -> Vec<DeviceId>`
Returns a list of all currently active [`DeviceId`](#3-device-identifiers-deviceid) instances.

#### `pub fn loaded_descriptors(&self) -> Vec<Arc<DeviceDescriptor>>`
Returns all loaded descriptors in the registry.

#### `pub fn disconnect(&mut self, device_id: DeviceId)`
Performs a graceful clean exit on the specified controller:
1. If `has_control(device_id)` is `true`, submits the default screensaver image as the final frame across all color screens (or clears monochrome displays) and clears all illuminated LEDs to off (both standard output groups and feature-report quirk LEDs). If another client currently owns the hardware (`has_control(device_id)` is `false`), the screensaver and LED clear are skipped so the other client's displays and LEDs are left undisturbed.
2. Synchronously joins worker threads to guarantee all transfers are completed before releasing claimed interfaces.
3. Removes the device from the active device list.

#### `pub fn shutdown(&mut self)`
Disconnects all active devices and cleanly terminates worker threads using the clean exit procedure. Also invoked automatically when `Encdr` is dropped.

#### `pub fn clean_exit(&mut self)`
Explicit clean shutdown method. Submits the screensaver image to all screens, extinguishes all lit LEDs, and disconnects all controllers. Alias for `shutdown()`.

```rust
// In application shutdown handler or exit path:
encdr.clean_exit();
```

---

## 2. Configuration: `EncdrConfig`

Defined in [`encdr::EncdrConfig`](../encdr/src/lib.rs#L24-L32).

```rust
pub struct EncdrConfig {
    pub gpu: Option<GpuContext>,
    pub descriptor_dirs: Vec<String>,
    pub skip_builtins: bool,
    pub auto_hotplug: bool,
    pub supported_controllers: Option<ControllerFilter>,
}
```

### Fields

| Field | Type | Default | Description |
| ----- | ---- | ------- | ----------- |
| `gpu` | `Option<GpuContext>` | `None` | Shared `wgpu` device and queue. If `None`, Encdr creates its own high-performance GPU context. |
| `descriptor_dirs` | `Vec<String>` | `vec![]` | Additional filesystem directories scanned for `.json` device descriptors at startup. |
| `skip_builtins` | `bool` | `false` | When `true`, built-in descriptors (D2, S8, S5, S4, S2, Mk3, etc.) are omitted from the registry. |
| `auto_hotplug` | `bool` | `true` | When `true`, a background hotplug monitor automatically discovers, connects, and re-connects supported USB hardware controllers. |
| `supported_controllers` | `Option<ControllerFilter>` | `None` | Optional hardware filter. When set, only matching controllers will be connected automatically. |

### `ControllerFilter`

Defined in [`encdr::ControllerFilter`](../encdr/src/usb/hotplug.rs).

Expresses which controllers an application supports:
- `ControllerFilter::Any`: Any recognized hardware controller.
- `ControllerFilter::Name(String)`: Case-insensitive name, normalized name (e.g. `"maschine_mk3"` or `"Maschine Mk3"`), or hex VID:PID string (e.g. `"0x17cc:0x1600"`).
- `ControllerFilter::Names(Vec<String>)`: List of supported model names.
- `ControllerFilter::Id(u16, u16)`: Specific USB `(vendor_id, product_id)`.
- `ControllerFilter::Ids(Vec<(u16, u16)>)`: List of supported USB `(vendor_id, product_id)` pairs.
- `ControllerFilter::Custom(Arc<dyn Fn(&DeviceDescriptor) -> bool + Send + Sync>)`: Custom predicate.

Implements `From` for `&str`, `String`, `&[&str]`, `[&str; N]`, `Vec<String>`, `(u16, u16)`, and `&[(u16, u16)]` for ergonomic usage.

---

## 3. Device Identifiers: `DeviceId`

Defined in [`encdr::core::event::DeviceId`](../encdr/src/core/event.rs#L7-L24).

```rust
#[derive(Clone, Copy, Debug, Eq, PartialEq, Hash)]
pub struct DeviceId(u64);
```

An opaque 64-bit identifier encoding the USB bus, device address, vendor ID, and product ID.
- Implements `Display`: Formats as `dev:0001000217cc1600`.
- Implements `Hash`, `Eq`, and `Copy` for use in hash maps and collections.

---

## 4. Hardware Events: `Event`

Defined in [`encdr::core::event::Event`](../encdr/src/core/event.rs#L29-L69).

Every hardware input event carries the source `DeviceId` and an interned `&'static str` identifier corresponding to the JSON descriptor. Because names are interned when descriptors load, no string allocations occur during event polling.

```rust
#[derive(Debug, Clone)]
pub enum Event {
    DeviceConnected {
        id: DeviceId,
        descriptor: Arc<DeviceDescriptor>,
    },
    DeviceDisconnected {
        id: DeviceId,
    },
    Button {
        device: DeviceId,
        name: &'static str,
        pressed: bool,
    },
    Slider {
        device: DeviceId,
        name: &'static str,
        value: f32,
    },
    Encoder {
        device: DeviceId,
        name: &'static str,
        delta: i32,
    },
    EncoderFine {
        device: DeviceId,
        name: &'static str,
        delta: f32,
    },
    Touch {
        device: DeviceId,
        name: &'static str,
        touched: bool,
    },
    Grid {
        device: DeviceId,
        name: &'static str,
        index: u8,
        pressure: f32,
    },
}
```

### Event Variants

- `DeviceConnected`: Fired when a supported USB device is plugged in or detected by `scan()`.
- `DeviceDisconnected`: Fired when a device is unplugged or disconnected via `disconnect()`.
- `Button`: Triggered by mechanical buttons or momentary switches. `pressed` is `true` on keydown, `false` on release.
- `Slider`: Continuous potentiometer, linear fader, touchstrip position, or analog knob. `value` is normalized between `0.0` and `1.0`.
- `Encoder`: Stepped rotary encoder. `delta` is signed (typically `+1` clockwise, `-1` counter-clockwise).
- `EncoderFine`: High-resolution endless dial, capacitive knob rotation, or jogwheel. `delta` is a floating-point delta scaled by the descriptor's `scale` factor.
- `Touch`: Capacitive touch sensor (e.g. knob tops, touchstrip surfaces). `touched` is `true` while contact is maintained.
- `Grid`: Drum pad or velocity grid event. `index` is pad index (0-based) and `pressure` is normalized pressure (`0.0` to `1.0`).

### Helper Methods

```rust
impl Event {
    /// Returns the DeviceId associated with this event.
    pub fn device_id(&self) -> DeviceId;
}
```

---

## 5. LED Values & NI Palette: `LedValue`

Defined in [`encdr::core::led::LedValue`](../encdr/src/core/led.rs#L2-L86).

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum LedValue {
    Off,
    Backlight,
    Dim,
    Bright,
    Single(u8),
    Rgb { r: u8, g: u8, b: u8 },
}
```

### Constants

| Constant | Value | Description |
| :--- | :--- | :--- |
| `LedValue::OFF` | `LedValue::Off` | Off state |
| `LedValue::BACKLIGHT` | `LedValue::Backlight` | Subtle backlight level |
| `LedValue::DIM` | `LedValue::Dim` | Dim / idle level (1 LED illuminated) |
| `LedValue::BRIGHT` | `LedValue::Bright` | Bright / active level (active / full illumination) |
| `LedValue::MAX` | `LedValue::Single(255)` | Maximum drive level |
| `LedValue::NI_OFF` | `0` (`0x00`) | Raw byte for NI single-color button off state |
| `LedValue::NI_BACKLIGHT`| `9` (`0x09`) | Raw byte for NI single-color button backlight |
| `LedValue::NI_DIM` | `34` (`0x22`) | Raw byte for NI single-color button dim / idle |
| `LedValue::NI_BRIGHT` | `127` (`0x7F`) | Raw byte for NI single-color button bright / active |
| `LedValue::NI_MAX` | `255` (`0xFF`) | Raw byte for NI single-color button maximum drive |

### Methods

#### `pub fn brightness(&self) -> u8`
Returns the effective brightness (0–255) of the value.
- `Off`: `0`
- `Backlight`: `9` (`LedValue::NI_BACKLIGHT`)
- `Dim`: `34` (`LedValue::NI_DIM`)
- `Bright`: `127` (`LedValue::NI_BRIGHT`)
- `Single(b)`: `b`
- `Rgb { r, g, b }`: $\max(r, g, b)$

#### `pub fn to_ni_single_byte(pct: u8) -> u8`
Converts a brightness percentage ($0..100$) to the Native Instruments single-color button byte format:
- `0`: Off (`0x00`)
- `7`: Backlight (`0x09` = 9)
- `27`: Dim / idle (`0x22` = 34)
- `100`: Bright / active (`0x7F` = 127)

#### `pub fn single_percent(pct: u8) -> Self`
Convenience constructor returning `LedValue::Off` for $0$, or `LedValue::Single(to_ni_single_byte(pct))` for $1..=100$.

#### `pub fn to_ni_palette_byte(r: u8, g: u8, b: u8) -> u8`
Maps an 8-bit RGB color to the Native Instruments packed 1-byte hardware palette format used by Maschine Mk3, Maschine Mikro Mk3, and Komplete Kontrol Mk2:
- `0x00`: Off
- Bits 7..2: Palette color index (1..17), listed with every byte value in the [NI LED Colour Palette](ni_palette.md)
- Bits 1..0: 2-bit intensity level (0..3)

```rust
let ni_byte = LedValue::to_ni_palette_byte(255, 0, 0); // Red at full brightness -> 0x07
```

### Multi-Target & Protocol-Aware Mapping Semantics

When `LedValue::Backlight`, `LedValue::Dim`, or `LedValue::Bright` is dispatched via `set_led` or `set_led_in_group`, `LedBuilder` automatically tailors output to the hardware target type and the descriptor's configured [`LedProtocol`](#5-led-values--ni-palette-ledvalue):
- **Single (Monochrome Button LED):**
  - **`linear_7bit`** (Maschine Mk3, Maschine Plus, Maschine Jam, Traktor S2/S4 Mk3, etc.): `Backlight` emits `9` (`0x09`), `Dim` emits `34` (`0x22`), `Bright` emits `127` (`0x7F`).
  - **`linear_8bit`** (Maschine Studio, Maschine Mk2, Traktor S4/S5/S8, etc.): `Backlight` emits `18` (`0x12`), `Dim` emits `68` (`0x44`), `Bright` emits `255` (`0xFF`).
  - **`nhl2`** (Mikro Mk3, KK Mk2/Mk3, X1 Mk3): Inverted active-low comparator where `Dim` emits `228` (`0xE4`) and `Bright` emits `158` (`0x9E`).
  - Descriptors can also declare explicit `backlight_value`, `dim_value`, and `bright_value` overrides per LED group.
- **RGB LEDs:** `Backlight` emits `(20, 20, 20)`, `Dim` emits `(64, 64, 64)`, `Bright` emits `(255, 255, 255)`.
- **Indexed Palette LEDs:** by default `Backlight` emits `(17 << 2) | 0`, `Dim` emits `(17 << 2) | 1`, `Bright` emits `(17 << 2) | 3` (all white). A descriptor can override these per LED, because the [white levels](ni_palette.md#white) are not in brightness order on the Mk3.

---

## 6. Seven-Segment Displays: `SevenSegment`

Defined in [`encdr::core::seven_segment::SevenSegment`](../encdr/src/core/seven_segment.rs#L16-L195).

Controllers like the Traktor Kontrol S4 MK2, Traktor Kontrol X1 MK2, and Traktor Kontrol F1 feature multi-digit 7-segment LED displays. The `SevenSegment` struct models segment bitmasks, character translation, brightness conversion, and DJ loop length formatting.

### Segment Layout & Bitmask Constants

```text
      -- a (bit 0, 0x01) --
     |                     |
  f (bit 5, 0x20)       b (bit 1, 0x02)
     |                     |
      -- g (bit 6, 0x40) --
     |                     |
  e (bit 4, 0x10)       c (bit 2, 0x04)
     |                     |
      -- d (bit 3, 0x08) --     * dp (bit 7, 0x80)
```

| Constant | Value | Description |
|---|---|---|
| `SEG_A` | `0x01` | Top horizontal segment |
| `SEG_B` | `0x02` | Top right vertical segment |
| `SEG_C` | `0x04` | Bottom right vertical segment |
| `SEG_D` | `0x08` | Bottom horizontal segment |
| `SEG_E` | `0x10` | Bottom left vertical segment |
| `SEG_F` | `0x20` | Top left vertical segment |
| `SEG_G` | `0x40` | Center horizontal segment |
| `SEG_DP` | `0x80` | Decimal point / status dot |
| `BLANK` | `0x00` | All segments off |

### Constructors & Conversion Methods

#### `pub const fn from_mask(mask: u8) -> Self`
Creates a `SevenSegment` instance directly from a raw 8-bit segment bitmask.

#### `pub const fn raw_mask(&self) -> u8`
Returns the raw 8-bit segment bitmask.

#### `pub const fn with_dot(mut self, dot: bool) -> Self`
Sets or clears the decimal point segment (`SEG_DP`).

#### `pub const fn has_dot(&self) -> bool`
Returns `true` if the decimal point segment is illuminated.

#### `pub fn from_char(c: char) -> Self`
Translates alphanumeric characters (`'0'..'9'`, `'a'..'z'`, `'-'`, `'_'`, `'='`, `'/'`, `'.'`) to their 7-segment representation.

#### `pub fn from_digit(digit: u8) -> Self`
Translates a numeric digit or hexadecimal nibble (`0..=15`) to its 7-segment representation.

#### `pub fn to_brightness_array(&self, on_brightness: u8, off_brightness: u8) -> [u8; 8]`
Decomposes the 7-segment bitmask into an 8-byte array of segment brightnesses `[a, b, c, d, e, f, g, dp]` for controllers where each segment is individually addressed as an LED channel.

#### `pub fn encode_str(s: &str) -> Vec<Self>`
Parses a string into a sequence of `SevenSegment` instances. Embedded periods (`'.'`) are merged into the preceding character's decimal point.

#### `pub fn encode_loop_length(beats: f32, loop_active: bool) -> [Self; 2]`
Encodes standard DJ loop beat lengths following Native Instruments Traktor notation. Whole beats count normally (`32`, `16`, ` 8`, ` 4`, ` 2`, ` 1`), while sub-beat fractions count in reverse with the decimal point lit (`.2` for 1/2 beat, `.4` for 1/4 beat, `.8` for 1/8 beat, `1.6` for 1/16 beat, `3.2` for 1/32 beat). When `loop_active` is true, the decimal point on `right` is illuminated.

```rust
use encdr::SevenSegment;

// Encode a 1/4 beat loop (inactive)
let [left, right] = SevenSegment::encode_loop_length(0.25, false);
assert_eq!(left, SevenSegment::from_char('.'));
assert_eq!(right, SevenSegment::from_char('4'));

// Encode a 1/2 beat loop (active)
let [left, right] = SevenSegment::encode_loop_length(0.5, true);
assert_eq!(left, SevenSegment::from_char('.'));
assert_eq!(right, SevenSegment::from_char('2').with_dot(true));
```

---

## 7. Jog Wheel LED Rings: `JogRing`, `JogDeck`, `JogRingMode`

Defined in [`encdr::core::jog_ring`](../encdr/src/core/jog_ring.rs).

Models the dual motorized/haptic jog wheel LED rings on the Traktor Kontrol S4 MK3 (USB Output Report `0x32`).

### `JogDeck`
Identifies the deck for jog wheel operations:
- `JogDeck::Left` (Deck A/C, index 0)
- `JogDeck::Right` (Deck B/D, index 1)

### `JogRingMode`
Hardware operating modes supported by the S4 MK3 ring controller:
| Mode | Value | Description |
|---|---|---|
| `JogRingMode::Off` | `0` | All ring LEDs off |
| `JogRingMode::DimFlash` | `1` | Dim pulsing/flashing ring |
| `JogRingMode::Needle` | `2` | Single illuminated needle indicator (0..2879 ticks) |
| `JogRingMode::RingFlash` | `3` | Full ring flash with base color |
| `JogRingMode::DimSpot` | `4` | Dim spot indicator (0..2879 ticks) |
| `JogRingMode::Addressable` | `5` | 32 individually addressable LEDs |

### `JogRing`
Helper struct for constructing 32-segment ring buffers:
- `JogRing::new() -> Self`: All 32 LEDs off.
- `JogRing::solid(val: u8) -> Self`: All 32 LEDs set to brightness / palette byte.
- `JogRing::spinner(head_idx: usize, tail_len: usize, head_val: u8) -> Self`: Rotating spinner with fading tail.
- `JogRing::meter(fill_count: usize, val: u8) -> Self`: Arc meter fill (0..=32 segments).
- `set(&mut self, index: usize, val: u8)`: Sets segment index with modulo 32 wrapping.
- `set_led(&mut self, index: usize, val: LedValue)`: Sets segment converting `LedValue::Rgb` to NI palette byte.
- `as_bytes(&self) -> &[u8; 32]`: Returns reference to underlying 32-byte array.

### `JogWheelTracker`
Helper struct for tracking angular rotation from manual or motorized movements:
- `JogWheelTracker::new() -> Self`: Starts at tick 0.
- `from_ticks(ticks: u16) -> Self`: Starts at specified tick (0..2879).
- `set_position(&mut self, ticks: u16)`: Sets absolute tick position.
- `set_normalized(&mut self, normalized: f32)`: Sets position from normalized 0.0..1.0 value.
- `set_radians(&mut self, radians: f32)`: Sets position from angle in radians (0.0 .. 2*PI).
- `advance(&mut self, delta: f32, ticks_per_unit: f32)`: Advances position by encoder delta or motor displacement.
- `current_ticks(&self) -> u16`: Returns current tick position (0..2879).
- `current_normalized(&self) -> f32`: Returns current position as normalized 0.0..1.0.
- `current_segment(&self) -> usize`: Returns current 32-segment LED index (0..31).

---

## 8. Pixel Formats: `PixelFormat`

Defined in [`encdr::core::descriptor::PixelFormat`](../encdr/src/core/descriptor.rs#L318-L335).

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum PixelFormat {
    Bgr565Be,
    Rgb565Le,
    Rgb888,
    Rgba8888,
    Mono,
    /// ST7529 5-bit grayscale, 3 pixels per 2 bytes, inverted (Maschine Mk1)
    St7529Gray5,
}
```

### Methods

#### `pub fn bytes_per_pixel(&self) -> usize`
Returns byte density per pixel (`2` for BGR565/RGB565, `3` for RGB888, `4` for RGBA8888, and `1` for Mono and St7529Gray5, which are packed below a byte per pixel).

#### `pub fn black_fill(&self) -> u8`
Returns the native byte value that fills a frame with black (`0xFF` for the inverted St7529Gray5, `0x00` otherwise).

---

## 9. GPU Acceleration: `GpuContext`

Defined in [`encdr::screen::gpu::GpuContext`](../encdr/src/screen/gpu.rs#L5-L36).

```rust
pub struct GpuContext {
    pub device: Arc<wgpu::Device>,
    pub queue: Arc<wgpu::Queue>,
}
```

### Constructors

#### `pub async fn new() -> Option<Self>`
Creates a standalone GPU context requesting a high-performance adapter (`Vulkan`, `Metal`, or `DX12`).

```rust
let gpu = GpuContext::new().await.expect("Failed to initialize GPU");
```

#### `pub fn from_existing(device: Arc<wgpu::Device>, queue: Arc<wgpu::Queue>) -> Self`
Wraps existing `wgpu` device and queue instances from a host application to eliminate redundant context creation and memory overhead.

---

## 10. Custom Packet Decoders: `PacketHook`

Defined in [`encdr::device::hooks::PacketHook`](../encdr/src/device/hooks.rs#L6-L16).

```rust
pub trait PacketHook: Send + Sync + 'static {
    /// Intercepts raw USB input packets before standard generic JSON parsing.
    /// Return `true` to consume the packet (skipping default parsing),
    /// or `false` to let the generic parser process it.
    fn on_packet(
        &mut self,
        device_id: DeviceId,
        packet: &[u8],
        events: &mut Vec<Event>,
    ) -> bool;
}
```

---

## 11. Error Handling: `EncdrError`

Defined in [`encdr::core::error::EncdrError`](../encdr/src/core/error.rs#L4-L34).

```rust
#[derive(thiserror::Error, Debug)]
pub enum EncdrError {
    #[error("USB error: {0}")]
    Usb(#[from] nusb::Error),

    #[error("USB transfer error: {0}")]
    Transfer(#[from] nusb::transfer::TransferError),

    #[error("Descriptor error: {0}")]
    Descriptor(String),

    #[error("JSON parse error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Device not found: {0}")]
    DeviceNotFound(String),

    #[error("Device disconnected")]
    Disconnected,

    #[error("Screen not found: {0}")]
    ScreenNotFound(String),

    #[error("LED not found: {0}")]
    LedNotFound(String),

    #[error("GPU error: {0}")]
    Gpu(String),
}

pub type Result<T> = std::result::Result<T, EncdrError>;
```

---

## 12. Device Descriptors & Runtime Introspection

Defined in [`encdr::core::descriptor`](../encdr/src/core/descriptor.rs).

Descriptors provide a complete declarative specification of a hardware controller.

### `DeviceDescriptor`
```rust
pub struct DeviceDescriptor {
    pub name: String,
    pub manufacturer: String,
    pub vendor_id: HexU16,
    pub product_id: HexU16,
    pub interfaces: Vec<InterfaceDesc>,
    pub input_packets: Vec<InputPacketDesc>,
    pub leds: Vec<LedLayoutDesc>,
    pub screens: Vec<ScreenDesc>,
    pub quirks: QuirksDesc,
}
```

#### Introspection Methods
- `pub fn control_count(&self) -> usize`: Returns the count of all mapped inputs across all input packets.
- `pub fn all_inputs(&self) -> impl Iterator<Item = &InputItemDesc>`: Enumerates all controls (buttons, sliders, encoders).
- `pub fn interface_by_id(&self, id: &str) -> Option<&InterfaceDesc>`: Finds an interface descriptor by string name (e.g. `"control"`, `"screen"`).

### `ScreenDesc`
```rust
pub struct ScreenDesc {
    pub name: String,
    pub interface: String,
    pub width: u16,
    pub height: u16,
    pub pixel_format: PixelFormat,
    pub full_blit: ScreenBlitDesc,
    pub partial_blit: Option<PartialBlitDesc>,
    pub protocol: Option<ScreenProtocol>,
}
```
- `pixel_count(&self) -> usize`: Width $\times$ Height.
- `byte_size(&self) -> usize`: Total frame byte buffer size.

### `QuirksDesc` & `NiServiceQuirkDesc`
Defined in [`encdr::core::descriptor::QuirksDesc`](../encdr/src/core/descriptor.rs#L536-L563).

```rust
pub struct QuirksDesc {
    pub dual_handle: bool,
    pub detach_kernel_driver: bool,
    pub touchstrip: Option<TouchstripQuirksDesc>,
    pub feature_report_leds: Option<FeatureReportLedsQuirkDesc>,
    pub init_writes: Vec<InitWriteDesc>,
    pub ni_service: Option<NiServiceQuirkDesc>,
}

pub struct NiServiceQuirkDesc {
    /// Product ID the NI hardware service identifies the device by (e.g. `0x1600` for Maschine Mk3).
    pub product_id: HexU16,
    /// Interface ID whose screens can be drawn through the NI hardware service (e.g. `"screen"`).
    pub screen_interface: String,
}
```

| Field | Type | Description |
| ----- | ---- | ----------- |
| `dual_handle` | `bool` | Claims separate USB interface handles when control and screen endpoints reside on distinct USB interfaces. |
| `detach_kernel_driver` | `bool` | Detaches the OS kernel driver (`usbhid` on Linux) before claiming USB interfaces. |
| `touchstrip` | `Option<TouchstripQuirksDesc>` | Heartbeat byte indices required when updating touchstrip LEDs. |
| `feature_report_leds` | `Option<FeatureReportLedsQuirkDesc>` | EP0 `SET_REPORT` feature-report LED mapping (e.g. Traktor Kontrol S8 Cue/Filter/Thru LEDs). |
| `init_writes` | `Vec<InitWriteDesc>` | One-shot byte sequences sent on connect after input reads are queued (e.g. Maschine Mk1 `0x0b` init, Kontrol S8 `[0xf3, 0x01]` mixer unlock). Set `"feature_report": true` on an entry to transmit via HID `SET_REPORT` feature report instead of the interface's OUT endpoint. |
| `ni_service` | `Option<NiServiceQuirkDesc>` | Enables the NI hardware service screen route on Windows (named pipes) and macOS (`CFMessagePort`s) when the USB screen interface cannot be claimed directly, and tracks instance-button ownership hand-offs (`Encdr::has_control`). |

### Environment Variables & Cargo Features

| Name | Type | Description |
| ---- | ---- | ----------- |
| `ENCDR_FORCE_SERVICE=1` | Env Var | On Windows and macOS, forces `quirks.ni_service` screens through the NI hardware service even if the raw USB screen interface could be claimed directly. |
| `ENCDR_FORCE_HID=1` | Env Var | Forces interrupt-only HID interfaces through `hidapi` even when raw USB (`nusb`) could claim them. |
| `hid` | Cargo Feature | Enables the `hidapi` (`linux-static-hidraw`) backend on Linux (always enabled on macOS and Windows). |

---

## 13. WebView Offscreen Renderer: `encdr-view`

Defined in [`encdr-view::ScreenView`](../encdr-view/src/lib.rs#L61-L70).

`encdr-view` renders modern web content (HTML, CSS, SVG, Canvas, WebGL) offscreen in a hardware-sized WebView and pipes pixel captures directly into Encdr's screen pipeline.

### Loading Content: `ScreenContent`
```rust
pub enum ScreenContent {
    /// Inline HTML string content.
    Html(String),
    /// Path to an HTML file on disk.
    File(String),
}
```

### `ScreenView` Methods

#### `pub fn new(encdr: &Encdr, device_id: DeviceId, screen_name: &str, content: ScreenContent, visible: bool) -> Result<Self, String>`
Creates a new offscreen WebView renderer sized precisely to the target screen's dimensions.
- `device_id`: Connected device handle.
- `screen_name`: Name of display as defined in descriptor (e.g. `"left"`, `"right"`, `"main"`).
- `content`: HTML source code or file path.
- `visible`: If `true`, opens a desktop window preview (useful for UI debugging).

```rust
use encdr_view::{ScreenContent, ScreenView};

let view = ScreenView::new(
    &encdr,
    device_id,
    "left",
    ScreenContent::File("./screens/deck.html".to_string()),
    false, // headless offscreen
)?;
```

#### `pub fn send(&self, channel: &str, data: serde_json::Value)`
Dispatches a JSON message to JavaScript running inside the WebView. In the page, this triggers the `window.encdr.onMessage(channel, data)` callback.

```rust
view.send("track_info", serde_json::json!({
    "title": "Strobe",
    "bpm": 128.0,
    "elapsed": 142.5
}));
```

#### `pub fn pump_events() -> bool`
Drives platform windowing and event loops. **Must be called periodically in the application loop**:
- **Linux**: Pumps GTK iteration (`gtk::main_iteration_do(false)`).
- **macOS / Windows**: Pumps `tao` event queue.

```rust
// In your application loop:
ScreenView::pump_events();
```

#### `pub fn is_frame_ready(&self) -> bool`
Returns `true` if the WebView's DOM/CSS compositor has rendered new pixels since the last capture.

#### `pub fn capture_and_submit(&self, encdr: &Encdr) -> Result<(), String>`
Immediately grabs the composited surface using platform-native capture mechanisms (Cairo snapshot on Linux, `takeSnapshot` on macOS, `CapturePreview` on Windows) and submits the RGBA buffer to Encdr. Does nothing while another client has the hardware (see `Encdr::has_control`); a pending frame stays flagged, so the next call after control returns captures the page as it is then.

```rust
view.capture_and_submit(&encdr)?;
```

#### `pub fn poll(&self, encdr: &Encdr)`
Convenience method: checks `is_frame_ready()`, and if true, captures and submits the new frame to Encdr.

```rust
view.poll(&encdr);
```

#### `pub fn load_html(&self, html: &str) -> Result<(), String>`
Replaces the currently loaded HTML page with new HTML markup dynamically.

#### `pub fn eval(&self, js: &str) -> Result<(), String>`
Executes an arbitrary JavaScript string within the WebView runtime.

#### `pub fn device_id(&self) -> DeviceId`
Returns the `DeviceId` associated with this view.

#### `pub fn screen_name(&self) -> &str`
Returns the target screen identifier string.

---

### `DualScreenView` Methods

Defined in [`encdr-view::DualScreenView`](../encdr-view/src/lib.rs#L224-L394).

`DualScreenView` hosts a single offscreen WebView sized to `(left_width + right_width) x height` (e.g. `960x272` on Maschine Mk3 / KK Mk2 / Traktor S8, or `640x240` on Traktor S4 Mk3). 

#### Advantages over Two Separate `ScreenView`s:
- **50% RAM & CPU savings**: Runs only 1 WebKit/WebView2 browser engine instance instead of 2.
- **Single DOM/State tree**: Animate or layout UI components seamlessly across both displays using standard CSS grid or flexbox (`width: 50%` per deck or screen half).
- **Zero-cost diffing preserved**: Before sending across USB, Encdr slices the frame in half. If one screen's content has not changed, zero USB packets are transmitted for that screen.

#### `pub fn new(encdr: &Encdr, device_id: DeviceId, content: ScreenContent, visible: bool) -> Result<Self, String>`
Creates a new double-width WebView renderer defaulting to screen names `"left"` and `"right"`.

```rust
use encdr_view::{ScreenContent, DualScreenView};

let dual_view = DualScreenView::new(
    &encdr,
    device_id,
    ScreenContent::File("./ui/dual_screen.html".to_string()),
    false,
)?;
```

#### `pub fn new_with_screens(encdr: &Encdr, device_id: DeviceId, left_screen: &str, right_screen: &str, content: ScreenContent, visible: bool) -> Result<Self, String>`
Creates a new double-width WebView renderer with custom screen identifiers.

#### `pub fn capture_and_submit(&self, encdr: &Encdr) -> Result<(), String>`
Captures the double-width surface and dispatches it via `encdr.submit_dual_screen_with_format`. Does nothing while another client has the hardware (see [`Encdr::has_control`](#pub-fn-has_controlself-device_id-deviceid---bool)); a pending frame stays flagged, so the next call after control returns captures the page as it is then.

#### `pub fn pump_events() -> bool`
Pumps the platform event loop (equivalent to `ScreenView::pump_events()`). Call regularly in your main loop.

#### `pub fn poll(&self, encdr: &Encdr)`
Checks `is_frame_ready()`, and if new content was composited, captures and submits the dual-screen frame to Encdr.

```rust
// Application loop:
DualScreenView::pump_events();
dual_view.poll(&encdr);
```

#### `pub fn send(&self, channel: &str, data: serde_json::Value)`
Dispatches a JSON event to `window.encdr.onMessage(channel, data)` across the shared WebView page.

#### `pub fn load_html(&self, html: &str) -> Result<(), String>`
Replaces the currently loaded HTML page.

#### `pub fn eval(&self, js: &str) -> Result<(), String>`
Executes arbitrary JavaScript within the shared WebView.

#### `pub fn left_screen_name(&self) -> &str`
Returns the left display identifier string.

#### `pub fn right_screen_name(&self) -> &str`
Returns the right display identifier string.

---

## 14. Skia 2D Canvas Renderer: `encdr-skia`

The `encdr-skia` crate provides high-performance 2D vector and raster graphics rendering directly on the GPU using Google's Skia graphics library via `skia-safe` (with headless Vulkan Ganesh acceleration).

It offers a lightweight, high-framerate alternative to `encdr-view` when you don't need a full browser engine and DOM, making it ideal for 60 FPS audio oscilloscopes, peak meters, interactive vector dials, and real-time waveforms.

### Key Types

- [`SkiaScreenView`](../encdr-skia/src/screen.rs): Manages a GPU-accelerated Skia surface for an individual controller display.
- [`SkiaDualScreenView`](../encdr-skia/src/dual_screen.rs): Manages a single double-width Skia canvas (e.g. 960×272 on Maschine Mk3/Studio/S8) spanning both displays seamlessly.
- [`SkiaGpuContext`](../encdr-skia/src/gpu.rs): Initializes a headless Vulkan device (`ash`) and Skia Ganesh `DirectContext`. Falls back automatically to CPU rasterization if no Vulkan device is available.

### Re-exported Skia Types

`encdr-skia` re-exports essential Skia graphics primitives directly from `skia-safe`:
- `Canvas`, `Surface`, `Paint`, `PaintStyle`, `Color`
- `Path`, `PathBuilder`, `Rect`, `RRect`, `Point`
- `Font`, `Typeface`, `FontMgr`, `ColorType`, `AlphaType`

### Dual-Screen Rendering Example

```rust
use encdr::{Encdr, EncdrConfig};
use encdr_skia::{Color, Font, Paint, PaintStyle, Rect, SkiaDualScreenView};

let mut encdr = Encdr::new(EncdrConfig::default())?;
let device_id = encdr.scan()?[0];

// Automatically detects display names ("left", "right") and geometry
let mut dual_screen = SkiaDualScreenView::for_device(&encdr, device_id)?;

// Draw closure pattern: automatically submits frame on completion
dual_screen.draw(&encdr, |canvas| {
    canvas.clear(Color::from_rgb(18, 20, 26));

    let mut paint = Paint::default();
    paint.set_color(Color::from_rgb(56, 189, 248));
    paint.set_anti_alias(true);

    // Left display (0..480)
    canvas.draw_rect(Rect::from_xywh(20.0, 20.0, 440.0, 232.0), &paint);

    // Right display (480..960)
    paint.set_color(Color::from_rgb(239, 68, 68));
    canvas.draw_circle((720.0, 136.0), 60.0, &paint);
})?;
```

### Manual Drawing & Submitting

```rust
// Obtain mutable reference to the underlying Skia Canvas
let canvas = dual_screen.canvas();
canvas.clear(Color::BLACK);
// ... perform draw commands ...

// Submit the rendered frame through Encdr's GPU pipeline
dual_screen.submit(&encdr)?;
```

### Reconnecting Devices

Both `SkiaScreenView` and `SkiaDualScreenView` provide `set_device_id(&mut self, device_id: DeviceId)` to re-target an existing Skia surface after a controller disconnects and reconnects under a new USB address.

### Cargo Features

`encdr-skia` enables the `vulkan` feature (`ash` + `skia-safe/vulkan`) by default. Build with `default-features = false` for CPU-only Skia rasterization without Vulkan dependencies.

### End-to-End Pipeline Execution

When using `SkiaDualScreenView::submit` or `SkiaScreenView::submit`:
1. Skia rasterizes directly to an offscreen Vulkan render target in GPU memory (or CPU raster surface if Vulkan is unavailable/disabled).
2. The rendered surface is read into Encdr's `run_screens` worker (coalescing any queued stale frames).
3. Encdr runs a single fused VRAM-resident GPU submission (`convert -> diff -> extract_bounds -> prev_frame update`) with `prev_frame` kept permanently in VRAM (or falls back to CPU if the `gpu` feature is disabled or no GPU is available).
4. Static frames read back only 20 bytes (zero pixel copies); partial updates read back only the aligned dirty sub-rectangle.
5. The full or partial blit bytes are transferred directly to the controller's USB endpoint.
