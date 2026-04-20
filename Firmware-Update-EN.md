# Firmware Update

> Always keep the firmware up to date to benefit from new features, bug fixes, and security improvements. OpenSprinkler v3.x supports **over-the-air (OTA)** updates directly in the browser.

---

## Important notes before updating

> ⚠️ **Backup before updating**: Always export your current configuration before performing an update. To do this, open the side menu (☰) and select **Export Configuration**.

### Version types

| Update type | Example | Effect |
|-----------|---------|-----------|
| **Version update** (point release) | `2.2.0` → `2.2.1` | Triggers a **factory reset** – all settings and programs are deleted! |
| **Build number update** | `2.2.1(2)` → `2.2.1(4)` | Settings are preserved – safe update. |

> ⚠️ **Important**: A **point-version update** (for example from 2.1.x to 2.2.x) deletes all settings, programs, and logs. Back up first!

---

## Determine firmware version and hardware version

**Via the app/web UI:**

1. Open the side menu (☰ at the top left or swipe right).
2. Tap **About**.
3. There you will find: **Hardware Version** (for example `v3.3`), **Firmware Version** (for example `2.2.1(3)`).

**During restart:**

- Power the controller off and on again → the hardware and firmware versions are briefly shown on the LCD.

**Understanding versions:**

| Version | Meaning |
|---------|-----------|
| **Hardware** | Physical version (for example `v3.4`, `OSPi`). Can only be changed by buying new hardware. |
| **Firmware** | Software on the controller (for example `2.2.1(3)`). Consists of a point version and a build number. |
| **App** | Mobile app / web UI (for example `2.4.90`). Updates automatically. |

---

## OTA update for OpenSprinkler v3.x

### Method 1: Update via the web UI (recommended)

1. Open the side menu (☰) → **About**.
2. If newer firmware is available, an **Update** button appears.
3. Click **Update** and follow the instructions.
4. The controller downloads the new firmware and restarts.
5. After the restart, verify the version number again under **About**.

### Method 2: Upload a firmware file manually

If no automatic update is available or the controller has no internet access:

1. Download the current firmware file from [GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases) or the [upgrade page](https://opensprinklershop.de/upgrade/).
2. Open the web UI → side menu → **About** → **Upload Firmware**.
3. Select the downloaded `.bin` file and upload it.
4. The controller restarts automatically after a successful upload.

---

## Firmware update for OpenSprinkler Pi (OSPi)

OSPi uses **script-based updates** through the command line:

```bash
# Change to the firmware folder
cd ~/OpenSprinkler-Firmware

# Stop the background service
sudo systemctl stop OpenSprinkler.service

# Create a backup of the current state (optional)
cd ~ && tar -czf opensprinkler_backup_$(date +%Y%m%d).tar.gz OpenSprinkler-Firmware/

# Update the firmware
cd ~/OpenSprinkler-Firmware
git pull
sudo ./build.sh ospi

# Restart the service
sudo systemctl start OpenSprinkler.service
```

---

## Troubleshooting updates

### Update fails / controller no longer responds

1. **Wait**: The update process can sometimes take up to 5 minutes. Be patient and do not interrupt it.
2. **Check the power supply**: Make sure the controller is receiving stable power.
3. **Try a restart**: Power the controller off and on again. If the LCD appears and the controller boots, the update was successful.
4. **Connection problems**: If the browser cannot reconnect, press **B1** to check the current IP address. The IP may have changed.
5. **OTA via Ethernet**: If Wi-Fi is unstable, use the optional Ethernet module.

### All settings are gone after an update

- This is normal with a **version update** (point release).
- If you created a backup beforehand: side menu → **Import Configuration** → select the saved file.

### Blank page after the update

Possible cause: an older firmware version (<2.2.0) could not process newer weather data formats. Solution: update the firmware to the latest version. Detailed steps are under [[Troubleshooting-EN|Troubleshooting]].

### Wrong firmware package uploaded

If an incompatible firmware file was uploaded by mistake:

- For **ESP8266-based controllers**: use firmware for ESP8266 (not ESP32).
- For **OSPi**: use firmware for OSPi/Linux (not Arduino/ESP).
- If in doubt: perform a factory reset and upload the correct firmware again.

---

## CHANGELOG

The full version history is available under [[CHANGELOG-EN|CHANGELOG]].

**Summary of the latest changes** (firmware 2.2.1):

- Support for the DC-powered OpenSprinkler v3.4 with USB-C and USB PD (Power Delivery).
- Preemptive handling for manual actions: “Append,” “Insert at Front,” “Replace.”
- OSPi GPIO backend: switched from `libgpio` to `lgpio` (compatible with Raspbian Trixie).
- More stable current measurement using an exponential moving average (EMA).
- Flexible weather service URL: supports http/https and custom ports.
- Optimized static pages: compressed AP home page and firmware update pages.

---

## Next

- [[CHANGELOG-EN|CHANGELOG]] – Full version history
- [[Troubleshooting-EN|Troubleshooting]] – Solve update problems
- [[FAQ-EN|FAQ]] – Frequently asked questions about firmware updates
