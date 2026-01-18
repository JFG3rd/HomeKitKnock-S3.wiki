# FRITZ!Box Integration

Make your existing DECT phones ring when someone presses the doorbell!

## Overview

The ESP32 doorbell can ring your FRITZ!Box DECT phones using two methods:

| Method | Protocol | Best For |
|--------|----------|----------|
| **SIP** (Recommended) | SIP/UDP | Reliable ringing with short duration |
| **TR-064** | HTTP/SOAP | Alternative if SIP doesn't work |

## SIP Integration (Recommended)

### Step 1: Create IP Phone in FRITZ!Box

1. Open FRITZ!Box web interface (`http://fritz.box`)
2. Navigate to **Telefonie** → **Telefoniegeräte**
3. Click **"Neues Gerät einrichten"**
4. Select **"Telefon (mit und ohne Anrufbeantworter)"**
5. Select **"LAN/WLAN (IP-Telefon)"**
6. Configure:
   | Field | Value |
   |-------|-------|
   | Name | ESP32-Doorbell |
   | Username | e.g., `620` |
   | Password | Create a secure password |
7. Click **"Weiter"** and complete setup

### Step 2: Configure ESP32

1. Open `http://<device-ip>/sip`
2. Enter your credentials: 
   | Field | Value |
   |-------|-------|
   | SIP Username | The username from Step 1 (e.g., `620`) |
   | SIP Password | The password from Step 1 |
   | Display Name | `Doorbell` (appears on DECT phones) |
   | Target Number | `**610` (all DECT phones) |
3. Click **"Save SIP Settings"**

### Step 3: Test

1. Click **"Test SIP Ring"** on the SIP setup page
2. Your DECT phones should ring for ~2. 5 seconds
3. Or visit:  `http://<device-ip>/ring/sip`

### Target Numbers

| Number | Rings |
|--------|-------|
| `**610` | All DECT phones |
| `**611` | DECT phone 1 |
| `**612` | DECT phone 2 |
| `**9` | All phones (internal group) |

### Custom Ringtone

To distinguish doorbell rings from regular calls: 

1. On your DECT handset, go to **Settings** → **Sounds** → **Ringtones**
2. Find the internal number setting (e.g., for **620 or **610)
3. Assign a unique ringtone

## TR-064 Integration (Alternative)

TR-064 uses the FRITZ!Box's Click-to-Dial feature. 

### Step 1: Enable TR-064 in FRITZ!Box

1. Open FRITZ!Box web interface
2. Navigate to **Heimnetz** → **Netzwerk** → **Netzwerkeinstellungen**
3. Enable **"Zugriff für Anwendungen zulassen"** (Allow application access)

### Step 2: Create TR-064 User

1. Go to **System** → **FRITZ!Box-Benutzer**
2. Click **"Benutzer hinzufügen"** (Add user)
3. Configure:
   | Field | Value |
   |-------|-------|
   | Username | e.g., `doorbell-api` |
   | Password | Create a secure password |
   | Permissions | ✅ FRITZ!Box Einstellungen |
   | | ✅ Telefonie |
4. Click **"OK"**

### Step 3: Configure ESP32

**During AP mode:**
1. Open `http://192.168.4.1/wifiSetup`
2. Scroll to TR-064 section

**In normal mode:**
1. Open `http://<device-ip>/tr064`

Enter: 
| Field | Value |
|-------|-------|
| TR-064 Username | Your TR-064 username |
| TR-064 Password | Your TR-064 password |
| Internal Number | `**9` or `**610` |

### Step 4: Test

1. Click **"Test TR-064 Ring"**
2. Or visit: `http://<device-ip>/ring/tr064`

## Choosing Between SIP and TR-064

| Feature | SIP | TR-064 |
|---------|-----|--------|
| Reliability | Higher | Lower |
| Ring duration | Controlled | May vary |
| Setup complexity | Medium | Lower |
| Authentication | Digest (401/407) | Basic |
| Network traffic | UDP | HTTP |

**Recommendation:** Use SIP as primary, TR-064 as fallback. 

## Debugging

### SIP Debug Info
```
GET http://<device-ip>/sipDebug
```

### TR-064 Debug Info
```
GET http://<device-ip>/tr064Debug
```

### Serial Monitor

Connect via USB and run:
```bash
pio device monitor -b 115200
```

Watch for:
- `📞 SIP:  Sending INVITE to **610`
- `✅ SIP: Ring triggered successfully`
- `❌ SIP: Authentication failed`

## Troubleshooting

### Phones Don't Ring (SIP)

1. Verify SIP credentials are correct
2. Check that the IP phone is registered in FRITZ!Box
3. Ensure the target number exists
4. Try a different target number (e.g., `**9`)

### Phones Don't Ring (TR-064)

1. Verify TR-064 is enabled in FRITZ!Box
2. Check user permissions include Telefonie
3. Verify the internal number format
4. Check TR-064 debug output for errors

### Authentication Errors

For SIP 401/407 errors:
- The firmware handles Digest authentication automatically
- Verify username and password are exact
- Try re-entering credentials

For TR-064 errors:
- Ensure "FRITZ!Box Einstellungen" permission is granted
- Try creating a new user

---
[← Back to Home](Home) | [Next: Web Interface Guide →](Web-Interface-Guide)