# Scrypted & HomeKit Setup

Scrypted acts as the bridge between your ESP32 doorbell and Apple HomeKit. 

## What is Scrypted?

[Scrypted](https://www.scrypted.app/) is a smart home integration platform that:
- Converts video streams to HomeKit-compatible formats
- Exposes devices to HomeKit, Google Home, Alexa, and more
- Provides NVR (recording) capabilities
- Handles doorbell event notifications

## Prerequisites

- Scrypted installed on a server (Raspberry Pi, NAS, PC, etc.)
- Your ESP32 doorbell connected to the same network
- The doorbell's IP address

## Step 1: Get Your Doorbell's RTSP URL

1. Open your doorbell's web interface:  `http://<device-ip>/`
2. Find the **Camera Settings** card
3. Copy the RTSP URL: 
   ```
   rtsp://<device-ip>:8554/mjpeg/1
   ```

## Step 2: Add Camera to Scrypted

1. Open Scrypted web interface (typically `https://your-server:10443`)
2. Click **"+ Add Device"**
3. Select **"RTSP Camera"** plugin
4. Configure:
   | Field | Value |
   |-------|-------|
   | Name | Front Door Camera |
   | RTSP URL | `rtsp://<device-ip>:8554/mjpeg/1` |
   | Username | (leave empty) |
   | Password | (leave empty) |
5. Click **"Save"**

## Step 3: Test the Camera Stream

1. In Scrypted, click on your camera device
2. Click the video preview area
3. You should see a live feed within 1-2 seconds

**Alternative test with VLC:**
```bash
vlc rtsp://<device-ip>:8554/mjpeg/1
```

## Step 4: Create Doorbell Device

1. In Scrypted, click **"+ Add Device"**
2. Select **"Doorbell"** from the device type list
3. Configure:
   | Field | Value |
   |-------|-------|
   | Name | Front Door Doorbell |
   | Camera | Select the camera you created |
4. Click **"Save"**

## Step 5: Configure Webhook (Doorbell Events)

For the ESP32 to notify Scrypted when the button is pressed:

1. In Scrypted, find your Doorbell device
2. Look for the **Webhook URL** or **Event URL**
3. Copy this URL
4. On your ESP32 web interface, go to **SIP Setup** (`http://<device-ip>/sip`)
5. Paste the URL in the **Scrypted Webhook** field
6. Click **Save**

## Step 6: Enable HomeKit

1. In Scrypted, click on your Doorbell device
2. Under **"Integrations"** or **"Accessories"**, enable **HomeKit**
3. A QR code will appear

## Step 7: Add to Apple Home

1. Open the **Home** app on your iPhone/iPad
2.  Tap **"+"** → **"Add Accessory"**
3. Scan the QR code from Scrypted
4. Assign the doorbell to a room
5. Name it (e.g., "Front Door")

## Testing

### Test Button Press

1. Press the physical doorbell button
2. You should see: 
   - Doorbell notification on all Apple devices
   - Live video option in the notification
   - Event logged in Scrypted

### Test Video Stream

1. Open Apple Home app
2. Tap on your doorbell
3. Verify live video loads

## HomeKit Secure Video (Optional)

If you have a HomeKit Home Hub (Apple TV, HomePod, or iPad):

1. In Apple Home, tap your doorbell
2. Tap the settings gear
3. Enable **"HomeKit Secure Video"**
4. Choose recording options:
   - Stream
   - Stream & Allow Recording
   - Off

HSV provides: 
- End-to-end encrypted recordings
- Person/package/vehicle detection
- 10-day cloud storage (with iCloud+ subscription)

## Key URLs Summary

| Service | URL | Purpose |
|---------|-----|---------|
| Web UI | `http://<device-ip>` | Configuration |
| RTSP Stream | `rtsp://<device-ip>:8554/mjpeg/1` | Scrypted camera |
| MJPEG Stream | `http://<device-ip>:81/stream` | Browser preview |
| Snapshot | `http://<device-ip>/capture` | Single frame |

## Troubleshooting

### RTSP Not Working

1. Verify port 8554 is open
2. Check that RTSP is enabled in the web interface
3. Test with VLC first
4. Restart the ESP32

### No Doorbell Notifications

1. Verify Scrypted webhook is configured
2. Check Scrypted logs for incoming events
3. Ensure HomeKit integration is enabled
4. Check Apple device notification settings

### Video Not Loading in HomeKit

1. Restart Scrypted
2. Verify camera preview works in Scrypted
3. Remove and re-add the device to HomeKit
4. Check your network allows the necessary traffic

---
[← Back to Home](Home) | [Next: FRITZ!Box Integration →](FRITZBox-Integration)