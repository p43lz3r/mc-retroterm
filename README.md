# mc-retroterm

A native macOS serial terminal for retro computing hardware — RC2014, Arduino,
ESP32, and other microcontroller boards. Built on the VT100/VT220/xterm
terminal engine from TeraTerm 5, ported to C99 as a headless library
(`libttcore`) and wrapped in a GTK3 GUI. Runs natively on Apple Silicon
(M1–M4) and Intel Macs.

## Features

- Serial port connection with configurable baud rate, data bits, parity, stop bits, flow control
- VT100/VT220/xterm terminal emulation (escape sequences, colors, cursor styles)
- XMODEM file transfer (send and receive, CRC and 1K-CRC modes)
- Intel HEX upload with configurable inter-line delay (for SCM/RomWBW debug monitors)
- Session logging to file with optional timestamps and TX recording
- 1000-line scrollback buffer with mouse wheel and keyboard navigation
- Copy to clipboard (click-drag selection, double-click word select, Ctrl+Shift+C)
- 13 keyboard shortcuts for all common operations
- Device auto-detection with priority sorting (Arduino/ESP32 first)
- Persistent settings (window geometry, serial config, appearance)

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon (M1/M2/M3/M4) or Intel Mac
- Xcode Command Line Tools
- Homebrew

## Installation

### 1. Install Xcode Command Line Tools

```sh
xcode-select --install
```

### 2. Install Homebrew (if not already installed)

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 3. Install dependencies

```sh
brew install cmake pkg-config gtk+3 adwaita-icon-theme
```

### 4. Set PKG_CONFIG_PATH

Add to `~/.zshrc` or `~/.bash_profile`:

```sh
export PKG_CONFIG_PATH="/opt/homebrew/lib/pkgconfig:/opt/homebrew/share/pkgconfig"
```

Then reload your shell: `source ~/.zshrc`

### 5. Build

```sh
git clone <repo-url>
cd ttcore-mac-port
mkdir build && cd build
cmake ..
make -j$(sysctl -n hw.logicalcpu)
```

### 6. Run

```sh
./gui/ttcore-gui
```

## Pre-built Binary (macOS)

If you prefer not to build from source, download the pre-built binary
from the [Releases](../../releases) page:

1. Download `mc-retroterm-macos-1.0.0.zip`
2. Unzip and drag `mc-retroterm.app` to your `/Applications` folder
3. On first launch, macOS may show a Gatekeeper warning.
   Go to System Settings → Privacy & Security and click "Open Anyway"

Note: the binary is not code-signed (no Apple Developer account required
to build or use it).

## USB-Serial Drivers

| Adapter | Driver | Notes |
|---------|--------|-------|
| Arduino / ESP32 (CDC-ACM) | Built into macOS 11+ | No driver needed |
| FTDI (FT232R, FT2232) | Built into macOS 11+ | No driver needed |
| CH340 / CH341 | WCH driver required | Download from [WCH](https://www.wch-ic.com/downloads/CH341SER_MAC_ZIP.html) |
| CP2102 / CP2104 | Silicon Labs DriverKit | Auto-installed on first connect |

## Connecting to a Device

1. Plug in your USB-serial adapter
2. Launch `ttcore-gui`
3. Select the port from the toolbar dropdown
   - `cu.usbmodem*` for Arduino / ESP32
   - `cu.usbserial*` for FTDI / CH340 / CP2102
4. Set the baud rate (default: 115200)
5. Click **Connect** (or press Ctrl+Shift+O)
6. Press reset on the target device if needed to see boot output

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Ctrl+Shift+O | Connect / Disconnect |
| Ctrl+Shift+D | Rescan Ports |
| Ctrl+Shift+N | Next Device |
| Ctrl+Shift+S | Serial Config |
| Ctrl+Shift+C | Copy |
| Ctrl+Shift+L | Clear Screen |
| Ctrl+Shift+T | Send Text |
| Ctrl+Shift+F | Send Text File |
| Ctrl+Shift+H | Send Intel HEX |
| Ctrl+Shift+X | XMODEM Send |
| Ctrl+Shift+R | XMODEM Receive |
| Ctrl+Shift+G | Start / Stop Log |
| Ctrl+Shift+B | Toggle Toolbar |

All shortcuts use Ctrl+Shift to avoid conflict with terminal control characters.

## File Transfer

### XMODEM Send

1. On the target device, start the XMODEM receive command (e.g. `xm r filename` on RomWBW)
2. In ttcore-gui: Transfer → Send File (XMODEM)
3. Select the file and choose CRC or 1K-CRC mode
4. Transfer starts automatically when the target sends its handshake

### XMODEM Receive

1. In ttcore-gui: Transfer → Receive File (XMODEM)
2. Choose the destination file and transfer mode
3. On the target device, start the XMODEM send command (e.g. `xm s filename` on RomWBW)
4. Progress is shown in the status bar

### Intel HEX Upload

1. In ttcore-gui: Transfer → Send Intel HEX
2. Select the `.hex` file and set the inter-line delay (default: 10 ms)
3. Lines are sent one at a time; transfer stops after the EOF record
4. Compatible with SCM debug monitors and RomWBW

## Troubleshooting

**Port not visible in dropdown**
Check that the USB cable is connected and the driver is installed. Press
Ctrl+Shift+D to rescan ports.

**CH340 adapter not recognized**
Install the WCH CH341 driver from
https://www.wch-ic.com/downloads/CH341SER_MAC_ZIP.html and restart your Mac.

**Terminal shows garbage characters**
The baud rate likely does not match the target device. Open Serial Config
(Ctrl+Shift+S) and set the correct baud rate.

**Font looks too small or too large**
Open Connection → Serial Config (Ctrl+Shift+S) and adjust the font
name and size in the Appearance section. Settings are saved automatically.

**macOS Gatekeeper blocks the application**
Since the binary is not code-signed, macOS may block it on first launch.
Go to System Settings → Privacy & Security, find ttcore-gui in the list,
and click "Open Anyway".

## Credits

- Terminal engine based on [TeraTerm 5](https://github.com/TeraTermProject/teraterm) by the TeraTerm Project (BSD license)
- GUI built with [GTK 3](https://gtk.org/) by the GNOME Project
- Ported to macOS / Apple Silicon by p43lz3r

## License

MIT

