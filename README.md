# ESP32 MicroPython Starter

A starter project for ESP32 development with MicroPython. This repository provides a streamlined setup for flashing firmware and deploying code to ESP32 microcontrollers.

## Prerequisites

- Python 3.8+
- `uv` package manager ([installation guide](https://docs.astral.sh/uv/getting-started/installation/))
- ESP32 or ESP32-C6 board
- USB-to-serial cable (or built-in USB port on some boards)

## Quick Start

### 1. Project Initialization

Install dependencies and set up the development environment:

```shell
uv sync
```

### 2. Prepare Your Device

Identify your device's serial port:

```shell
uv run mpremote devs
```

This will display connected devices, typically shown as `/dev/cu.usbmodem*` (macOS/Linux) or `COM*` (Windows).

### 3. Flash MicroPython Firmware

1. **Download firmware** from [micropython.org](https://micropython.org/download/esp32c6/)

2. **Erase the device flash:**
   ```shell
   esptool --port <YOUR_SERIAL_PORT> erase_flash
   ```

3. **Flash the firmware:**
   ```shell
   esptool --port <YOUR_SERIAL_PORT> --baud 460800 write_flash 0 ESP32_GENERIC_C6-20260406-v1.28.0.bin
   ```

   Replace `<YOUR_SERIAL_PORT>` with your device's port (e.g., `/dev/cu.usbmodem14201`)

### 4. Upload Your Code

Deploy the main application to your device:

```shell
mpremote cp src/main.py :main.py
```

## Project Structure

```
esp32-starter/
├── src/
│   └── main.py           # Main application code
├── firmware/             # Firmware files and utilities
├── pyproject.toml        # Project dependencies and metadata
└── README.md             # This file
```

## Useful Commands

| Command | Purpose |
|---------|---------|
| `mpremote devs` | List connected devices and serial ports |
| `mpremote cp src/main.py :main.py` | Upload code to device |
| `mpremote repl` | Connect to device REPL (interactive shell) |
| `mpremote reset` | Restart the device |
| `esptool --help` | View esptool options |

## Troubleshooting

**Device not found:**
- Check USB cable connection
- Try different USB port
- Verify device drivers are installed
- Run `uv run mpremote devs` to confirm detection

**Permission denied on serial port:**
- macOS/Linux: May need `sudo` or to add user to dialout group
- Check device permissions: `ls -la /dev/cu.usbmodem*`

**Failed to connect to device:**
- Ensure correct serial port is used
- Try resetting the device before flashing
- Verify firmware compatibility with your ESP32 variant

## Recommended VS Code Extensions

For an optimal development experience, install these VS Code extensions:

| Extension | Publisher | Purpose |
|-----------|-----------|---------|
| [Python](https://marketplace.visualstudio.com/items?itemName=ms-python.python) | Microsoft | Python language support and debugging |
| [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance) | Microsoft | Python language server with advanced features |
| [Ruff](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff) | Astral Software | Ruff linter and formatter for Python |
| [Serial Monitor](https://marketplace.visualstudio.com/items?itemName=ms-vscode.vscode-serial-monitor) | Microsoft | Monitor serial port output |

VS Code will automatically suggest these extensions when you open the workspace. You can also install them manually via the Extensions Marketplace or using the command line:

```shell
code --install-extension ms-python.python
code --install-extension ms-python.vscode-pylance
code --install-extension charliermarsh.ruff
code --install-extension ms-vscode.vscode-serial-monitor
```

## Resources

- [MicroPython Documentation](https://docs.micropython.org/)
- [ESP32 MicroPython Docs](https://docs.micropython.org/en/latest/esp32/quickref.html)
- [esptool Documentation](https://docs.espressif.com/projects/esptool/en/latest/)
- [uv Documentation](https://docs.astral.sh/uv/)
