# Troubleshooting

Common problems and their solutions.

## Camera Issues

### Camera Won't Initialize

**Symptoms:**
- "Camera init failed" in Serial Monitor
- No video stream available

**Solutions:**
1. Check camera module is properly connected
2. Verify you have the "Sense" variant (with camera)
3. Power cycle the device
4. Check `camera_pins.h` has `CAMERA_MODEL_XIAO_ESP32S3` defined

### Stream Won't Load

**Symptoms:**
- MJPEG stream shows nothing
- RTSP connection fails

**Solutions:**
1. Verify the device IP address is correct
2. Check port 81 (MJPEG) and 8554 (RTSP) are accessible
3. Test with:  `http://<device-ip>/capture` for a snapshot first
4. Restart the device

### Poor Video Quality

**Solutions:**
1. Adjust camera settings via `/control?var=quality&val=10` (lower = better)
2. Improve lighting conditions
3. Clean the camera lens
4. Reduce frame size if bandwidth is limited

## WiFi Issues

### Can't Connect to AP Mode

**Solutions:**
1. Wait 30 seconds after power-on
2. Move closer to the device
3. Disable cellular data on your phone
4. Try a different device (laptop vs phone)

### WiFi Keeps Disconnecting

**Solutions:**
1. Check signal strength (should be > -70 dBm)
2. Move device closer to router
3. Reduce 2.4GHz interference
4. Set a static IP in your router

### Can't Find Device IP

**Solutions:**
1. Check Serial Monitor during boot
2. Check your router's DHCP client list
3. Use a network scanner app (Fing, etc.)
4. Set a static DHCP lease for the device

## Doorbell Button Issues

### Button Press Not Detected

**Solutions:**
1. Verify wiring (GPIO5 to button to GND)
2. Check button is momentary (not latching)
3. Test with multimeter for continuity
4. Try different GPIO pin in `config.h`

### Multiple Presses Detected

**Solutions:**
1. Debounce is set to 50ms by default
2. Increase `DOORBELL_DEBOUNCE_MS` in `config.h`
3. Check for loose wiring

## FRITZ!Box Integration Issues

### SIP:  Phones Don't Ring

**Checklist:**
1. ✅ IP phone created in FRITZ!Box
2. ✅ SIP credentials entered correctly
3. ✅ Target number is valid (`**610`, `**9`, etc.)
4. ✅ Device can reach FRITZ!Box on port 5060

**Debug:**
- Check `/sipDebug` for registration status
- Monitor Serial for SIP messages
- Verify FRITZ!Box shows the IP phone as registered

### SIP: Authentication Failed

**Solutions:**
1. Re-enter username and password exactly
2. Create a new IP phone in FRITZ!Box
3. Check for special characters in password
4. Ensure IP phone name doesn't conflict

### TR-064: Ring Fails

**Checklist:**
1. ✅ TR-064 enabled in FRITZ!Box
2. ✅ User has correct permissions
3. ✅ "Telefonie" permission granted
4. ✅ "FRITZ!Box Einstellungen" permission granted

**Debug:**
- Check `/tr064Debug` for error messages
- Enable Click-to-Dial in FRITZ!Box for the device
- Try port 49000 or 49443

### FRITZ!Box: Wrong Phones Ring

**Solutions:**
1. Use a specific number like `**611` (phone 1)
2. Configure phone groups in FRITZ!Box
3. Verify the target number in your config

## Scrypted/HomeKit Issues

### No Video in HomeKit

**Solutions:**
1. Verify camera works in Scrypted preview
2. Restart Scrypted
3. Check HomeKit accessory status
4. Remove and re-add accessory in Home app

### No Doorbell Notifications

**Checklist:**
1. ✅ Webhook URL configured in ESP32
2. ✅ Doorbell device configured in Scrypted
3. ✅ HomeKit integration enabled
4. ✅ Notifications enabled on Apple device

**Test:**
1. Press button
2. Check Scrypted logs for webhook receipt
3. Check Scrypted doorbell event log

### RTSP: FFmpeg Errors in Scrypted

**Error:** "Unable to choose an output format for rtsp://..."

**Solution:**
- Ensure URL is set as an **input** in Scrypted RTSP camera plugin
- Format:  `rtsp://<device-ip>:8554/mjpeg/1`
- No authentication needed

## Firmware Issues

### Upload Fails

**Solutions:**
1. Close Serial Monitor before uploading
2. Check USB cable is a data cable (not charge-only)
3. Try a different USB port
4. Hold BOOT button while connecting

### Build Fails

**Solutions:**
1. Run `pio lib update` to update libraries
2. Delete `.pio` folder and rebuild
3. Verify PlatformIO extension is up to date
4. Check for syntax errors in modified files

### Device Keeps Rebooting

**Solutions:**
1. Check for power supply issues
2. Verify PSRAM is enabled in `platformio.ini`
3. Check Serial Monitor for crash messages
4. Look for exception decoder output

## Serial Monitor

### How to Open

**VS Code:**
1. Click PlatformIO icon
2. Click "Monitor" under project tasks

**CLI:**
```bash
pio device monitor -b 115200
```

### Common Messages

| Message | Meaning |
|---------|---------|
| 🔔 Starting... | Normal boot |
| ✅ Camera initialized | Camera OK |
| ❌ LittleFS mount failed | Filesystem issue |
| 📶 WiFi connected | Network OK |
| 📞 SIP INVITE sent | Ring triggered |

## Getting Help

If you're still stuck:

1. **Check Serial Monitor** for detailed error messages
2. **Review documentation** in the `docs/` folder
3. **Search existing issues** on GitHub
4. **Open a new issue** with: 
   - Hardware setup description
   - Serial Monitor output
   - Steps to reproduce

---
[← Back to Home](Home) | [Next: Developer Guide →](Developer-Guide)