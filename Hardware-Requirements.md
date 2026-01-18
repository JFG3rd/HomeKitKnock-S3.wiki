# Hardware Requirements

## Required Components

### Main Board
| Component | Description | Notes |
|-----------|-------------|-------|
| **Seeed Studio XIAO ESP32-S3 Sense** | Microcontroller with camera | Must be the "Sense" variant with OV2640 camera |

The XIAO ESP32-S3 Sense includes:
- ESP32-S3 chip with WiFi
- 8MB PSRAM (required for video streaming)
- 8MB Flash
- OV2640 camera module
- Microphone (for future audio support)

### Doorbell Button
| Component | Description |
|-----------|-------------|
| **Momentary push button** | Connected to GPIO5 (default) |
| **10kΩ resistor** | Pull-up resistor (optional if using internal pull-up) |

### Wiring
| Component | Description |
|-----------|-------------|
| **USB-C data cable** | For programming and power during development |
| **Jumper wires** | For button connection |

## Optional Components

### Power Supply
| Component | Description |
|-----------|-------------|
| **5V power supply** | For permanent installation |
| **USB-C breakout** | If not using USB cable |

### Enclosure
| Component | Description |
|-----------|-------------|
| **3D printed case** | Weather-resistant enclosure |
| **Mounting hardware** | Screws, brackets |

### Legacy Doorbell Integration
| Component | Description |
|-----------|-------------|
| **AC detector module** | Non-invasive sensing of 8V gong circuit |
| **Relay module** | If controlling existing gong |

## Wiring Diagram

### Basic Button Connection

```
GPIO5 (D4) ----[BUTTON]---- GND
```

The button should connect GPIO5 to ground when pressed.  The firmware uses the internal pull-up resistor. 

### Pin Configuration

| Function | GPIO Pin | Notes |
|----------|----------|-------|
| Doorbell Button | GPIO5 (D4) | Active LOW (press = connect to GND) |
| Camera | Various | Pre-configured for XIAO ESP32-S3 Sense |

> **Note:** The doorbell button pin is configured in `include/config.h`:
> ```c
> #define DOORBELL_BUTTON_PIN 5
> #define DOORBELL_BUTTON_ACTIVE_LOW 1
> #define DOORBELL_DEBOUNCE_MS 50
> ```

## Software Requirements

### Development Tools
| Software | Description |
|----------|-------------|
| **Visual Studio Code** | Code editor |
| **PlatformIO IDE** | VS Code extension for embedded development |
| **Git** | Version control |

### Integration Software
| Software | Description | Runs On |
|----------|-------------|---------|
| **Scrypted** | Smart home bridge software | Raspberry Pi, NAS, or PC |
| **FRITZ!Box** | Router with DECT phone support (optional) | N/A |

## Where to Buy

- **XIAO ESP32-S3 Sense**: [Seeed Studio](https://www.seeedstudio.com/XIAO-ESP32S3-Sense-p-5639.html), Amazon, AliExpress
- **Push buttons**: Any electronics supplier
- **Jumper wires**: Any electronics supplier

## Compatibility Notes

- This firmware is specifically designed for the **XIAO ESP32-S3 Sense**
- Other ESP32-S3 boards may work but require pin mapping changes in `include/camera_pins.h`
- The OV2640 camera is required; other cameras are not supported

---
[← Back to Home](Home) | [Next: Getting Started →](Getting-Started)