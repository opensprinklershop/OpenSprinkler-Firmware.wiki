# Controller Options

> Available via: Footer Menu → **Edit Options** (`Alt+O`)

This page provides a complete description of all OpenSprinkler controller settings.

---

## System settings

- **Location:** Tap *Location* to open a map and search for your address, or click the pencil icon ✏️ to enter GPS coordinates manually.
  - **PWS Location:** When using **WUnderground (WU)** as the weather data provider, a **Personal Weather Station (PWS)** location must be selected.
    1. First enter a valid **WU API key** on the [Weather & Sensors](#weather--sensors) tab and submit it.
    2. Return to the location setting – available PWS locations will appear as **blue dots** on the map.
    3. Click one of the blue dots to select your PWS location.
- **Time zone:** Time zone and daylight saving time are detected automatically from your location (through weather queries; internet required), so the dropdown is grayed out by default.
  - To **override it manually**, clear the location field (✖️ icon) – then the time zone becomes editable.
- **Enable Logging:** Stores log data in the internal flash memory (enabled by default).

---

## App settings

These settings are stored locally in the app/user interface and do not affect the controller.

| Setting | Description |
|:------------|:-------------|
| **Use Metric / 24-Hour Time** | Choose the preferred unit system (imperial or metric) and time format (12-hour or 24-hour). Automatic detection is the default. |
| **Sort Stations by Groups / Names** | Sort zones on the home page by sequential groups and/or names (instead of only by zone index). |
| **Show Disabled** | Toggle visibility of disabled stations and programs. |
| **Show Station Number** | Show the numeric index next to the zone name. |

---

## Configure master

The firmware supports up to **two independent master stations**, each with customizable settings:

| Setting | Description |
|:------------|:-------------|
| **Master Station** | Select a zone as a master (pump relay). Any zone can be assigned. A master zone is activated together with other zones. |
| **Master On Adjustment** | Fine-tune when the master **turns on** (`−600` to `+600` seconds, in 5-second steps). Example: `+15` → master turns on 15 seconds **after** a related zone starts. `−60` → master turns on 60 seconds **before** zone start. |
| **Master Off Adjustment** | Same as above, but for the master **turn-off time**. |

---

## Zone handling

| Setting | Description |
|:------------|:-------------|
| **Number of Stations** | OpenSprinkler automatically detects the available zones (including expanders), but the number must still be configured manually. It may exceed the number of physical zones to include **Virtual Zones** (Remote, HTTP, RF, GPIO). Default: `8` zones. |
| **Station Delay** | Time gap between consecutive zones (`−600` to `+600` s, in 5-second steps). Default: `0`. Example: `+60` → next zone starts 1 minute **after** the previous one. `−15` → next zone starts 15 seconds **before** the previous one ends (overlap). |

---

## Weather & sensors

### Adjustment method

| Method | Description |
|:--------|:-------------|
| **Manual** (default) | Set **% Watering** manually. |
| **Zimmerman** | Automatic calculation based on temperature, humidity, and rainfall. |
| **ETo (Evapotranspiration)** | Calculation based on evapotranspiration measurements. |
| **Custom** | Your own weather service script (custom URL). |

Detailed explanations are available on [OpenSprinkler Support](https://openthings.freshdesk.com/support/solutions/articles/5000823370).

### Adjust interval programs using multi-day average

Available for **Zimmerman** or **ETo**. Allows interval programs to use the **average watering value** across the whole program interval instead of just the previous day's value.

- **Example:** A 4-day interval program uses the 4-day average.
- Applies only when weather adjustment is enabled for the program.
- Limited by the provider's historical data (for example Apple = 10 days).
- The multi-day averages are shown in **System Diagnostics**.

### Weather restrictions

Available for all adjustment methods (including Manual):

| Restriction | Description |
|:-------------|:-------------|
| **Rain** | Skip watering if the **total rain forecast** exceeds a set amount over a number of days (for example 0.5 inch in the next 3 days). Value `0` disables the rule. |
| **Temperature** | Skip watering if the **current temperature** drops below a value (for example 10 °C). Value `−40` disables the rule. |
| **California Rule** | Legacy rule – skip watering if >0.1" of rain fell in the last 48 hours. |

Active weather restrictions are shown on the home page and in System Diagnostics.

### Weather data providers

| Provider | Description |
|:---------|:-------------|
| **Apple** (default) | Worldwide, 10-day forecast |
| **OpenMeteo** | Open-source, worldwide |
| **AccuWeather** | API key required |
| **Weather Underground (WU)** | API key + PWS location required |
| **DWD** | Germany only |

### % Watering

Global scaling factor for watering runtimes. Default: `100%`.

- Only directly editable with the **Manual** adjustment method.
- Example: `75%` → all watering times are multiplied by 0.75.
- Applies only to programs with **weather adjustment** enabled.

---

## Sensor setup

OpenSprinkler supports **two independent sensors** (`SN1`, `SN2`) with configurable types:

| Sensor type | Function | Connection |
|:----------|:---------|:----------|
| **Rain sensor** | Stops irrigation when it rains | SN1/SN2 + GND |
| **Soil moisture sensor** | Stops when the soil is moist enough (binary signal) | SN1/SN2 + GND |
| **Program switch** | Starts Program 1 (SN1) or Program 2 (SN2) with a button press | SN1/SN2 + GND |
| **Flow sensor** | Measures flow rate and total volume (SN1 only) | SN1 + GND (2-wire) or GND/+5V/SN1 (3-wire) |

> ⚠️ **Important:** Connect sensor cables to **SN + GND**. Do **NOT** connect sensor wires to **COM**! OpenSprinkler uses **GND** (not COM) as the common connection for sensor inputs.

### Rain / soil sensor

- Choose **Normally Open** or **Normally Closed** (most common type).
- Supports only sensors with **binary ON/OFF signals** (dry-contact switches).
  - For **analog sensors**: use an [analog-digital adapter](https://opensprinkler.com/product/a2dadapter/), which converts an analog signal with an adjustable threshold into an ON/OFF signal.
- **Delayed On:** Sensor must stay active for a minimum time before triggering (prevents false triggers).
- **Delayed Off:** Hold time after the sensor is deactivated (extends sensor activation).

### Flow sensor

- Supports all **2-wire dry-contact flow sensors** (recommended): connect both wires to **SN1 + GND**.
- Also supports **3-wire sensors** with +5V: `GND` (black) → `GND`, `5V` (red) → `+5V` (VIN), `Data` (yellow) → `SN1`.
- **Flow pulse rate:** Found in the sensor data sheet (used to convert pulse count into water volume).
- The signal frequency should **not exceed 50 Hz**, because higher frequencies can cause inaccuracies.
- For **analog soil moisture measurement**, use an [analog-digital adapter](https://opensprinkler.com/product/a2dadapter/).

---

## Integrations

| Integration | Description |
|:------------|:-------------|
| **OTC** | OpenThings Cloud token for remote access. See the [OTC support article](https://openthings.freshdesk.com/support/solutions/articles/5000879535). |
| **MQTT** | Configure the MQTT broker (server, port, user, password, topic). See the [MQTT support article](https://openthings.freshdesk.com/support/solutions/articles/5000859089). |
| **E-Mail** | SMTP server, sender, recipient for email notifications. See the [email support article](https://openthings.freshdesk.com/support/solutions/articles/5000889759). |
| **IFTTT** | Webhooks key for IFTTT applets. See the [IFTTT support article](https://openthings.freshdesk.com/support/solutions/articles/5000716372). |
| **Notification Events** | Configure which events trigger notifications. See [[EN-Benachrichtigungs-Ereignisse|Notification Events]]. |

> ⚠️ **Usage note:** Enabling too many events or notification methods can cause significant delays, missing responses, or even skipped short watering cycles.

- **Device Name:** A custom name for this controller, shown on the home page and in notifications.

---

## LCD screen

| Setting | Description |
|:------------|:-------------|
| **Idle Brightness** | Adjust LCD brightness when the controller is idle. Lower values extend LCD life. A value of `0` turns the LCD completely off when idle. Pressing any button wakes it again. |

---

## Advanced settings

| Setting | Description |
|:------------|:-------------|
| **HTTP Port** | Change the device HTTP port. Default: `80`. |
| **Current Threshold** | Triggers an undercurrent notification if the current draw of a zone (`mA`) falls below this value when it finishes running (for example broken wire or failed solenoid). Default: `100 mA`. Value `0` disables detection. |
| **Maximum Current** | Triggers an overcurrent alarm if the current draw `mA` exceeds this value at any time. If detected at zone start: the affected zone is shut off immediately. If detected during operation: all active zones are shut off. Value `0` = system default. Value `2550` (max.) disables the feature (⚠️ **not recommended**). |
| **Boost Time** *(DC/Latch only)* | Voltage boost duration (`0–1000 ms`). Default: `320 ms`. Increase it when using a weak DC adapter. |
| **Target PD Voltage** *(DC v3.4 only)* | Desired USB-C PD (Power Delivery) voltage. Value `0` = system default. Ideal value: holding current × coil resistance (for example 0.25 A × 30 Ω = 7.5 V). Shown only when the power supply supports PD/PPS/AVS. |
| **Latch On/Off Voltage** *(Latch only)* | Boost voltages for activating/deactivating latching solenoids. Maximum: `24V`. |
| **NTP IP Address** | Custom NTP server. `0.0.0.0` = system default. |
| **Ignore Password** | When enabled, any device password is accepted. |
| **Auto-Refresh Special Stations** | Periodically sends commands to virtual stations (RF/Remote/HTTP) to keep them synchronized with the main controller. |
| **Use NTP Sync** | Automatic time synchronization. To set the device time manually: disable it. |
| **Use DHCP** | Obtain the IP address automatically from the router. **Recommendation: leave enabled.** For a fixed IP, use DHCP reservation on the router. If disabled, Static IP, Gateway, Subnet, and DNS must be entered manually. |

---

## Reset

| Action | Description |
|:-------|:-------------|
| **Clear Log Data** | Delete all saved logs. |
| **Reset All Options** | Reset all options to factory defaults. |
| **Delete All Programs** | Delete all programs. |
| **Reset Station Attributes** | Reset all station settings to factory defaults. |
| **Reset Wi-Fi** *(v3 only)* | Return to Wi-Fi AP mode for reconfiguration. |

---

## Back up configuration

- **Export:** Side Menu → Export Configuration → JSON file
- **Import:** Side Menu → Import Configuration → select JSON file

> 💡 **Tip:** Back up your configuration before every firmware update!

---

## Next

- [[EN-Benachrichtigungs-Ereignisse|Notification Events]] – All 17 configurable notification events
- [[EN-Programme|Programs]] – Create and manage irrigation programs
- [[EN-Firmware-Update|Firmware Update]] – Update firmware
- [[EN-Analog-Sensor-API|Analog Sensor API]] – Analog sensors and Modbus RS485

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
