# Irrigation Programs

> OpenSprinkler supports up to **40 programs**. Each program can be configured individually with schedules, runtimes per zone, weather corrections, and repeats.

---

## Manage programs

Access via **Footer Menu → Edit Programs** (`Alt+P`).

From here, you can:
- **Add** programs (➕ top right)
- **Edit** them (tap the program)
- **Copy** them (copy icon)
- **Delete** them (delete icon)
- **Start them manually** (play icon)
- **Reorder** them (arrow icon ⬆️)

---

## Program settings

### Basic settings

| Setting | Description |
|-------------|-------------|
| **Program name** | Up to 32 characters. Supports annotations (see below). |
| **Enabled** | Enable/disable a program without deleting it. |
| **Use Weather Adjustment** | Apply weather-based adjustments: current watering level (%), weather restrictions, and multi-day average (interval programs only). |
| **Enable Date Range** | Restrict program operation to a date range. Examples: `05/15–09/15` (May 15 to Sep 15); `11/10–02/20` (Nov 10 to Feb 20 of the following year). |
| **Start time** | First start time (for example `8:15 AM`). Also supports **sunrise/sunset** with optional offset. |

---

### Program types

| Type | Description |
|-----|-------------|
| **Weekly** | Runs on selected **days of the week**. |
| **Interval** | Runs **every N days** (1–128). With “Starting In”: offset relative to today (0 = today, 1 = tomorrow, etc.). Weather-adjustment multi-day average applies to this type. |
| **One-Time** | A one-time program that **deletes itself automatically** after it runs. |
| **Monthly** | Runs on a specific day **every month** (1 = 1st day, 0 = last day). |
| **Odd Days** | Runs only on odd-numbered days (skips the 31st and Feb 29). |
| **Even Days** | Runs only on even-numbered days. |

---

### Zone runtimes

Runtime per zone, from **1 second to 64,800 seconds (18 hours)**.

Also supports using **sunrise to sunset** or **sunset to sunrise** as a runtime.

---

### Additional start times

| Option | Description |
|--------|-------------|
| **Fixed** | Up to 3 more cycles at arbitrary times of day. |
| **Repeating** | Repeat at regular intervals (for example every 45 minutes for 8 additional cycles). Useful for “cycle and soak” with long watering runtimes. Can continue past midnight. |

---

## Program preview

Use **Footer Menu → Preview Programs** (`Alt+V`) to visualize all programs.

- **Today's schedule** is shown by default; use ⬅️/➡️ to browse other days.
- **Current time** is shown as a pink vertical line. Zooming and panning are possible.
- **Colored bars** show runtimes and program names; tapping a bar opens the program editor.

**Simulation accuracy**: The preview uses the same scheduling logic as the firmware and takes master zones, station delay, master on/off adjustments, and sequential groups into account.

**Weather and dynamic events**:
- Rain delay and sensors are ignored (they depend on real-time conditions).
- Programs with “Use Weather Adjustment” enabled scale according to the current watering level:
  - **Manual**: The same % applies to all preview days.
  - **Zimmerman/ETo**: The current % applies only to today; all other days assume 100%.
  - Weather restrictions and multi-day averages apply only to today's schedule.

---

## Program name annotations

### Order annotations

By default, a program runs zones in ascending index order. Add `>` followed by a letter to the program name to change the order:

| Code | Order |
|--------|------------|
| `>I` | Descending by zone index |
| `>n` | Ascending by zone name |
| `>N` | Descending by zone name |
| `>r` | Random order |
| `>a` | Alternate ascending/descending by index |
| `>A` | Alternate descending/ascending by index |
| `>t` | Alternate ascending/descending by name |
| `>T` | Alternate descending/ascending by name |

**Example**: A program named `Summer Garden >t` runs the first time in ascending name order, the next time in descending name order, then continues alternating.

### Reboot annotations

Special program names trigger automatic reboots:

| Name | Action |
|------|--------|
| `:>reboot` | Reboot when the controller is idle (no active zones). |
| `:>reboot_now` | Reboot immediately, regardless of running zones. |

Both actions are delayed by **one minute after the scheduled start time**. The program must include at least one zone with a non-zero runtime (but it does not actually run).

**Example**: A program named `:>reboot` scheduled daily at `2:00 AM` causes the controller to reboot every day at 2 AM.

---

## Weather adjustment

### Adjustment methods

| Method | Description |
|---------|-------------|
| **Manual** (default) | Set the watering level (%) manually. |
| **Zimmerman** | Automatic calculation based on temperature, humidity, and rainfall. |
| **ETo (Evapotranspiration)** | Calculation based on evapotranspiration measurements. |
| **Custom** | Your own weather service script. |

### Weather restrictions

Available for all adjustment methods (including Manual):

| Restriction | Description |
|-------------|-------------|
| **Rain** | Skip watering if the total rain forecast exceeds the configured amount over N days (for example 12.7 mm in the next 3 days). Value 0 disables this rule. |
| **Temperature** | Skip watering if the current temperature falls below the configured value (for example 10 °C). Value -40 disables this rule. |
| **California Rule** | Legacy: skip watering if >2.54 mm of rain fell in the last 48 hours. |

### Weather data providers

| Provider | Feature |
|----------|-------------|
| **Apple** (default) | Worldwide, 10-day forecast |
| **OpenMeteo** | Open-source, worldwide |
| **AccuWeather** | API key required |
| **Weather Underground (WU)** | API key + PWS location required |
| **DWD** | Germany only |

---

## Sequential groups and parallel operation

OpenSprinkler supports both **sequential** and **parallel** zone operation:

| Group | Behavior |
|--------|-----------|
| **Group A** (default) | All zones in Group A run one after another |
| **Groups A–D** | Zones in different groups run at the same time |
| **Parallel (P)** | Zone runs independently of all other zones |

**Example**: Zones 1–3 in Group A, zones 4–6 in Group B → Groups A and B can water at the same time.

> 💡 **Note about older firmware**: Earlier versions had a simple “Sequential” flag. This was replaced by the multi-group system, which offers more flexibility.

---

## Run-Once Program

**Footer Menu → Run-Once Program** (`Alt+R`):

- Load runtimes from an existing program or enter them manually.
- All relevant zone attributes are applied (master, sequential group, etc.).
- Option: apply the current watering level (%).
- If the program is configured as **Repeating**, the system automatically creates a run-once program.
- **Scheduling options** if zones are already running:
  - **Append**: Run after the existing zones.
  - **Insert at Front**: Run now and pause the others.
  - **Replace**: Run now and cancel the others.

### Start a program via the buttons

Programs can also be started without Wi-Fi using the controller buttons:

1. **Hold B3** until “**Run a Program**” appears.
2. Press **B3** repeatedly to cycle through the available programs.
3. **Hold B3** to start the selected program.

### Create a manual-only program

A program that never runs automatically but can still be started manually:

Create a new program and set it to **Disabled**. It will still be available for manual starts and run-once programs.

---

## Next

- [[en/Bedienoberfläche|User Interface]] – Web UI and zone control
- [[en/Optionen|Options]] – Weather settings and all options
- [[en/FAQ|FAQ]] – Frequently asked questions about programs
