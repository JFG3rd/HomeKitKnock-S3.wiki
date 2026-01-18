# Getting Started

This guide walks you through setting up your HomeKitKnock-S3 doorbell from scratch.

## Overview

Setup consists of these steps:
1. Assemble the hardware
2. Flash the firmware
3. Configure WiFi
4. Set up Scrypted (for HomeKit)
5. Configure FRITZ!Box (optional, for DECT phones)

## Step 1: Assemble Hardware

### Connect the Doorbell Button

1. Connect one side of your button to **GPIO5 (D4)** on the XIAO
2. Connect the other side to **GND**

```
XIAO ESP32-S3 Sense
┌─────────────────┐
│  D4 (GPIO5) ────┼──[BUTTON]──┐
│                 │            │
│  GND ───────────┼────────────┘
└─────────────────┘
```

### Attach the Camera (if not pre-attached)

The XIAO ESP32-S3 Sense comes with the camera module.  Ensure it's properly connected to the expansion board.

## Step 2: Flash the Firmware

### Using PlatformIO (Recommended)

1. **Install VS Code** from https://code.visualstudio.com
2. **Install PlatformIO extension** from the VS Code marketplace
3. **Clone the repository:**
   ```bash
   git clone https://github.com/JFG3rd/HomeKitKnock-S3.git
   cd HomeKitKnock-S3
   ```
4. **Open the project** in VS Code
5. **Build the firmware:**
   - Click the PlatformIO icon in the sidebar
   - Click "Build" under the `seeed_xiao_esp32s3` environment
   - Or run: `pio run`
6. **Upload the firmware:**
   - Connect the XIAO via USB-C
   - Click "Upload" in PlatformIO
   - Or run: `pio run -t upload`
7. **Upload the web UI files:**
   ```bash
   pio run -t uploadfs
   ```

### Verify the Upload

Open the Serial Monitor (`pio device monitor -b 115200`) to see:
```
🔔 ESP32-S3 Doorbell Starting...
====================================
```

## Step 3: Configure WiFi

After flashing, the ESP32 starts in AP (Access Point) mode.

1. **Connect to the setup network:**
   - SSID: `ESP32_Doorbell_Setup`
   - No password required

2. **Open the captive portal:**
   - Your device should automatically redirect
   - If not, open:  http://192.168.4.1/wifiSetup

3. **Select your WiFi network:**
   - Choose your network from the dropdown
   - Enter your WiFi password
   - Click "Save"

4. **Wait for reboot:**
   - The ESP32 will restart and connect to your network
   - Note the IP address shown in the Serial Monitor

> **Tip:** Assign a static IP address in your router's DHCP settings for reliable access.

## Step 4: Verify Basic Operation

1. **Open the web interface:**
   - Navigate to `http://<device-ip>/` in your browser
   - You should see the doorbell status page

2. **Test the camera:**
   - Click on the MJPEG stream link
   - Or open:  `http://<device-ip>:81/stream`

3. **Test the button:**
   - Press your physical doorbell button
   - Check the Serial Monitor for "Button pressed" messages

## Step 5: Set Up Scrypted (HomeKit Integration)

See [[Scrypted Setup]] for detailed instructions.

**Quick version:**
1. Install Scrypted on your server
2. Add an RTSP Camera with URL: `rtsp://<device-ip>:8554/mjpeg/1`
3. Create a Doorbell device and link the camera
4. Enable HomeKit integration

## Step 6: Configure FRITZ!Box (Optional)

See [[FRITZ!Box Integration]] for detailed instructions.

**Quick version:**
1. Create an IP phone in FRITZ!Box
2. Navigate to `http://<device-ip>/sip`
3. Enter your SIP credentials
4. Test with the "Ring" button

## You're Done!  🎉

Your doorbell should now: 
- ✅ Stream video to Scrypted
- ✅ Appear in the Apple Home app
- ✅ Send notifications when the button is pressed
- ✅ Ring your FRITZ!Box phones (if configured)

---
[← Back to Home](Home) | [Next: WiFi Configuration →](WiFi-Configuration)