# Quick Start Guide

> **Goal:** Connect OpenSprinkler, add it to Wi-Fi, and set up the first program in 15–30 minutes.  
> For detailed information, see [[Installation-EN|Installation]] and [[Bedienoberfläche-EN|User Interface]].

---

## Hardware overview

### OpenSprinkler v3.4 (current model)

![OpenSprinkler v3.4 Hardware Interface](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3 (older models)

![OpenSprinkler v3.0–3.3 Hardware Interface](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

---

## Step 1: Wiring and hardware

### Connect the valves

![Zone Wiring Diagram](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

Each solenoid valve has **two wires**:

1. **COM wire** (common return): Connect **one wire from each valve** to one common wire and run it to the **COM terminal** on the controller.
2. **Zone wires**: The second wire from each valve goes to its zone terminal (Zone 1, 2, 3 ...).

> ⚠️ **AC model**: Use a **24VAC transformer** that matches your country's mains voltage.  
> ⚠️ **DC/latch model**: Use a DC adapter (6–24 VDC). On the **v3.4 DC**, USB-C is the power connector.  
> ⚠️ **Latch model**: Positive wire (red) → COM; negative wire (black) → zone output.  
> ⚠️ OpenSprinkler is **not waterproof** – use a weatherproof enclosure for outdoor mounting.

The green terminal blocks can be pulled out, which makes wiring easier.

### Connect sensors (optional)

- Connect sensor wires to **SN1 + GND** (or **SN2 + GND** for a second sensor).
- **Important**: Do **not** connect sensor cables to COM, only to GND!

---

## Step 2: First startup – access point mode

### LCD display at startup

![LCD Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

On first startup (or after a Wi-Fi reset), OpenSprinkler boots into **Access Point mode (AP)**:

1. The LCD shows an SSID such as **`OS_xxxxxx`** (for example `OS_A1B2C3`).
2. A dot flashes quickly at the top edge of the LCD – this indicates AP mode.

---

## Step 3: Set up Wi-Fi

1. Connect your smartphone or laptop to the Wi-Fi network **`OS_xxxxxx`** (no password required).
   - **Android**: If you see “Wi-Fi has no internet connection,” tap **Yes / Stay connected**.
2. Open a browser and go to **`http://192.168.4.1`**.
3. The **Wi-Fi configuration page** opens:
   - **SSID**: Select your home network from the list or enter it manually.
   - **Password**: Enter your **router Wi-Fi password** (not the OpenSprinkler password!).
   - BSSID and channel are filled in automatically.
4. Click **Connect**.
5. OpenSprinkler restarts and connects to your Wi-Fi.

> 💡 **Tip**: Place the device within Wi-Fi range of the router during setup.

---

## Step 4: Determine the IP address

After a successful Wi-Fi login, you can retrieve the assigned IP address in two ways:

1. **Press button B1** on the controller → the IP address appears on the LCD (for example `192.168.1.122:80`).
2. **Check your router**: Open your router's DHCP table and look for the entry “OpenSprinkler” or “esp\_xxxxxx”.

---

## Step 5: First login

1. Open `http://<IP address>` in a browser (for example `http://192.168.1.122`).
2. **Default password**: `opendoor`

> 🔒 **Security note**: Change the password after the first login under **Edit Options → Change Password** in the side menu.

---

## Step 6: Install the app

Install the free **OpenSprinkler** app:

- **iOS**: [App Store](https://apps.apple.com/app/opensprinkler/id1499936106)
- **Android**: [Google Play](https://play.google.com/store/apps/details?id=com.albahra.sprinklers)
- **macOS**: [Mac App Store](https://apps.apple.com/app/opensprinkler/id1499936106)

In the app, choose **Add Device Manually** and enter the IP address.

### Remote access (without VPN)

For access while away from home, configure an **OpenThings Cloud (OTC) token** under **Options → Integration → OTC**. Then enter the token in the app instead of the IP address.

---

## Step 7: Wi-Fi reset (if needed)

If the wrong Wi-Fi password was entered or the router has been changed:

### Method 1: Using the buttons (recommended)

1. The controller is powered on and running.
2. Press and hold **button B3**, then within 1–2 seconds also press **button B2** (similar to `Ctrl+C`).
3. The LCD shows “**Reset to AP mode?**”.
4. Confirm with **B3**.
5. Repeat Step 3.

### Method 2: Via the web UI

**Edit Options → Reset → Reset Wi-Fi**

### Method 3: Factory reset (last resort)

If the methods above do not work:

1. Power the controller off, then back on.
2. As soon as the **OpenSprinkler logo** appears, **hold B1** until “**Factory Reset?**” appears.
3. Set the answer to **Yes**, then **hold B3** until the controller restarts.

> ⚠️ **Warning**: A factory reset deletes all programs, settings, and log data!

---

## Button reference (quick overview)

| Button | Function |
|-------|---------|
| Briefly press B1 | Show IP address |
| Briefly press B2 | Show MAC address |
| Briefly press B3 | Switch between controller (MC) and expander groups |
| Hold B1 | Stop all zones immediately |
| Hold B2 | Restart controller |
| Hold B3 | Start a program manually |
| B3 + B2 | Return to AP mode (Wi-Fi reset) |
| During boot hold B1 | Start factory reset |

---

## Next

- [[Installation-EN|Installation]] – Detailed wiring and expander boards
- [[Bedienoberfläche-EN|User Interface]] – Web UI and all features at a glance
- [[Programme-EN|Programs]] – Create irrigation programs
- [[FAQ-EN|FAQ]] – Frequently asked questions and answers
