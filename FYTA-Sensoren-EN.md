# Set Up FYTA Plant Sensors

FYTA sensors allow you to integrate soil moisture and temperature directly from the FYTA cloud service into OpenSprinkler. The measured values can then be used for automatic irrigation adjustments or monitors.

---

## Requirements

- **FYTA account** with at least one registered plant and an assigned FYTA sensor
- OpenSprinkler ESP32 or OSPi (ESP8266 is supported, but only via HTTP)
- Active Wi-Fi/network connection on the controller

---

## Step 1: Store FYTA Credentials

The connection to the FYTA cloud requires either an **API token** (recommended) or your FYTA login credentials (email + password).

### API Token (recommended)

1. Open [https://web.fyta.de/api-token](https://web.fyta.de/api-token) in your browser.
2. Sign in with your FYTA account.
3. Copy the displayed token.

### Enter It in OpenSprinkler

1. Open the OpenSprinkler web interface.
2. Navigate to **Settings → Sensor Settings**.
3. Expand the **"FYTA Setup"** section.
4. Click **"Setup FYTA credentials"**.

![FYTA Credentials Dialog](assets/fyta-credentials.png)

In the dialog:

| Field | Description |
|------|-------------|
| **API Token** | Paste your token from web.fyta.de here *(recommended)* |
| **Email** | Alternative: your FYTA login email |
| **Password** | Alternative: your FYTA password |

> **Note:** If an API token is entered, email and password are ignored. Leave email and password empty when using a token.

5. Click **"Submit"** — the credentials are saved.

---

## Step 2: Create a FYTA Sensor

1. Go to **Settings → Sensor Settings → New Sensor**.
2. Select one of these types:
   - **"FYTA Moisture"** – for soil moisture (unit: %)
   - **"FYTA Temperature"** – for soil temperature (unit: °C or °F depending on the FYTA account setting)
3. Click the **"Select FYTA plant and sensor"** button.

OpenSprinkler now connects to the FYTA cloud and loads your plant list.

---

## Step 3: Select a Plant

After clicking **"Select FYTA plant and sensor"**, a list of all plants in your FYTA account appears, including preview image, nickname, and scientific name.

> Only plants that have a FYTA sensor assigned are shown.

1. Click the desired plant.
2. The **name** and **plant ID** are entered automatically in the sensor form.
3. Adjust the sensor name if needed.
4. Click **Save**.

---

## Measured Values and Polling Interval

| Parameter | Value |
|-----------|------|
| Soil moisture | 0–100 % |
| Temperature | °C or °F (according to the FYTA account setting) |
| Query source | FYTA Cloud API (HTTPS) |
| Polling interval | Configurable in the sensor dialog (recommended: 15–60 minutes) |

The data is **not** retrieved directly from the sensor, but from the FYTA cloud. The interval should therefore not be set too short, so the FYTA API limit is not exceeded.

---

## Integrate the Sensor into Irrigation Programs

Once a FYTA sensor has been created, it can be used in two kinds of automations:

### Program Adjustments
Automatically adjusts the irrigation duration to the current measured value.

→ **Settings → Sensor Settings → Program Adjustments**

Example: reduce irrigation when soil moisture is high.

### Monitors
Starts or stops a program when a threshold is exceeded or undershot.

→ **Settings → Sensor Settings → Monitors**

Example: start irrigation when soil moisture drops below 30%.

---

## Multiple FYTA Sensors

You can create a separate sensor entry for each plant / sensor type:

- Plant A → FYTA Moisture (ID: 12345)
- Plant A → FYTA Temperature (ID: 12345)
- Plant B → FYTA Moisture (ID: 67890)

All sensors share the same credentials (token/login) from the FYTA settings.

---

## Troubleshooting

| Problem | Cause / Solution |
|---------|-----------------|
| Plant list empty | No FYTA credentials stored or token expired → repeat step 1 |
| No measured value | Plant has no active FYTA sensor → check in the FYTA app |
| Temperature sensor shows incorrect °C/°F | Taken automatically from the FYTA account setting → change it in the FYTA app under account settings |
| Connection error | Check the controller's network connection; is the FYTA API reachable at [web.fyta.de](https://web.fyta.de)? |
| ESP8266: No HTTPS connection | ESP8266 uses HTTP instead of HTTPS – platform security limitation |

---

## Platform Availability

| Platform | Supported | Protocol |
|-----------|-------------|-----------|
| ESP32 | ✅ | HTTPS |
| ESP8266 | ✅ | HTTP (no TLS) |
| OSPi (Linux) | ✅ | HTTPS |
