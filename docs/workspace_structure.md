# Workspace Structure

```
encdr/
├── encdr/                  Core crate
│   ├── descriptors/        Built-in JSON device descriptors
│   │   ├── ni_komplete_kontrol_s25_mk1.json
│   │   ├── ni_komplete_kontrol_s49_mk1.json
│   │   ├── ni_komplete_kontrol_s49_mk2.json
│   │   ├── ni_komplete_kontrol_s49_mk3.json
│   │   ├── ni_komplete_kontrol_s61_mk1.json
│   │   ├── ni_komplete_kontrol_s61_mk2.json
│   │   ├── ni_komplete_kontrol_s61_mk3.json
│   │   ├── ni_komplete_kontrol_s88_mk1.json
│   │   ├── ni_komplete_kontrol_s88_mk2.json
│   │   ├── ni_komplete_kontrol_s88_mk3.json
│   │   ├── ni_kontrol_d2.json
│   │   ├── ni_kontrol_f1.json
│   │   ├── ni_kontrol_s2_mk1.json
│   │   ├── ni_kontrol_s2_mk2.json
│   │   ├── ni_kontrol_s4_mk2.json
│   │   ├── ni_kontrol_s4_mk3.json
│   │   ├── ni_kontrol_s5.json
│   │   ├── ni_kontrol_s8.json
│   │   ├── ni_kontrol_x1_mk1.json
│   │   ├── ni_kontrol_x1_mk2.json
│   │   ├── ni_kontrol_z1.json
│   │   ├── ni_kontrol_z2.json
│   │   ├── ni_maschine_jam.json
│   │   ├── ni_maschine_mikro_mk1.json
│   │   ├── ni_maschine_mikro_mk2.json
│   │   ├── ni_maschine_mikro_mk3.json
│   │   ├── ni_maschine_mk1.json
│   │   ├── ni_maschine_mk2.json
│   │   ├── ni_maschine_mk3.json
│   │   ├── ni_maschine_plus.json
│   │   ├── ni_maschine_studio.json
│   │   └── ni_traktor_kontrol_x1_mk3.json
│   └── src/
│       ├── lib.rs          Encdr facade + public API
│       ├── core/           Event types, descriptor model, LED types, errors
│       ├── device/         Packet parser, encoder state, LED builder, hooks
│       ├── screen/         GPU pipeline, format conversion, frame diff, protocol
│       └── usb/            Device thread, hotplug, transport
│
├── encdr-view/             WebView screen renderer (Linux, macOS, Windows)
│   └── src/
│       ├── lib.rs          ScreenView public API
│       ├── bridge.rs       Rust ↔ JS message passing
│       ├── webview.rs      Linux: GTK + WebKitGTK offscreen WebView
│       ├── capture.rs      Linux: pixel capture via WebKit snapshot
│       ├── webview_macos.rs  macOS: tao + wry offscreen WebView
│       ├── capture_macos.rs  macOS: pixel capture via WKWebView takeSnapshot
│       ├── webview_windows.rs  Windows: tao + wry offscreen WebView
│       └── capture_windows.rs  Windows: pixel capture via WebView2 CapturePreview
│
├── encdr-skia/             GPU-accelerated Skia 2D screen renderer (Vulkan)
│   └── src/
│       └── lib.rs          SkiaRenderer public API
│
├── examples/               Collection of examples organized by controller
│   ├── komplete_kontrol/   Komplete Kontrol Mk1, Mk2 & Mk3 examples (e.g. kk_mk1_vegas, kk_mk2_vegas)
│   ├── kontrol_d2/         D2 examples (e.g. d2_screen_test, d2_vegas)
│   ├── kontrol_f1/         F1 examples (e.g. f1_vegas)
│   ├── kontrol_s2/         S2 Mk1 & Mk2 examples (e.g. s2_mk1_vegas, s2_mk2_vegas)
│   ├── kontrol_s4/         S4 Mk2 & Mk3 examples (e.g. s4_mk2_vegas, s4_mk3_vegas)
│   ├── kontrol_s5/         S5 examples (e.g. s5_vegas)
│   ├── kontrol_s8/         S8 examples (e.g. s8_monitor, s8_screen_test, s8_vegas)
│   ├── kontrol_x1_mk1/     X1 Mk1 examples (e.g. x1_mk1_vegas)
│   ├── kontrol_x1_mk2/     X1 Mk2 examples (e.g. x1_mk2_vegas)
│   ├── kontrol_x1_mk3/     X1 Mk3 examples (e.g. x1_mk3_test)
│   ├── kontrol_z1/         Z1 examples (e.g. z1_vegas)
│   ├── kontrol_z2/         Z2 examples (e.g. z2_vegas)
│   ├── maschine_jam/       Maschine Jam examples (e.g. jam_scroller)
│   ├── maschine_mikro/     Maschine Mikro Mk1, Mk2, Mk3 examples (e.g. mikro_mk1/mk2/mk3_vegas)
│   ├── maschine_mk1/       Maschine Mk1 examples (e.g. mk1_vegas)
│   ├── maschine_mk2/       Maschine Mk2 examples (e.g. mk2_vegas)
│   ├── maschine_mk3/       Maschine Mk3 examples (e.g. mk3_screen_test, mk3_vegas, pad_response)
│   ├── maschine_plus/      Maschine Plus examples (e.g. plus_vegas)
│   ├── maschine_studio/    Maschine Studio examples (e.g. studio_vegas)
│   ├── mixer/              Mixer and LED testing examples
│   └── utils/              General utilities (e.g. probe, monitor)
│
├── s8_discovery/           Scripts used during the mapping of the S8 HID address space (experimental)
│
├── screens/                HTML screen templates
│   ├── d2_controls.html    D2 control visualizer (DOM/SVG)
│   ├── mk3_left.html       Mk3 left screen (Canvas)
│   └── mk3_right.html      Mk3 right screen (Canvas)
│
└── docs/                   Detailed documentation
    ├── usage.md            How to use the crate
    ├── quickstart.md       Step-by-step tutorial
    ├── api_reference.md    Complete API reference
    ├── ni_palette.md       NI LED colour palette reference
    ├── workspace_structure.md  Workspace layout overview
    └── hardware/           Hardware reference documents for all supported devices
```
