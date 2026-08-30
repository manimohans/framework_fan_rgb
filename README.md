# Cortinarius

A lightweight Rust tool for controlling RGB lighting on Framework Desktop fans. This is a fork of [framework_fan_rgb](https://github.com/manimohans/framework_fan_rgb) with a simplified, streamlined codebase.

Features both a desktop GUI and command-line interface, layered on top of the `framework_lib` crate.

## Features

- **Desktop GUI (egui/eframe)** with 8 color pickers, presets, and real-time control
- **Color parsing** supporting hex (`0xRRGGBB`, `#RRGGBB`) and decimal formats
- **Driver selection** for EC transport (`portio`, `cros_ec`, or Windows HID)
- **12 preset palettes** including Spectrum, Matrix, Ember, and more
- **Auto-apply mode** for immediate updates on every change
- **Lighting toggle** to turn the fan RGB on/off

## Prerequisites

- Rust 1.74+ (Ubuntu 24.04 LTS ships 1.75)
- libusb and hidapi development libraries
- **Administrative privileges** (sudo/Administrator) required for EC access and SMBIOS checks

## Building

```bash
cargo build --release
```

Both the GUI and library depend on `framework_lib`, which is vendored in the repository.

## Usage

### Launch the GUI

```bash
sudo cargo run --release
```

Or after building:

```bash
sudo ./target/release/cortinarius
```

### Install the GUI

```bash
cargo build --release
sudo install -m 0755 target/release/cortinarius /usr/local/bin/cortinarius

# Launch anytime with:
sudo cortinarius
```

## License

BSD-3-Clause (matches upstream `framework_lib`)
