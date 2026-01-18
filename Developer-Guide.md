# Developer Guide

Technical information for developers and advanced users.

## Project Structure

```
HomeKitKnock-S3/
├── src/                    # Firmware source code
│   ├── main.cpp           # Main application
│   ├── sip_client.cpp     # SIP protocol implementation
│   ├── tr064_client.cpp   # TR-064 client
│   ├── rtsp_server.cpp    # RTSP streaming
│   ├── cameraAPI.cpp      # Camera REST endpoints
│   ├── cameraStream.cpp   # MJPEG streaming
│   ├── wifi_ap.cpp        # AP mode / provisioning
│   └── logger.cpp         # Event logging
├── include/               # Header files
│   ├── config.h           # Pin definitions
│   ├── camera_pins.h      # Camera pin mappings
│   ├── sip_client.h       # SIP interface
│   └── ... 
├── data/                  # LittleFS files
│   ├── style.css          # Web UI styles
│   └── favicon.ico        # Browser icon
├── docs/                  # Documentation
├── platformio.ini         # Build configuration
└── README.md
```

## Building from Source

### Prerequisites

- VS Code with PlatformIO extension
- Git
- USB-C data cable

### Clone and Build

```bash
git clone https://github.com/JFG3rd/HomeKitKnock-S3.git
cd HomeKitKnock-S3
pio run
```

### Upload Firmware

```bash
pio run -t upload
```

### Upload Filesystem

```bash
pio run -t uploadfs
```

## Creating OTA Update Files

OTA (Over-The-Air) updates allow you to update the firmware without a USB connection. 

> **Note:** OTA functionality is planned for a future release.  This section documents how to prepare OTA-compatible firmware files.

### Method 1: Generate Binary with PlatformIO

1. **Build the firmware:**
   ```bash
   pio run
   ```

2. **Locate the binary:**
   ```
   . pio/build/seeed_xiao_esp32s3/firmware.bin
   ```

3. **This file can be used for OTA updates** once the OTA endpoint is implemented.

### Method 2: Export Binaries

```bash
pio run -t buildfs        # Build filesystem image
pio run                   # Build firmware
```

Output files:
- `.pio/build/seeed_xiao_esp32s3/firmware.bin` - Main firmware
- `.pio/build/seeed_xiao_esp32s3/littlefs.bin` - Filesystem image

### OTA Update File Format

For future OTA implementation, the following files are needed:

| File | Description | Size (approx) |
|------|-------------|---------------|
| `firmware.bin` | Main application | ~1.1 MB |
| `littlefs.bin` | Web UI assets | ~64 KB |

### Implementing OTA Updates

To add OTA capability to the firmware, you would:

1. **Add ArduinoOTA library** to `platformio.ini`:
   ```ini
   lib_deps = 
       ... 
       ArduinoOTA
   ```

2. **Initialize OTA in setup()**:
   ```cpp
   #include <ArduinoOTA.h>
   
   void setup() {
       // ... existing setup code ...
       
       ArduinoOTA.setHostname("esp32-doorbell");
       ArduinoOTA.setPassword("your-ota-password");
       
       ArduinoOTA.onStart([]() {
           // Stop camera/RTSP before update
       });
       
       ArduinoOTA.onEnd([]() {
           // Update complete
       });
       
       ArduinoOTA.begin();
   }
   ```

3. **Handle OTA in loop()**:
   ```cpp
   void loop() {
       ArduinoOTA.handle();
       // ... existing loop code ...
   }
   ```

4. **Upload via OTA**:
   ```bash
   pio run -t upload --upload-port <device-ip>
   ```

### Web-Based OTA Upload (Advanced)

For a web-based OTA interface, add an upload endpoint:

```cpp
server.on("/update", HTTP_POST, 
    [](AsyncWebServerRequest *request) {
        request->send(200, "text/plain", 
            Update.hasError() ? "FAIL" : "OK");
        ESP. restart();
    },
    [](AsyncWebServerRequest *request, String filename, 
       size_t index, uint8_t *data, size_t len, bool final) {
        if (!index) {
            Update.begin(UPDATE_SIZE_UNKNOWN);
        }
        Update.write(data, len);
        if (final) {
            Update. end(true);
        }
    }
);
```

### Partition Table

The default partition scheme for XIAO ESP32-S3:

| Partition | Size | Purpose |
|-----------|------|---------|
| nvs | 20 KB | Non-volatile storage |
| otadata | 8 KB | OTA state |
| app0 | 1. 5 MB | Main application |
| app1 | 1.5 MB | OTA application |
| spiffs | 1.5 MB | LittleFS data |

## Configuration Options

### Pin Configuration (`include/config.h`)

```c
#define DOORBELL_BUTTON_PIN 5       // GPIO for button
#define DOORBELL_BUTTON_ACTIVE_LOW 1 // 1 = active low, 0 = active high
#define DOORBELL_DEBOUNCE_MS 50     // Debounce time in ms
```

### Camera Model (`include/camera_pins.h`)

Uncomment the correct model:
```c
#define CAMERA_MODEL_XIAO_ESP32S3  // For XIAO ESP32-S3 Sense
```

### Build Flags (`platformio.ini`)

```ini
build_flags = 
    -DBOARD_HAS_PSRAM      # Enable PSRAM (required)
    -DCORE_DEBUG_LEVEL=3   # Debug output level (0-5)
```

## Memory Usage

Current memory utilization:
- **RAM**:  ~15. 8% (51,732 bytes of 327,680)
- **Flash**: ~33.8% (1,128,093 bytes of 3,342,336)

## Protocol Reference

### RTSP (Port 8554)

Stream URL: `rtsp://<ip>:8554/mjpeg/1`

Implemented using Micro-RTSP library. 

### SIP (Port 5062)

The SIP client implements: 
- REGISTER (with Digest authentication)
- INVITE (ring initiation)
- CANCEL (ring termination)
- Response handling (100, 180, 200, 401, 407)

### TR-064 (Port 49000)

SOAP-based protocol for FRITZ!Box control. 
Uses the `X_AVM-DE_DialNumber` action.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

See [CONTRIBUTING.md](https://github.com/JFG3rd/HomeKitKnock-S3/blob/main/CONTRIBUTING.md) for guidelines.

## Resources

- [ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en. pdf)
- [XIAO ESP32-S3 Sense Wiki](https://wiki.seeedstudio.com/xiao_esp32s3_getting_started/)
- [PlatformIO Documentation](https://docs.platformio.org/)
- [Scrypted Documentation](https://docs.scrypted.app/)
- [FRITZ!Box TR-064 API](https://avm. de/service/schnittstellen/)

---
[← Back to Home](Home)