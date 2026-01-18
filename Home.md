Welcome to the HomeKitKnock-S3 wiki!


# HomeKitKnock-S3 User Manual

Welcome to the **HomeKitKnock-S3** user manual! This project turns a Seeed Studio XIAO ESP32-S3 Sense into a DIY HomeKit video doorbell.

## What is HomeKitKnock-S3? 

HomeKitKnock-S3 is firmware that transforms your ESP32-S3 microcontroller into a smart video doorbell that integrates with: 
- **Apple HomeKit** via Scrypted
- **FRITZ! Box** DECT phones (for audible doorbell rings)

When someone presses your doorbell button: 
1. 📱 Your iPhone, iPad, Apple Watch, and Apple TV receive a doorbell notification
2. 📹 You can view a live camera stream from the Apple Home app
3. 📞 Your FRITZ!Box DECT phones ring (optional)

## Quick Navigation

| Section | Description |
|---------|-------------|
| [[Hardware Requirements]] | What you need to build this project |
| [[Getting Started]] | Step-by-step setup guide |
| [[WiFi Configuration]] | How to connect to your network |
| [[Scrypted Setup]] | Connect to HomeKit |
| [[FRITZ!Box Integration]] | Ring your DECT phones |
| [[Web Interface Guide]] | Configure your doorbell |
| [[Troubleshooting]] | Common problems and solutions |
| [[Developer Guide]] | OTA updates and advanced topics |

## Features

✅ **Video Streaming**
- RTSP stream for Scrypted integration
- MJPEG HTTP stream for browser viewing
- Snapshot capture

✅ **HomeKit Integration**
- Doorbell notifications on all Apple devices
- Live video streaming in Home app
- HomeKit Secure Video support (via Scrypted)

✅ **FRITZ!Box Integration**
- SIP client for IP phone registration
- TR-064 support for click-to-dial
- Ring DECT phone groups

✅ **Easy Configuration**
- Web-based setup interface
- WiFi provisioning via captive portal
- Dark mode UI

## Project Status

**Phase 1: Complete** ✅
- Video streaming (RTSP + MJPEG)
- Doorbell button detection
- FRITZ!Box phone ringing (SIP)
- Scrypted camera integration
- HomeKit compatibility
- Web-based configuration

**Phase 2: Planned**
- Audio streaming with I2S microphone

## License

This project is licensed under Apache-2.0. See the [LICENSE](https://github.com/JFG3rd/HomeKitKnock-S3/blob/main/LICENSE) file for details.

---
*Manual Version: 1.0 | Last Updated: January 2026*