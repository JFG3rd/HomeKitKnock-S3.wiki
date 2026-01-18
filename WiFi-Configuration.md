# WiFi Configuration

## Initial Setup (AP Mode)

When the ESP32 boots without saved WiFi credentials (or fails to connect), it starts a configuration access point. 

### Connection Details
| Setting | Value |
|---------|-------|
| SSID | `ESP32_Doorbell_Setup` |
| Password | None (open network) |
| IP Address | 192.168.4.1 |

### Setup Steps

1. **Connect to the AP**
   - On your phone/laptop, connect to `ESP32_Doorbell_Setup`
   - A captive portal should appear automatically

2. **If captive portal doesn't appear:**
   - Open a browser
   - Navigate to `http://192.168.4.1/wifiSetup`

3. **Configure WiFi:**
   - Select your network from the dropdown (click "Rescan" if needed)
   - Enter your WiFi password
   - Click "Save WiFi Credentials"

4. **Wait for reboot:**
   - The ESP32 saves credentials to NVS (Non-Volatile Storage)
   - It restarts and connects to your network
   - The AP mode ends

## Changing WiFi Settings

### Method 1: Web Interface (Normal Mode)

If the doorbell is connected to your network: 

1. Open `http://<device-ip>/`
2. Click "Forget WiFi" to clear credentials
3. The device reboots into AP mode
4. Follow the initial setup steps

### Method 2: Forget Endpoint

Navigate directly to: 
```
http://<device-ip>/forget
```

This clears WiFi credentials and restarts the device.

## WiFi Status

### Check Connection Status

**Web Interface:**
- Open `http://<device-ip>/`
- View the "System Status" card for WiFi info

**JSON API:**
```
GET http://<device-ip>/deviceStatus
```

Response:
```json
{
  "rssi": -45,
  "uptime": 3600,
  "ip": "192.168.1.100"
}
```

### AP Mode Status

**JSON API (during AP mode):**
```
GET http://192.168.4.1/wifiStatus
```

## Network Requirements

### Required Ports
| Port | Protocol | Purpose |
|------|----------|---------|
| 80 | TCP | Web interface |
| 81 | TCP | MJPEG stream |
| 8554 | TCP | RTSP stream |
| 5060 | UDP | SIP signaling |

### Firewall Configuration

If your doorbell is on a separate VLAN or has firewall rules:
- Allow outbound connections to your FRITZ!Box (SIP)
- Allow inbound connections from Scrypted server
- Allow mDNS if using `.local` addresses

### IP Address Recommendations

For reliable operation:
1. **Set a static DHCP lease** in your router
2. **Document the IP address** for future reference
3. **Consider using a hostname** if your router supports it

## Troubleshooting

### Can't Connect to AP Mode

1. Verify the ESP32 is powered on
2. Check Serial Monitor for "Starting AP Mode" message
3. Try moving closer to the device
4. Disable cellular data on your phone

### Can't Find WiFi Network in Dropdown

1. Click "Rescan" to trigger a new WiFi scan
2. Wait 5-10 seconds for results
3. Hidden networks:  Enter SSID manually

### WiFi Connects but No Internet

1. Verify your WiFi password is correct
2. Check if MAC filtering is enabled on your router
3. Verify the doorbell's IP is in the allowed range

### WiFi Keeps Disconnecting

1. Check signal strength (RSSI) in status page
2. Move the doorbell closer to your router/AP
3. Reduce interference from other 2.4GHz devices

---
[← Back to Home](Home) | [Next: Scrypted Setup →](Scrypted-Setup)