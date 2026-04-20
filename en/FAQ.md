# Frequently Asked Questions (FAQ)

> Here you will find answers to the most common questions about OpenSprinkler. For technical support, visit the [Support Portal](https://support.openthings.io) or the [Community Forum](https://opensprinkler.com/forums/).

---

## Before you buy

**What is OpenSprinkler?**

OpenSprinkler is an open-source, web-based irrigation controller – a full-featured replacement for traditional sprinkler timers. Advantages:

- **Intuitive user interface**: Operate it through a browser and free apps instead of buttons and switches.
- **Remote access**: Access it from anywhere – at home, at work, or on the go.
- **Smart control**: Uses real-time weather data for automatic irrigation adjustments (stops during rain, adapts to temperature and humidity).
- **Connectivity options**: Wi-Fi and wired Ethernet. Works locally without the cloud, or with optional cloud remote access.
- **Expandable**: Main controller with 8 zones, expandable to up to 72 (OS v3.x) or 200 (OSPi).
- **Advanced features**: MQTT, remote zones, HTTP(S) zones, email notifications, RF stations, flow sensor, two master zones, repeating start times, multilingual support.

---

**Who is OpenSprinkler suitable for?**

For residential and commercial users: gardeners, farmers, golf courses, service professionals, and electronics enthusiasts. The system scales from just a few zones up to large multi-zone / multi-controller installations.

---

**What hardware variants are available?**

| Model | Description |
|--------|-------------|
| **OpenSprinkler 3.x AC** | 24VAC transformer (orange/red), standard solenoid valves and pump relays |
| **OpenSprinkler 3.x DC** | DC adapter (6–24 VDC; v3.4: USB-C), standard 24VAC valves + DC non-latching valves |
| **OpenSprinkler 3.x Latch** | DC adapter, only for latching solenoid valves |
| **OpenSprinkler Pi (OSPi)** | Raspberry Pi based, up to 200 zones, more configuration flexibility |

---

**How do I choose between the AC/DC/Latch models?**

- **Have a pump relay?** → AC model (supports all 24VAC pump relays). DC with a solid-state relay (SSR) is also possible.
- **Latch valves?** → Only the Latch model supports latching solenoids.
- **Otherwise**: choose AC or DC. Both work with standard 24VAC valves. DC is more flexible (grid-independent, solar-ready); AC is the easiest replacement for existing 24VAC wiring.

---

**How many zones are supported?**

The main controller supports **8 zones**; each expander adds **16 zones**. Maximum: **72 zones** on OS 3.x and **200 zones** on OSPi.

---

**I have 12 zones. What do I need?**

One main controller (8 zones) and one expander (16 more) = 24 zones. Note: OpenSprinkler uses software-defined master zones, which means a master zone counts as its own zone (for example 12 zones + master = 13 zones).

---

**How many programs and start times are supported?**

Up to **40 programs**. Each program supports:
- Per-station runtimes (0–18 h, **second-level precision**)
- Weekly, monthly, one-time, or interval schedules
- Up to 4 arbitrary fixed start times, or repeating start times with any number of repetitions

---

**Does the weather feature work outside North America?**

Yes. You can choose from several weather data providers (Apple, OpenMeteo, AccuWeather, Weather Underground, DWD, etc.), most of which are available worldwide.

---

**Does it require a cloud connection?**

No. By default, it only connects to your local Wi-Fi and is **not dependent on the internet**. A cloud connection is optional and required only for remote access.

---

**Are there subscription fees?**

No. OpenSprinkler is a one-time purchase. All features are **free** with no ongoing fees.

---

**What Wi-Fi is supported?**

OS v3.x is compatible with **2.4 GHz Wi-Fi**. **5 GHz is not currently supported**. Make sure your router broadcasts 2.4 GHz (most dual-band routers support both frequencies).

---

**What makes OpenSprinkler different from competitors?**

- Built-in web interface for local control – no forced cloud dependency.
- Advanced features: second-level precision, parallel zone operation, multiple sensors and master zones, pause, flow sensor, email notifications, special zone types (Remote, RF, HTTP(S)).
- Wi-Fi and wired Ethernet.
- Affordable expansion up to 72 zones (or 200 with OSPi).
- Cloud access is optional – the controller works without internet too.
- **Open-source hardware and software**: design files are publicly available.

---

## Hardware & models

**What are the differences between the versions?**

| Feature | OS v3.x AC/DC/Latch | OSPi |
|-------------|---------------------|------|
| Valve compatibility | AC/DC: 24VAC. DC: also DC non-latching. Latch: latching valves only | 24VAC |
| Power source | AC: 24VAC; DC/Latch: DC 6–24V | 24VAC |
| Number of stations | 8 (expandable to 72) | 8 (expandable to 200) |
| Processor | ESP8266 / ESP32-C5 | Raspberry Pi |
| Connectivity | 2.4 GHz Wi-Fi + optional LAN | RPi connectivity |
| Assembly | Fully assembled | RPi supplied by the user |

---

**Which valves are supported?**

- **AC model (including OSPi)**: standard 24VAC solenoid valves, motorized ball valves (24VAC), pump-start relays, radio sensors with 24VAC.
- **DC model**: standard 24VAC solenoid valves, DC non-latching valves, motorized ball valves (DC), DC solid-state relays.
- **Latch model**: only latching solenoid valves (two different-colored wires, for example black and red).

---

**Are motorized ball valves supported?**

Yes. The “2-wire auto-return” and “2-wire 9–24V AC/DC” types are directly compatible. The “3-wire 9–24V AC/DC” type is also compatible, but it needs 2 zones (for open and close).

---

**Are there master/pump stations?**

Yes: **two independent**, software-defined master/pump zones. Any zone can be defined as a master.

---

**Can I insert two wires into one zone terminal?**

Yes, those two zones will then always switch together.

---

**Which sensors are supported?**

OpenSprinkler has two sensor ports, each configurable independently as:
- **Rain sensor** (normally open or normally closed)
- **Flow sensor** (2-wire dry contact; some 3-wire types)
- **Digital soil moisture sensor** (binary signal)
- **Program start switch**

---

**Are analog soil moisture sensors supported?**

Not directly. OpenSprinkler accepts only sensors with a digital (high/low) signal. For analog sensors, use the [analog-digital adapter](https://opensprinkler.com/product/a2dadapter/).

---

**Maximum cable length between controller and valves?**

| Cable cross-section | Maximum length |
|-----------------|---------------|
| 0.5 mm² (20 AWG) | approx. 200 m (700 ft) |
| 0.75 mm² (18 AWG) | approx. 300 m (1000 ft) |
| 1.0 mm² (16 AWG) | approx. 450 m (1500 ft) |

---

**Maximum cable length between main controller and expander board?**

Depends on wire gauge. The included cable is 24 AWG, approx. 38 cm long. Longer connections are possible with adapted wiring (for example Ethernet cable).

---

## Installation & wiring

**I am new to irrigation systems. How do I install it?**

OpenSprinkler replaces an existing controller. DIY installation is easy:
1. Carefully label and remove the wires from the old controller.
2. Mount OpenSprinkler and reconnect the wires.
3. Connect it to the router (Wi-Fi or LAN).
4. Watch the video tutorials on the [support page](https://opensprinkler.com/support/).

For a new installation without existing wiring: each valve has two wires – one goes to COM, one to a zone output.

---

**Is the controller waterproof?**

No. Use a weatherproof enclosure for outdoor installations.

---

**What are the LCD and buttons for?**

The LCD shows time, zone/controller/sensor status. With the buttons, you can display the IP, perform a factory reset, and start programs manually.

---

**How do I retrieve the IP address?**

Press **B1** → the IP address is shown on the LCD.

---

**How do I start a program using the buttons?**

**Hold B3** until “Run a Program” appears, then follow the instructions on the LCD.

---

**What happens during a power failure?**

Programs and settings are stored in non-volatile memory (flash) and remain intact during a power outage.

---

**Can multiple zones run at the same time?**

Yes. Zones in the **Parallel (P)** group can run at the same time as other zones. Internally tested number: up to 8. Recommendation: no more than 4 at once (depends on adapter power and valve current draw).

---

**Can OpenSprinkler switch other devices?**

Yes. The firmware supports GPIO/HTTP(S)/RF stations: switch a GPIO pin, send an HTTP(S) command, or control RF sockets. This makes it possible to control lights, heaters, pumps, and fans. 24VAC relays can also be used.

---

**Is there overcurrent/undercurrent protection?**

Yes. Current firmware supports an adjustable overcurrent limit (stops zones when exceeded) as well as an undercurrent warning. Both help diagnose defective valves and wiring.

---

## Wi-Fi & network

**Do I have built-in Wi-Fi? What about wired Ethernet?**

Yes, OpenSprinkler v3.x includes Wi-Fi (ESP8266). An optional Ethernet module is available. OSPi network options depend on the Raspberry Pi being used.

---

**Do I need a Wi-Fi router?**

Typically, you connect the controller to a router (Wi-Fi or LAN). Without a router, OS v3.x can run in **AP mode** (its own hotspot). Internet-dependent features (such as weather) do not work in pure AP mode.

---

**How do I access OpenSprinkler?**

OpenSprinkler has a built-in web interface that works in any modern browser. Enter the IP address in the browser. Or use the free OpenSprinkler app (iOS, Android, macOS).

For remote access: enable the **OTC (OpenThings Cloud)** token in the settings.

---

**Can OpenSprinkler run offline without internet?**

Yes. After configuration, OpenSprinkler runs all programs offline. The controller has a built-in battery-backed real-time clock. Programs can also be started manually via the buttons.

---

**Are push notifications supported?**

Yes. Current firmware supports notifications via **email**, **MQTT**, and **IFTTT**.

---

**Can multiple OpenSprinklers communicate with each other?**

Yes. The firmware supports “Remote Stations”: one OpenSprinkler acts as the master and sends commands to other controllers.

---

## Programs & watering

**How do I set a static IP?**

Recommended: **DHCP reservation** on the router (IP-to-MAC binding). Alternatively: disable DHCP on the controller and set the static IP + gateway IP manually.

---

**Do zones run simultaneously or sequentially?**

By default, sequentially (all zones in Group A). You can assign zones to different groups (A–D) or the Parallel group (P) to allow simultaneous operation.

---

**What does “% Watering” mean?**

A global scaling factor for all runtimes. At 75%: all runtimes are multiplied by 0.75. This applies only to programs where “Use Weather Adjustment” is enabled.

---

**How do I create a run-once program?**

**Footer Menu → Run-Once Program** (`Alt+R`). Enter runtimes and start it. The program is not saved permanently.

---

**What happens if a program and a manual start run at the same time?**

You can choose: **Append** (after existing zones), **Insert at Front** (immediately, pause others), or **Replace** (immediately, cancel others).

---

## Sensors

**Which sensor combinations are possible?**

Two independent sensor ports (SN1, SN2). Each can be configured independently as: rain sensor, soil moisture sensor, program switch, or flow sensor.

---

**How do I use a flow sensor?**

Connect a 2-wire dry-contact flow sensor to **SN1 + GND**. Enter the sensor's **pulses/volume** value from its data sheet in the options. The firmware will then automatically log the flow amount after each zone run.

---

**Can I use analog sensors?**

Not directly. Use the [analog-digital adapter](https://opensprinkler.com/product/a2dadapter/) to convert an analog signal into a digital ON/OFF signal with an adjustable switching threshold.

For advanced analog sensor support: [[en/Analog-Sensor-API|Analog Sensor API]].

---

## Cloud & remote access

**How do I set up remote access?**

Configure an OTC (OpenThings Cloud) token in the options (Options → Integration → OTC). Enter the token in the OpenSprinkler app instead of the IP address. No port forwarding required.

---

**How do I integrate OpenSprinkler into my smart home system?**

- **MQTT**: Irrigation events are published via MQTT (Options → Integration → MQTT).
- **Home Assistant**: Via MQTT or the official HA integration.
- **OpenHAB**: Via the OpenSprinkler binding (see [[en/OpenHAB|OpenHAB]]).
- **Node-RED**: Via the HTTP API or MQTT.
- **Alexa/Google Home**: Via ESP RainMaker (see [[en/RainMaker|RainMaker]]).
- **IFTTT**: Enter the Webhooks key in the integration options.

Full overview under [[en/Heimautomatisierung|Home Automation]].

---

## Technical

**How do I perform a firmware update?**

- **OS v3.x**: Over-the-air (OTA) update via Wi-Fi or LAN.
- **OSPi**: Network- or script-based updates.

Detailed guide under [[en/Firmware-Update|Firmware Update]].

---

**Does a firmware update erase my settings?**

- **Point-version updates** (for example `2.2.0` → `2.2.1`): automatically trigger a **factory reset**.
- **Build-number updates** (for example `2.2.1(2)` → `2.2.1(4)`): settings are preserved.

> ⚠️ Back up your configuration before every update!

---

**How do I perform a factory reset?**

- **OS v3.x**: Restart the controller; as soon as the OpenSprinkler logo appears, **hold B1** until “Factory Reset?” appears; confirm Yes; **hold B3** until reboot.
- **OSPi**: Delete `done.dat` in the firmware folder and reboot the Pi.

---

**Can I build my own app / Home Assistant integration?**

Yes. The full [OpenSprinkler API documentation](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) is available, as well as an [[en/API-Referenz|API Reference]] page in the wiki.

---

**How can I help with translation?**

OpenSprinkler language localization is community-driven. Open the **About** page in the web UI → find the localization link there.

---

**Where can I find documentation and source code?**

| Resource | Link |
|-----------|------|
| User manual | [[en/Installation|Installation]], [[en/Bedienoberfläche|User Interface]], [[en/Programme|Programs]] |
| API Reference | [[en/API-Referenz|API Reference]] |
| GitHub Repository | [github.com/opensprinklershop/OpenSprinkler-Firmware](https://github.com/opensprinklershop/OpenSprinkler-Firmware) |
| Video Tutorials | [Support Page](https://openthings.freshdesk.com/support/solutions/articles/5000860920) |
| Community Forum | [opensprinkler.com/forums](https://opensprinkler.com/forums/) |

---

## Next

- [[en/Schnellstart|Quick Start]] – Quick initial setup
- [[en/Troubleshooting|Troubleshooting]] – Troubleshooting
- [[en/Installation|Installation]] – Detailed installation guide
