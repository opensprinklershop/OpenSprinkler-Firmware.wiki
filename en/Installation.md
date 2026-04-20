# Installation and Wiring

> This page describes the complete OpenSprinkler hardware installation: safety notes, wiring, expander boards, and the optional Ethernet module.

---

## Safety notes

> ⚠️ **AC model (international users)**: Use only a **24VAC transformer** that matches the **mains voltage in your country**. An unsuitable transformer can damage the controller. If no suitable 24VAC transformer is available, choose the **DC model** instead (6–24 VDC; v3.4 uses USB-C). **Never** connect mains voltage directly to the controller.

> ⚠️ **OpenSprinkler is not waterproof**: For outdoor installation, always mount it in a [weatherproof enclosure](https://www.amazon.com/Orbit-57095-Weather-Resistant-Outdoor-Mounted-Controller/dp/B000VYGMF2).

> 💡 **Video guides**: Video tutorials are available on the [OpenSprinkler support page](https://support.opensprinkler.com).

---

## Hardware interface

### OpenSprinkler v3.4 (current model)

![OpenSprinkler v3.4 Hardware Interface](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3

![OpenSprinkler v3.0–3.3 Hardware Interface](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

### OpenSprinkler Pi (OSPi)

![OpenSprinkler Pi Hardware Interface](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg)

---

## Zone wiring diagram

![Zone Wiring Diagram](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

### Basics

- Each valve solenoid has **two wires**. Gather **one wire from each valve** (across the main controller and all expanders) and combine them into a **COM wire (common return)**. Connect this to the controller's **COM terminal** (not to GND).
- OpenSprinkler has **two COM terminals**: these are internally connected, so you can use either one.
- The second wire of each valve goes to its corresponding zone connection (1, 2, 3 ...).

### Polarity

- **AC valves** have no polarity – either conductor can be COM or the zone wire.
- **Latch valves are polarized** – connect the **positive wire** (usually red) to **COM** and the negative wire (usually black) to a zone connection.
- Some DC non-latching valves are also polarized: positive → COM, negative → zone output.

### Master valve / pump relay

If you have a master valve or pump-start relay, connect it to any zone output – OpenSprinkler defines master/pump zones in software.

---

## Step 1: Preparation

Carefully label and remove all wires from your old irrigation controller. Typically you will find:

- **Power supply wires** (if you want to reuse the existing power supply)
- One **COM wire** (common return)
- One or more **zone wires**
- (Optional) A **master zone/pump-start relay** wire
- (Optional) **Rain/soil/flow sensor** wires

---

## Step 2: Wire OpenSprinkler

Refer to the hardware interface images above and the zone wiring diagram.

OpenSprinkler uses **removable terminal blocks** for easy wiring. To remove a block, grip one end firmly, wiggle it slightly, and pull it out. Insert the wires fully and tighten the screws securely.

### Power supply

| Model | Connection |
|--------|-----------|
| **v3.4 AC** | 24VAC transformer to the **red** barrel jack. For bare wire ends: use the included screw-terminal adapter. |
| **v3.0–3.3 AC** | 24VAC wires to the **orange** terminal block. No polarity (AC). |
| **v3.4 DC** | USB-C cable to the USB-C power connector (PWR). |
| **v3.0–3.3 DC and Latch** | DC adapter into the **black** barrel jack. Note: the **COM** terminal is **positive (+)**. |

### Sensor connections

- Connect **sensor wires to SN1 + GND** (or **SN2 + GND** for a second sensor).
- OpenSprinkler uses **GND** (not COM) as the common connection for sensor inputs. **Do not connect sensor cables to COM**.
- On the **AC model**: if a sensor needs 24VAC power (for example radio sensors), the power wires can be connected to COM and GND (provides 24VAC).
- **DC and Latch models** do **not** provide 24VAC – such sensors cannot be operated directly there.

---

## Step 3: Expander boards (optional)

> ⚠️ **Always power off the controller before wiring expanders!**

> ⚠️ **Check the correct connector**: Do **not** plug expander boards into the “Ether” connector (that one is for the Ethernet module). Only use the connector labeled “Expander.”

![Expander vs. Ethernet Connector](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

### Wiring the expander

1. Plug one end of the connection cable into the **zone expander port** on the OpenSprinkler controller (keyed; fits only one way).
2. The other end:
   - **OpenSprinkler v3**: Into either side of the expander board (both sides are equivalent). For multiple expanders: daisy-chain the boards with additional cables.
   - **OpenSprinkler Pi (OSPi)**: Into the **IN** port of the expander board. For multiple boards: connect them in sequence using **OUT → IN**.

### Configure the DIP switches

![DIP Switch Configuration](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/dip_switch.png)

For **OpenSprinkler v3**, each expander board must have a **unique index (1–4)**. The DIP switch is on the back of the expander board:

| Expander | Index | DIP switch position |
|-------------|-------|----------------------|
| 1st expander | Index 1 | DOWN – DOWN |
| 2nd expander | Index 2 | UP – DOWN |
| 3rd expander | Index 3 | DOWN – UP |
| 4th expander | Index 4 | UP – UP |

> On **OSPi**, there is no DIP switch – the index is determined by the order in the chain.

### Zone assignment

| Device | Zones |
|-------|-------|
| Main controller | Zones 1–8 |
| 1st expander | Zones 9–24 |
| 2nd expander | Zones 25–40 |
| 3rd expander | Zones 41–56 |
| 4th expander | Zones 57–72 |

### Set the number of zones in software

The firmware automatically detects the highest expander index. However, the **total number of zones must still be set manually** in the software settings:

**Edit Options → Zone Handling → Number of Zones**

You can also enable more zones than physically exist – these are then used as **virtual zones** (Remote/HTTP(S)/RF). See [[en/Bedienoberfläche|User Interface]].

---

## Step 4: Set up Wi-Fi / Ethernet

### Wi-Fi (all OpenSprinkler v3 versions)

1. On first startup (or after a Wi-Fi reset), OpenSprinkler starts in **AP mode (Access Point)** and broadcasts an SSID such as `OS_xxxxxx`, which is shown on the LCD.
2. Connect your smartphone/computer to this open SSID.
   - *Android*: If it says “Wi-Fi has no internet connection,” choose **Accept**.
3. Open a browser at `192.168.4.1` for the **Wi-Fi configuration page**.
4. Enter the SSID and password of your home network. BSSID and channel are filled automatically.
5. Click **Connect**. If the connection succeeds, the controller restarts in Wi-Fi station mode.
6. Press button **B1** on the controller to display the assigned **device IP**. Enter this IP in the browser or in the OpenSprinkler app.
   - The default device password is **opendoor**. Change it immediately after setup for security reasons!

### LAN (wired Ethernet) – starting with OpenSprinkler v3.2

![Wired Ethernet](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_wired_ether.png)

1. **Power off the main controller**.
2. **OpenSprinkler v3.4**: Plug the ribbon cable firmly into the connector labeled **Ether** (on the right side of the controller). **Do not** plug it into the expander connector!
3. **OpenSprinkler v3.2–3.3**: Plug the ribbon cable into the Ethernet module (keyed; only one orientation is possible).
4. Plug an RJ45 network cable from the router into the module.
5. Power on the controller. It detects the network and connects automatically.

---

## Reset Wi-Fi

To return to AP mode without deleting other settings:

- Leave the controller powered on; **press and hold B3**, then within 1–2 seconds **press B2** (like `Ctrl+C`) until “**Reset to AP mode?**” appears.
- Confirm with **B3**.
- Alternatively via the app/web UI: **Edit Options → Reset → Reset Wi-Fi**.
- If neither works: perform a factory reset (see below).

---

## Reset the password

If you forgot the device password:

1. Power the controller off and on again.
2. As soon as the **OpenSprinkler logo** appears, **hold B3** until “**Setup Options**” is shown.
3. Press **B3** repeatedly until “**Ignore Password**” appears. Press **B1** to select **Yes**.
4. **Hold B3** until the controller restarts.
5. You can now log in with any password (or leave it blank).
6. For security, set a new password immediately and switch “Ignore Password” back to **No**.

---

## Factory reset

> ⚠️ A factory reset deletes all programs, settings, logs, and data. If you still have access to the controller, export your configuration first (**Side Menu → Export Configuration**).

**OpenSprinkler v3.x:**
1. Power the controller off and on again.
2. As soon as the **OpenSprinkler logo** appears, **hold B1** until “**Factory Reset?**” appears.
3. Change the answer to **Yes**.
4. **Hold B3** until the controller restarts.

After the reset: the default password is `opendoor`, and Wi-Fi is back in AP mode.

**OSPi:**
1. Open a terminal and navigate to the firmware folder: `cd ~/OpenSprinkler-Firmware`
2. Delete `done.dat`: `sudo rm -f done.dat`
3. Restart the Raspberry Pi.

---

## Sensor setup (overview)

OpenSprinkler supports **two independent sensor inputs** (SN1, SN2):

| Sensor type | Description | Connection |
|-----------|-------------|-----------|
| **Rain sensor** | Stops irrigation when it rains | SN1/SN2 + GND |
| **Soil moisture sensor** | Stops irrigation when the soil is moist enough (binary signal) | SN1/SN2 + GND |
| **Program switch** | Starts Program 1 (SN1) or Program 2 (SN2) with a button press | SN1/SN2 + GND |
| **Flow sensor** | Measures flow rate in real time (SN1 only) | SN1 + GND (2-wire) or GND/+5V/SN1 (3-wire) |

For **analog sensors** (for example analog soil moisture measurement), use an [analog-digital adapter](https://opensprinkler.com/product/a2dadapter/).

---

## Check expander detection

![Expander Detection in the Web UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

After connecting an expander board:

1. Restart the controller so the expanders are detected.
2. In the web UI: check **Edit Options → Zone Handling → Number of Zones**.
   - If more than 8 zones are shown, the expander has been detected.
   - Select the desired number of zones from the drop-down list.

---

## Technical specs

| Property | OpenSprinkler v3.x | OSPi |
|------------|-------------------|----|
| AC input voltage | 22–28 VAC | 22–28 VAC |
| DC input voltage | 6–24 VDC | — |
| Power consumption | 0.5–0.9 W | 0.5 W + RPi |
| Number of zones | 8 (expandable to 72) | 8 (expandable to 200) |
| AC valve driver | 1 A/zone (Triac) | 1 A/zone (Triac) |
| DC valve driver | 2 A/zone (MOSFET) | — |
| Latch valve driver | 6 A peak/zone | — |
| Dimensions v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Next

- [[en/Schnellstart|Quick Start]] – Short guide for first startup
- [[en/WLAN-Einrichtung|Wi-Fi Setup]] – Advanced network configuration
- [[en/Bedienoberfläche|User Interface]] – Web UI overview
- [[en/Troubleshooting|Troubleshooting]] – Common installation problems and solutions
