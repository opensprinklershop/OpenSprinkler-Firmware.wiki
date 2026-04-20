# API-Referenz

Vollständige REST-API-Dokumentation für OpenSprinkler Firmware 2.2.1(4).

**Basis-URL:** `http://<controller-ip>/`  
**Authentifizierung:** MD5-Hash des Passworts als `pw`-Parameter

---

## Firmware 2.2.1(4) API Reference [Nov 1, 2025]

### 0. Overview

* **Authentication** (`pw`): All API calls require the device password via the `pw` parameter. The value must be provided as a lowercase MD5 hash. The OpenSprinkler app and web interfaces handle this hashing automatically. If you are making direct API calls, you must hash your plaintext password before sending the request. You can use any standard [MD5 generation tool](https://www.md5hashgenerator.com/) for this.
* **Device IP**: Throughout this document, `os-ip` denotes the controller's IP address or hostname.
* **Command Parameters**: Parameters can be sent in any order. You do NOT need to include every parameter in a request - any omitted parameter will retain its current value on the device.
* **Return values** are all formatted in JSON, for example: `{"fwv":221}`, `{"result":1}`. Below is the list of error codes:

|Code|Meaning|
|:---|:------|
|`1` |Success|
|`2` |Unauthorized (missing device password or device password is incorrect)|
|`3` |Mismatch (new password and confirmation password do not match)|
|`16`|Data Missing (missing required parameters)|
|`17`|Out of Range (value exceeds the acceptable range)|
|`18`|Data Format Error (provided data does not match required format)|
|`19`|RF code Error (RF code does not match required format)|
|`32`|Page Not Found (page not found or requested file missing)|
|`48`|Not Permitted (e.g. cannot operate on the requested station)|
|`64`|Upload failed (e.g. OTA firmware update failed)|

---
### 1. Major Changes

* **Support for DC-Powered OpenSprinkler v3.4**: Includes two new variables related to **USB-PD (Power Delivery)**:
    * `tpdv` (Target PD Voltage), in [controller options](#4-get-options-jo) (`/jo`), sets the target PD voltage.
    * `apdv` (Actual PD Voltage), in [controller variables](#2-get-controller-variables-jc) (`/jc`), reports the active PD voltage.
* **Queuing Option for Manual Runs**: Manual actions can now choose whether new zones run immediately or later. Applied to [**Manual Station Run**](#11-manual-station-run-cm), [**Run-Once**](#17-run-once-program-cr), and [**Manual Program Start**](#12-manually-start-a-program-mp).
    * A new parameter `qo` is added for these commands, allowing a choice between appending zones to the queue, inserting them at the front, or replacing the existing queue.

In the following, <span class="hl">new changes since the last firmware are highlighted in green like here.</span>

---

### 2. Get Controller Variables `/jc`
**Usage**: <code>http://os-ip/jc?**pw**=xxx</code>

|Variable |Explanation |
|:--------|:---------- |
|`devt` | Device time in Unix epoch seconds (local time, adjusted to the device’s time zone).|
|`nbrd` | Number of 8-station groups/boards, including the main controller.|
|`en`   | Operation enable bit (`1`: enabled; `0`: disabled).|
|`sn1`  | Sensor 1 status (`1`: active; `0`: inactive).|
|`sn2`  | Sensor 2 status (OS v3.x and OSPi only).|
|`rd`   | Rain delay flag (`1`: manual rain delay active; `0`: not active).|
|`rdst` | Rain delay stop time (epoch seconds); `0`: rain delay is not in effect.|
|`sunrise`| Today’s sunrise time, number of minutes since midnight.|
|`sunset` | Today’s sunset time, number of minutes since midnight.|
|`eip`  | External IPv4, as a 32-bit integer: `(ip[3]<<24)+(ip[2]<<16)+(ip[1]<<8)+ip[0]`.|
|`lwc`  | Timestamp (epoch seconds) of the last weather **request**.|
|`lswc` | Timestamp (epoch seconds) of the last weather **response**. `0` means no successful response yet.|
|`lupt` | Last device reboot time (epoch seconds).|
|`lrbtc`| Cause code for the last reboot (see [List of Reboot Causes](#24-list-of-reboot-causes)).|
|`lrun` | Last run record: `[station_index, program_index, duration, end_time_epoch]`.|
|`RSSI` | Wi-Fi signal strength (`dBm`, OS 3.x only).|
|`mac`  | Hardware MAC address.|
|`loc`  | GPS coordinates of the device location.|
|`jsp`  | JavaScript URL. Default: `https://ui.opensprinkler.com/js`|
|`wsp`  | Weather script URL. Default: `weather.opensprinkler.com`|
|`wto`  | Weather adjustment options (fields depend on the selected adjustment method).|
|`wtdata`| Raw data relayed from the weather server; used to compute watering percentage.|
|`wterr`| Error code from the last weather server response (see [List of Weather Error Codes](#25-list-of-weather-error-codes)).|
|`ifkey`| IFTTT Webhooks key (enables IFTTT notifications).|
|`mqtt` | MQTT configuration parameters.|
|`curr` | Total current draw across all zones (`mA`). Available only on controllers with current sensing capability.|
|`sbits`| Station status bits. An array where each byte is an LSB bitfield for an 8-station group. Example: `2` (`0b00000010`) → `2nd` station is open; `192` (`0b11000000`) → `7th` and `8th` stations are open.|
|`ps`   | Program status per station: each element represents a station consisting of four numbers `[pid, rem, start, gid]` where `pid`: program index (`0`: not running), `rem`: remaining seconds, `start`: start time, `gid`: sequential group ID. If a station’s `sbit=0` but `pid!=0`, it’s queued (waiting but not running yet). |
|`flwrt`| Flow count window (seconds). This value is firmware-dependent and is <u>**NOT**</u> the flow sampling rate. Instead `flcrt/flwrt` gives the flow rate (clicks per second).|
|`flcrt`| Flow count (windowed): number of flow-sensor clicks during the last `flwrt` secs.|
|`flcto` | <span class="hl">Flow count (total): cumulative flow-sensor clicks since power-on (reset on reboot).|
|`pq`   | Pause state (`0`: inactive; `1`: active).|
|`pt`   | Countdown timer for an active pause (seconds).|
|`nq`   | Number of elements in the program queue (zones running or waiting).|
|`otc`  | OpenThings Cloud (OTC) configuration parameters.|
|`otcs` | OTC connection status (`0`: not enabled; `1`: connecting; `2`: disconnected; `3`: connected).|
|`dname`| Device name (included in notification messages to identify the controller).|
|`gpio` | Array of spare/free GPIO pins (usable for GPIO stations).|
|`email`| Email notification settings.|
|`ocs`  | Overcurrent status. `0`: none; `255`: system-wide overcurrent; other: index of the station that triggered overcurrent (station index starts from `1`).|
|`wtrestr`| Weather restriction status (`0`: inactive; `1`: active).|
|`wls`  | Array of current multi-day average watering levels. Length depends on provider (e.g., Apple up to 10 days; others may support fewer).|
|`apdv` | <span class="hl">Active/Actual USB-PD voltage (V); read-only, for DC-powered OS v3.4.</span>|


---

### 3. Change Controller Variables `/cv`

**Usage**: <code>http://os-ip/cv?**pw**=xxx&**rsn**=x&**rrsn**=x&**rbt**=x&**en**=x&**rd**=x&**re**=x&**update**=x&**ap**=x&**rocs**=x</code>

|Parameter |Meaning |
|:----------|:-------|
|`rsn`  |Reset all stations (both running and queued). `1` triggers the reset; `0`: no effect.|
|`rrsn` |Reset all **running** stations (but not queued ones). `1` triggers the reset.|
|`rbt`  |Reboot the controller. `1` triggers the reboot.|
|`en`   |Enable/disable operation. `1`: enable; `0`: disable.|
|`rd`   |Set rain delay (hours). Range: `0–32767`. `0` clears any active rain delay.|
|`re`   |Set the controller in remote extension mode. `1`: enable; `0`: disable.|
|`ap`   |Reset to AP mode for Wi-Fi reconfiguration without erasing settings/programs. Effective on OS 3.x only.|
|`update`|Trigger firmware update (OSPi/Linux only).|
|`rocs` |Clear overcurrent status (ocs). `1`: clears.|

<br>**Examples:**

* `http://os-ip/cv?pw=xxx&rbt=1`: reboot controller
* `http://os-ip/cv?pw=xxx&en=0`: disable operation
* `http://os-ip/cv?pw=xxx&rd=24`: set a 24-hour rain delay

---

### 4. Get Options `/jo`
**Usage**: <code>http://os-ip/jo?**pw**=xxx</code>

<u>Note</u>: options marked **RO** are read-only and not modifiable via the `/co` command

|Variable |Explanation|
|:--------|:----------|
| `fwv`             | Firmware version (e.g., `221` → v2.2.1). **RO**|
| `fwm`             | Firmware minor revision number. **RO**|
| `tz`              | Time zone (`offset_hours*4+48`). Examples: `GMT+0`→`48`; `GMT−4`→`32`; `GMT+9:30`→`86`. The value must be between `0–108`.|
| `dhcp`            | Use DHCP (`1`: yes, `0`: no).|
| `ip{1,2,3,4}`     | Static IP (ignored if `dhcp=1`).|
| `gw{1,2,3,4}`     | Gateway (router) IP (ignored if `dhcp=1`).|
| `dns{1,2,3,4}`    | DNS server IP (ignored if `dhcp=1`).|
| `subn{1,2,3,4}`   | Subnet mask (ignored if `dhcp=1`).|
| `ntp`             | Use NTP sync (`1`: yes, `0`: no).|
| `ntp{1,2,3,4}`    | Custom NTP server IP (ignored if `ntp=0`).|
| `hp{0,1}`         | The lower and upper bytes of HTTP port: `http_port=(hp1<<8)+hp0`.|
| `hwv`             | Hardware version. **RO**|
| `hwt`             | Hardware type (`0xAC`: AC-powered; `0xDC`: DC-powered; `0x1A`: Latch). **RO**|
| `ext`             | Number of 8-station expansion boards (excluding main controller).|
| `sdt`             | Station delay time (seconds). Range `[-600, 600]` (i.e. `[-10, 10]` minutes), in increments / step of `5` seconds.|
| `mas`/`mas2`      | Master station 1 and 2 indices (`0`: none).|
| `mton`/`mton2`    | Master 1 and 2 ON Adjusted time (seconds). Range `[-600, 600]`, step `5`.|
| `mtof`/`mtof2`    | Master 1 and 2 OFF Adjusted time (seconds). Range `[-600, 600]`, step `5`.|
| `sn1t`            | Sensor 1 type. `0`: none, `1`: rain, `2`: flow, `3`: soil, `240`: program switch.|
| `sn1o`            | Sensor 1 option. `0`: normally closed, `1`: normally open (default).|
| `sn1on`/`sn1of`   | Sensor 1 delayed-on / delayed-off (minutes).|
| `sn2t`/`sn2o`     | Sensor 2 type / option (same semantics as Sensor 1).|
| `sn2on`/`sn2of`   | Sensor 2 delayed-on / delayed-off (minutes).|
| `wl`              | Water level (% watering). Range `0–250`.|
| `den`             | Operation enable bit. To change, you must use the `/cv` command.|
| `ipas`            | Ignore password. `1`: ignore; `0`: do not ignore.|
| `devid`           | Device ID.|
| `con`/`lit`/`dim` | LCD contrast/backlight/dimming values.|
| `bst`             | Boost time (milliseconds) for DC-powered & Latch controllers. Range `0–1000`, step size `4`.|
| `uwt`             | Weather adjustment method. `0`: Manual; `1`: Zimmerman; `2`: Auto Rain Delay; `3`: ETo; `4`: Monthly. <u>NOTE</u>: Previously `uwt.bit[7]` flagged California water restriction; that bit is no longer used: instead, water restriction is indicated in the `wto` (weather options) variable.|
| `lg`              | Enable logging (`1`: on, `0`: off).|
| `fpr{0,1}`        | Flow pulse rate (scaled by `100`), calculated as `((fpr1<<8)+fpr0)/100.0`.|
| `re`              | Remote extension mode. To change, you must use the `/cv` command.|
| `dexp`/`mexp`     | Detected / maximum zone expanders (`-1`: cannot auto-detect). **RO**|
| `sar`             | Special-station auto-refresh. When `1`, special (e.g. RF, HTTP) stations will automatically refresh to ensure in sync with the master controller.|
| `fwire`           | Force wired connection (OS 3.x only). `1`: stay wired; `0`: allow Wi-Fi.|
| `ife`             | Notification event enable bits. A bit field:<br>• `b0`: Program scheduled<br>• `b1`: Sensor1 update<br>• `b2`: Flow sensor status update<br>• `b3`: Weather update (e.g. water level change, eip change)<br>• `b4`: Reboot<br>• `b5`: Station finish<br>• `b6`: Sensor2 update<br>• `b7`: Rain delay update<br>|
| `ife2`            | Extended notification bits:<br>• `b0`: Station start<br>• `b1`: Flow alert<br>• `b2`: Current alert.|
| `imin`            | Undercurrent threshold in mA (`/10`). Example: `imin=10`→100 mA.                                                                                                                                   |
| `imax`            | Overcurrent threshold in mA (`/10`). `0`: system default; `255`: disabled. Example: `imax=120`→1200 mA.                                                                                               |
| `tpdv`            | <span class="hl">Target USB-PD voltage (in decivolts) for DC-powered OS v3.4+.</span> Example: `tpdv=78`→7.8 V|


---

### 5. Change Options `/co`

**Usage**: <code>http://os-ip/co?**pw**=xxx&**[opn]**=[opv]&**loc**=x&**wto**=x&**ifkey**=x&**ttt**=x<br>&**otc**=x&**dname**=x&**mqtt**=x&**email**=x</code>

|Parameter |Meaning |
|:----------|:------- |
| `[opn]`   | Option name to modify (see the [options list](#4-get-options-jo) above). **RO** fields cannot be changed. You can include multiple option changes in one call (e.g., `&tz=32&dhcp=1`). |
| `[opv]`   | New value to be assigned to `[opn]`.|
| `loc`     | Location string (URL-encoded). Accepts `"city,state"`, ZIP code, or `"lat,lon"`. When you use the UI/app to set the location, it always converts it to GPS.|
| `wto`     | Weather options as URL-encoded JSON **without** the outer `{}`. Fields depend on the selected method (e.g., Zimmerman has six parameters for the weights and baselines of temp `t`, humidity `h`, and rain `r`.|
| `ifkey`   | IFTTT Webhooks key.|
| `ttt`     | Set device time manually (epoch seconds). Ignored if `ntp=1`|
| `otc`     | OpenThings Cloud (OTC) configuration as JSON **without** the outer `{}`. Example: `otc="en":1,"token":"token","server":"ws.cloud.openthings.io","port":80`|
| `mqtt`    | MQTT configuration as JSON **without** the outer `{}`. Example: `mqtt="en":1,"host":"x","port":1883,"pubt":"opensprinkler","subt":""`|
| `email`   | Email configuration as JSON **without** the outer `{}`. Example: `email="en":1,"host":"x","port":465,"user":"a@b.io","pass":"","recipient":""`|
| `dname`   | Device name.                                                                                                                                              |

<br>**Examples:**

* `os-ip/co?pw=xxx&loc=42.01,-75.22`: change location to GPS coord `42.01,-75.22`
* `os-ip/co?pw=xxx&hp0=144&hp1=31`: change HTTP port to `8080` (`31*256+144=8080`)
* `os-ip/co?pw=xxx&sdt=30`: set station delay time to `30` seconds
* `os-ip/co?pw=xxx&sn1t=1&sn1o=1`: configure sensor1 to rain sensor, normally-open type

---

### 6. Set Device Password `/sp`
**Usage**: <code>http://os-ip/sp?**pw**=xxx&**npw**=xxx&**cpw**=xxx</code>

|Parameter |Meaning |
|:----------|:------ |
| `npw`   | New password (MD5 hash) |
| `cpw`   | Confirmation (MD5 hash) |

<br>**Examples:**

* `os-ip/sp?pw=xxx&npw=e0ff85143dfa717536cbb668cc8f8e8b&cpw=e0ff85143dfa717536cbb668cc8f8e8b`: change password to the MD5 hash of the plaintext password `sprinkler`.
* If either `npw` or `cpw` is omitted, `Data Missing` error is returned. If `npw` and `cpw` do not match, a `Mismatch` error is returned. Refer to the [list of error code](#0-overview).

---

### 7. Get Station Names and Attributes `/jn`

**Usage**: <code>http://os-ip/jn?**pw**=xxx</code>

|Variable |Explanation|
|:- ------|:----------|
| `snames` | Array of station names (length equals number of zones).|
| `maxlen` | Maximum characters allowed per station name.|
| `stn_grp` | Each zone's sequential g

---

## Vollständige Dokumentation

Für die vollständige API-Referenz siehe:
- [docs/docs/2.2.1/221_4_api.md](https://github.com/opensprinklershop/OpenSprinkler-Firmware/blob/master/docs/docs/2.2.1/221_4_api.md)
