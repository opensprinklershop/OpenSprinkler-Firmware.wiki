# Troubleshooting

> This page covers the most common troubleshooting steps. For additional technical support, visit the [Support Portal](https://support.openthings.io) or the [Community Forum](https://opensprinkler.com/forums/). Before opening a support request, please read the [[en/FAQ|FAQ]] and the common issues on this page.

---

## Determine the hardware and firmware version

Before you seek support, you need to know the hardware and firmware version of your OpenSprinkler.

**Find the hardware version:**
- **App/Web UI**: Open the side menu (☰) → tap **About**.
- **During reboot**: Briefly power the controller off and on – the hardware version is shown on the LCD during boot.
- **Sticker**: There is often a sticker with the version on the back of the enclosure.

**Find the firmware version:**
- **App/Web UI**: Side menu (☰) → **About** → the firmware version is listed there.
- **During reboot**: The firmware version is shown on the LCD during boot.

**Understanding versions:**

| Term | Example | Description |
|---------|---------|-------------|
| **Hardware** | `v3.3`, `OSPi` | Physical version; can only be changed by buying a new controller. |
| **Firmware** | `2.2.1(3)` | Software on the controller; consists of a point version and a build number. |
| **App** | `2.4.90` | Mobile app / web UI; updates automatically. |

---

## Wiring and solenoid valves

### Measure valve resistance (solenoid resistance test)

Before powering up the system for the first time, perform a **resistance test**. You need a **multimeter** set to resistance mode (Ω).

1. Power the system off. **Never** measure resistance while the system is powered.
2. Measure the resistance between the **COM wire** and **each zone wire** one at a time.
3. Check the results:

| Measured value | Meaning |
|----------|-----------|
| **20–60 Ω** | Normal – standard 24VAC valve |
| **~0 Ω** | Short circuit – defective valve or cable fault |
| **>1000 Ω** | Burned-out valve or broken cable |
| **4–10 Ω** | Probably a latching valve – check whether the valve is labeled “Latch/Latching” |

---

### AC voltage between COM and zone even though the zone is off

If no load (solenoid valve) is connected, measuring **stray voltage** is normal – even when no zone is turned on. This is **not a controller fault**. The stray voltage disappears as soon as valves are connected.

---

### Multiple zones turn on immediately at power-up

Most likely a **DC adapter** has been used on an **AC model**. AC models require an **AC adapter** (24VAC). Check the label on the adapter: the output must be marked **24V AC**. If unsure, verify it with a multimeter.

---

### Zones turn on but do not turn off (only when power is disconnected)

Same cause: a **DC adapter** is being used on an **AC model**. Replace the adapter.

---

### No zone switches on / current draw is very low (<100 mA)

- Check whether the controller is powered on (LCD active?). If not: test the power adapter with a multimeter.
- Check the **COM wire**: a loose or broken COM wire prevents all zones from switching.
- **Check the fuse**: disconnect power, open the enclosure, and inspect the fuse (bottom left on the board). A blown fuse usually indicates a short circuit.
- An immediate resistance test is recommended!

---

### Some zones work, others do not

First perform the solenoid resistance test. If the resistance values are normal: open the enclosure and photograph the PCB for damage (burn marks, discoloration, swollen components). Open a support ticket and attach the photo.

---

## Power supply and expanders

### Controller does not start

1. **Disconnect everything**: remove power and all peripherals (expanders, Ethernet module, sensors).
2. **Check the power adapter**: test it with a multimeter. A 24VAC adapter should output about 24–30 VAC; a 7.5VDC adapter should output 7.5 VDC. If the value is 0 or very low: replace the adapter.
3. **Visual inspection**: open the enclosure and inspect the fuse and any visible damage.
4. **Contact support**: if the adapter is fine and no damage is visible, reconnect power (without peripherals), describe the issue, and include a clear photo of the board.

---

### After connecting the expander board, the controller no longer starts

This happens when the expander board is accidentally plugged into the **Ethernet module connector** instead of the **expander connector**.

**Disconnect power immediately**, remove the expander board, and reconnect it to the correct connector (labeled “Expander”).

![Expander vs. Ethernet Connector](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

---

### Expander board is not detected by the controller

![Expander Detection in the Web UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

1. **Check the connection**: is the board plugged into the correct port (see above)?
2. **Restart the controller**: this allows it to detect the expander again.
3. **Check in the UI**: **Edit Options → Zone Handling → Number of Zones**:
   - More than 8 available zones = the expander was detected. Choose the desired number of zones from the drop-down.
   - Still 8 = the cable or expander board is faulty → open a support ticket and request a replacement.

---

### Expander board is detected, but zones do not work

1. **Confirm detection** (see above).
2. **Check the COM wire**: all zones (including those on expanders) need a shared COM wire connected to the **COM terminal on the main controller**.
3. Perform the **solenoid resistance test**.
4. **Test zones on the main controller**: if the first 8 zones show the same problem, the cause is likely a blown fuse or the COM wire. Otherwise it is an expander-specific issue.

---

### Connecting multiple expanders

1. **Power off the controller** (always before changing expanders).
2. **Daisy-chain the expanders**: use the supplied ribbon cable.
3. **Set a unique DIP index**: each board **must** have a unique index (1–4). If two boards use the same index, the controller cannot distinguish them.
4. **Power up and check**: all expanders should be detected.

---

## Reset and configuration

### Default device password

After a factory reset, the default password is `opendoor`. There is **no username**. This is the password for the OpenSprinkler home page – not your opensprinkler.com login or your Wi-Fi password.

> 🔒 For security reasons, set a new password immediately after the first login!

---

### Forgot password – regain access to the controller

1. Restart the controller.
2. As soon as the **OpenSprinkler logo** appears, **hold B3** until “**Setup Options**” is shown.
3. Press **B3** repeatedly until “**Ignore Password**” appears. Press **B1** or **B2** to choose **Yes**.
4. **Hold B3** until the controller restarts.
5. You can now log in with any password (or no password).
6. Security note: set a new password immediately and set “Ignore Password” back to **No**.

---

### Reset Wi-Fi after changing router / SSID / password

**Return to AP mode**: hold **B3**, then within 1–2 seconds press **B2** (like `Ctrl+C`). Confirm it. The controller starts in AP mode. Then follow [[en/Schnellstart#step-7-wi-fi-reset-if-needed|Wi-Fi reset]] in the quick start guide.

If that does not work: perform a factory reset (see below).

---

### Perform a factory reset

> ⚠️ A factory reset deletes all programs, settings, logs, and data. If you still have access, **export the configuration** first (side menu).

**OpenSprinkler v3.x:**
1. Restart the controller; as soon as the **OpenSprinkler logo** appears, **hold B1** until “**Factory Reset?**” appears.
2. Confirm the answer as **Yes**.
3. **Hold B3** until the controller restarts.
4. After the reset: default password `opendoor`, Wi-Fi in AP mode.

**OSPi:**
1. Open a terminal: `cd ~/OpenSprinkler-Firmware`
2. `sudo rm -f done.dat`
3. Restart the Pi.

---

### Back up configuration

Regular exports make recovery after updates or resets much easier.

**Normal access:**  
Side menu (☰) → **Export Configuration** → save the file.

**No normal access (blank-page problem):**  
Access `/ja`: open `http://<IP>/ja` in the browser and save the JSON content.

---

## Wi-Fi and network

### Wi-Fi connection problems

If your OpenSprinkler v3.x cannot connect to your Wi-Fi, check the following:

1. **Check the mode**: is the controller still in **AP mode**? (LCD shows 4 lines, fast-blinking dot). If yes: follow the Wi-Fi configuration steps in the quick start guide.
2. **Router/SSID/password changed?** Perform a [[en/Schnellstart#step-7-wi-fi-reset-if-needed|Wi-Fi reset]].
3. **Router compatibility checklist** (required by ESP8266/ESP32):

| Setting | Recommendation |
|-------------|-----------|
| **Frequency band** | **2.4 GHz only** (no 5 GHz!). Use different SSIDs for 2.4 and 5 GHz. |
| **Security** | **WPA2-PSK (AES)** or mixed WPA2/WPA. **Avoid WPA3-only and Enterprise**. |
| **Radio mode** | Set 2.4 GHz to Wi-Fi mode **b/g/n (not ax)**. |
| **Channel width** | **20 MHz**; ideally channel **1, 6, or 11**. |
| **Band steering** | **Disable** it (turn off Smart Connect / Band Steering). |
| **PMF/802.11w** | Set to **Optional** (not “Required”). |
| **AP isolation** | **Disable** it (turn off client isolation, MAC filtering, captive portal). |
| **Legacy mode** | **Enable** 2.4 GHz legacy mode, disable WMM and Airtime Fairness. |

4. **Further troubleshooting**: if problems continue:
   - Test with a different Wi-Fi network (for example a 2.4 GHz hotspot from your smartphone).
   - Search your router model + “ESP8266” for known compatibility issues.
5. **Use the LAN module**: the optional [Ethernet module](https://opensprinkler.com/product/wired_ethernet/) bypasses Wi-Fi completely.

---

### LAN connection problems (wired Ethernet)

1. **Check the LEDs**: On the RJ-45 connector, one LED should stay on (link), the other should blink (traffic). If not: try another cable and another router/switch port.
2. **Disable PoE**: OpenSprinkler is **not PoE compatible**. Disable PoE on the corresponding router port.
3. **DHCP setting**: leave DHCP enabled; use **DHCP reservation** (IP-to-MAC binding) on the router for a fixed IP assignment. If using a static IP: make sure gateway IP, DNS, and subnet mask are all correct and compatible.
4. **Use a dedicated router**: on a very busy network, a dedicated router for OpenSprinkler can help.
5. **Auto-reboot program**: if the controller connects initially but later loses the connection, a daily reboot program can help (`:>reboot`).

---

### Local access works, but remote access does not

Remote access requires an **OpenThings Cloud (OTC) token**.

Check: Side Menu → **System Diagnostics** → OTC status must show **Connected**.

In the OpenSprinkler app: use the OTC token instead of the IP address.

---

## UI, app, time, and LCD

### Blank page when opening the controller

1. **Firmware too old**: is the firmware version older than `2.2.0`? Update to the latest version.
2. **Check errors**: open a desktop browser → enable the **developer console** (for example Chrome: F12 → Console). Open the controller home page and note any errors.
3. **Reset UI source**: if a custom UI is in use, open `http://<ip>/su` and reset **UI Source** to the default.
4. **API test**: open `http://<ip>/ja` in the browser. If **INVALID JSON** appears, the saved data is corrupted.
5. **Repair the corruption**: inspect the JSON data (use a JSON validator), fix the broken field, and import the repaired `.json` file as a configuration.
6. **Factory reset**: if the data cannot be repaired, perform a factory reset.

---

### Program changes are not saved

Typically this is a problem with older firmware versions. Update the firmware to the latest version.

---

### Time is incorrect

OpenSprinkler gets the time automatically from **location data** (time zone) and **NTP** (network time).

1. **Check location and internet**:
   - Is **Edit Options → Location** entered correctly?
   - If using a static IP: are the gateway IP, DNS, and subnet mask correct?
   - Does the controller have internet access (not blocked by a firewall)?
2. **Set the time zone manually** (if needed):
   - Clear the location field (X icon) → the time zone dropdown becomes editable.
3. **Check NTP settings**:
   - Is **Edit Options → Advanced → NTP Sync** enabled?
   - NTP server `0.0.0.0` = automatic (recommended).
4. **No internet? Set time manually**:
   - **Disable NTP Sync** → **Device Time** becomes editable. Set it manually.

---

### A zone runs even though rain delay or the rain sensor is active

The zone most likely has the **“Ignore Rain”** or **“Ignore Sensor”** attribute enabled. Tap the ⚙️ icon next to the zone name → the attribute dialog opens.

---

### Program does not run as scheduled

- Is the program **enabled**?
- Is the **device time correct**?
- Is there an active **rain delay** or an **active rain sensor**?
- Is **“Use Weather Adjustment”** enabled and the **watering level 0%**?
- Enable notifications (email, MQTT, or IFTTT) → **Program Start** event – you will be informed when a program is skipped because of a 0% watering level or an active weather restriction.

---

### LCD display does not work / replacement

**Under warranty** (purchased within one year): open a support ticket and request a free replacement.

**Out of warranty**: search [Amazon](https://www.amazon.com) or [AliExpress](https://www.aliexpress.com) for a replacement. For OpenSprinkler v3.x and OSPi v2.x: search for `"I2C OLED 0.96"` (part number `SSD1315` or `SSD1306`). The **pin order must be `GND, VCC, SCL, SDA`** (most common type). Do not use `VCC, GND, SCL, SDA`!

Replacement: power off the controller, open the enclosure, carefully unplug the existing LCD, plug in the new LCD, power on, and test it.

---

## OSPi-specific issues

### Compilation errors

OpenSprinkler firmware compiles on modern Raspberry Pi OS (Debian Bullseye/Bookworm/Trixie). Most errors are caused by an outdated OS/toolchain. **Updating Raspberry Pi OS** should solve them. If problems remain: search the exact error message online.

---

### GPIO errors

If the firmware runs but GPIO errors occur:

- **Permission problem**: run as root (`sudo ...`) or grant the user access to the GPIO devices.
- In Docker: add the `--privileged` parameter or map the GPIO devices.

---

### Power supply problems on OSPi

1. **Power off the OSPi**, remove peripherals, and disconnect the RPi from the OSPi.
2. **Power the RPi directly via USB**: if it boots normally and Wi-Fi is stable, the problem is on the OSPi side.
3. **Check the power adapter**: use a multimeter on the 24VAC adapter → it should output about 24–30 VAC.
4. **Check for a short circuit**: measure resistance between **+5V/VIN** and **GND** (red probe on +5V, black probe on GND). It should settle above 4.5 kΩ. If it is below 4 kΩ, there is a short circuit.
5. **Visual inspection**: inspect the fuse and any visible damage.
6. **Check the +5V rail**: adapter okay, no short, no visible damage? Leave the RPi disconnected, connect power → the LED on the OSPi should light up, and the DC voltage between +5V and GND should be about 5.0 V.
7. **RPi current draw**: if all tests pass, reconnect the RPi and power it up. If the problem remains, the RPi is drawing too much current. Power the RPi additionally via USB. RPi 4 & 5 especially often need extra power.

---

### Factory reset on OSPi

```bash
cd ~/OpenSprinkler-Firmware
sudo rm -f done.dat
sudo reboot
```

Alternatively: delete the entire folder and reinstall the firmware.

---

### Enable debug messages

```bash
cd ~/OpenSprinkler-Firmware
sudo systemctl stop OpenSprinkler.service
# In defines.h: uncomment #define ENABLE_DEBUG
sudo ./build.sh ospi
sudo ./OpenSprinkler  # Run in the foreground → debug messages are shown
# After debugging: restore defines.h, rebuild, restart the service
sudo systemctl start OpenSprinkler.service
```

---

## Next

- [[en/FAQ|FAQ]] – Frequently asked questions and answers
- [[en/Installation|Installation]] – Hardware and wiring
- [[en/Firmware-Update|Firmware Update]] – OTA update guide
- [Support Portal](https://support.openthings.io) – Official support
