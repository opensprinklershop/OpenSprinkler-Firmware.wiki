# User Interface

> OpenSprinkler provides a complete web-based user interface that works on smartphones, tablets, and desktop computers in any modern browser. You can also use the free **OpenSprinkler app** (iOS, Android, macOS).

---

## LCD display and button controls

![LCD Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

The 128×64 OLED display shows time, zone status, system status, and sensor information.

### Display symbols on the LCD

- **Master 1** (if enabled) is shown as the letter `M`; **Master 2** as `N`.
- By default, the LCD shows the status of the first 8 zones on the main controller (`MC`). Any running zone is shown with a three-character animation: `. o O`
- Press **B3** to switch between groups: `MC` (main controller), `E1`, `E2`, `E3` ... (expander groups).
- When the system is inactive, `(System Idle)` is shown at the top.
- In **Remote Extension mode**, a radar icon 📡 is shown.
- When **Pause Queue** or **Rain Delay** is active, a clock icon 🕒 is shown.
- If **Sensor 1** is configured, a letter for the type appears:
  - `r`: rain sensor
  - `s`: soil moisture sensor
  - `p`: program switch
  - `f`: flow sensor
  - Active rain sensor: 🌧️, active soil moisture sensor: 💧
- **Sensor 2** follows the same pattern.

---

### Button mapping (complete reference)

| Button / combination | Function |
|---------------------|---------|
| **Briefly press B1** | Show IP address, port, and OTC status |
| **Briefly press B2** | Show MAC address |
| **Briefly press B3** | Switch between main controller (`MC`) and expander groups (`E1`, `E2` ...) |
| **Hold B1** | Stop all zones immediately |
| **Hold B2** | Restart controller |
| **Hold B3** | Start a program manually |
| **B1 + B2** | Hold B1, then press B2 (like `Ctrl+C`) → show gateway IP (router) |
| **B2 + B1** | Show external (WAN) IP |
| **B2 + B3** | Show the timestamp of the last weather service response |
| **B3 + B2** | Reset to AP mode (Wi-Fi reconfiguration) |
| **B1 + B3** | *(Internal only)* Start quick test program (2 s per zone) |
| **B3 + B1** | Show the timestamp of the last reboot and the reboot reason |

**During boot – while the OpenSprinkler logo is visible:**

| Button during startup | Function |
|-----------------|---------|
| **B1** | Start factory reset |
| **B2** | Start internal test mode |
| **B3** | Open setup options |

---

## Web interface – overview

### Local access

1. Press **B1** to show the device IP and HTTP port (for example `192.168.1.122:80`).
2. Open a browser and enter `http://<IP address>`.
3. Default password: **`opendoor`** (change it immediately after the first login).
4. In the OpenSprinkler app: **Add Device Manually** → enter the IP address.

### Remote access (via OTC)

1. Configure an **OpenThings Cloud (OTC) token** in the options.
2. In the app: enter the **OTC token** instead of the IP.
3. In the browser: open `https://cloud.openthings.io/forward/v1/<token>`.
4. No router port forwarding required.

---

## Home page

The home page gives you an overview of all zones, the current system status, and weather conditions:

- **Weather icon** and current **temperature/rain information**
- **Device time**
- **Watering level (% Watering)** – global runtime scaling
- **Zone cards** – status of each zone
- **Device status** – at the bottom

The **bell icon 🔔** (top right) appears when notifications are available.  
The **menu icon ☰** (top left) opens the side menu.

### Device status footer

The footer shows, in this priority order:

1. System enabled/disabled status
2. Currently running zones
3. Active pause queue / rain delay status
4. When idle: last zone that ran or “System Idle”

Additionally, when the related features are enabled:
- **Current flow** (if a flow sensor is enabled)
- **Total current draw** (when zones are active)
- **Overcurrent warning** (if overcurrent is detected)

---

## Side menu

You can open the side menu at any time by **swiping from left to right** or tapping the **☰ icon** in the upper-left corner.

| Menu item | Function |
|-----------|---------|
| **Manage Sites** | Manage multiple controllers (mobile app only) |
| **Export/Import Configuration** | Back up or restore settings and programs |
| **About** | Show app version, firmware version, and hardware version |
| **Localization** | Change the display language |
| **OpenSprinkler.com Login** | Cloud sync for zone photos and configuration sync |
| **Disable Operation** | Disable zone operation (for example during a longer pause) |
| **Change Password** | Change the device password |
| **Reboot OpenSprinkler** | Perform a software restart |
| **System Diagnostics** | Detailed diagnostics: last reboot, last weather fetch, OTC status |

### Cloud-synced features

By logging in to **OpenSprinkler.com** (Side Menu → OpenSprinkler.com Login), the following features become available:

- **Zone photos:** Add photos for each zone, which are shown in the app as the background image of the zone card. The photos are synchronized across all devices through the cloud.
- **Configuration sync:** Device settings and programs can be backed up automatically to the cloud and restored on a new device (for example after replacing a controller).

> 💡 Cloud synchronization is optional and works only while you are actively signed in. The controller can still be operated fully without a cloud login.

---

## Zone cards

Each zone (station) is shown as a card. The **⚙️ icon** next to the zone name opens the **attribute dialog**.

### Basic settings

- **Zone name**: Up to 32 characters. If the last 5 characters of the name contain a numeric value, a **flow alert** is triggered when the measured flow exceeds it (for example `Front Yard 1.357`).
- **Use master**: If enabled, the assigned master zone is activated together with this zone.
- **Ignore rain / Sensor1 / Sensor2**: The zone ignores manual rain delay or sensor(s).
- **Disable**: Disable and hide the zone.

### Advanced settings

- **Sequential group**: Assign the zone to a **sequential group** (`A–D`) or the **parallel group** (`P`).
  - Zones in the same group run **one after another**.
  - Zones in different groups can run **at the same time**.
  - **Parallel (P)**: Runs independently of all other zones.

### Zone types (virtual zones)

| Type | Description |
|-----|-------------|
| **Standard** | Normal irrigation output (default) |
| **RF** | Controls RF radio sockets via an external transmitter (433/315 MHz) |
| **Remote Station (IP)** | Controls a zone on another OpenSprinkler (IP + port + zone index) |
| **Remote Station (OTC)** | Like IP remote, but via OpenThings Cloud token (cross-device) |
| **GPIO** | Switches a GPIO pin directly (high/low configurable) |
| **HTTP** | Sends an HTTP GET request when enabling/disabling the zone |
| **HTTPS** | Like HTTP, but encrypted |

---

## Footer menu

The **footer menu** (grid icon #️⃣, bottom right) gives quick access to common actions:

| Action | Shortcut |
|--------|-------------|
| Preview Programs | `Alt+V` |
| View Logs | `Alt+L` |
| Change Rain Delay | `Alt+D` |
| Pause Station Run | `Alt+U` |
| Run Once | `Alt+R` |
| Edit Programs | `Alt+P` |
| Edit Options | `Alt+O` |
| Stop All Zones | — |
| Show/Hide Disabled Zones | — |

> 💡 On a laptop/desktop, you can also open the menu with the `M` key.

---

## Start / stop a zone manually

**Start**: Tap a zone card → enter the runtime → confirm.  
If another zone in the **same sequential group** is already running, an **“Instant Start”** checkbox appears.

If zones are already running, a **scheduling option** appears:

| Option | Behavior |
|--------|-----------|
| **Append** | The zone is queued **after** the existing zones. |
| **Insert at Front** | The zone starts **immediately**, all other zones are **paused** (and resumed afterward). |
| **Replace** | The zone starts **immediately**, and all other running zones are **canceled**. |

**Stop**: Tap a running zone card → confirm.  
If there are more zones queued in the same group, **“Advance Remaining Zones”** appears.

---

## Rain delay

Use **Footer Menu → Change Rain Delay** to set a custom delay (in hours).  
Affected zones stop immediately. To remove it: click the status bar at the bottom or set the delay to `0`.

---

## Pause zone operation

Pauses all active and queued zones:

- Running zones stop immediately and resume when the timer expires.
- Programs whose start time falls within the pause window are shifted.
- The footer shows the **pause status**.

Change or remove the pause: click the status bar or use **Footer Menu → Change Pause**.

---

## Logs

OpenSprinkler records: **zone activity**, **rain delays**, **sensor events**, **flow volume**, and **watering level changes**.

Access: **Footer Menu → View Logs** (`Alt+L`)

- **Options tab**: Choose start and end date (default: last 7 days).
- **Table tab**: Tabular view.

---

## Edit options

Configure all controller settings via **Footer Menu → Edit Options** (`Alt+O`). A detailed description of all options is available under [[Optionen-EN|Options]].

---

## Run-Once Program

**Footer Menu → Run-Once Program** (`Alt+R`) starts a **one-time** program without saving it permanently. Here you can:

- Load **preset watering times** from an existing program
- Start a **quick test program**
- Adjust the watering time for each station manually
- Choose whether the current **% Watering** should be applied

All relevant zone attributes are applied (Use Master, Sequential Group, Station Delay, Master On/Off Adjustment).

If zones are already running, a **scheduling option** appears:

| Option | Behavior |
|--------|-----------|
| **Append** | The program runs **after** the existing zones. |
| **Insert at Front** | The program starts **immediately**, other zones are **paused**. |
| **Replace** | The program starts **immediately**, other running zones are **canceled**. |

> 💡 **Tip – Start a program with the controller buttons:** Hold **B3** until **“Run a Program”** appears, navigate through the available programs with **B3**, and hold **B3** to start the selected one.

> 💡 **Tip – Create a manual-only program:** To create a program that does not run automatically but remains available for manual execution, create a program and set it to **Disabled**.

---

## Next

- [[Programme-EN|Programs]] – Create and manage irrigation programs
- [[Optionen-EN|Options]] – All setting options in detail
- [[Benachrichtigungs-Ereignisse-EN|Notification Events]] – Configurable notification events
- [[Installation-EN|Installation]] – Hardware and wiring
- [[Troubleshooting-EN|Troubleshooting]] – Solve problems

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
