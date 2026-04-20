# Truebner Sensors – FAQ & Troubleshooting

> Truebner sensors are known for outstanding quality and are generally very reliable. If a sensor still does not work as expected, that does not necessarily mean it is defective.

---

## Common causes of malfunctions

In almost all previous cases, the following causes were responsible:

- **Damaged cable** – the cable was damaged during installation or garden work, or there is corrosion on the contacts.  
  👉 Tip for cable repair/extension: [Truebner cable extension guide](https://www.truebner.de/de/anleitung_kabelverlaengerung.php) *(please slide the heat-shrink tubing on before soldering!)*
- **Wrong interface variant** – analog sensors cannot be read digitally, and vice versa.
- **Wrong software** – the readout software processes the measurement data incorrectly.
- **Wrong parameters during data transmission** – for RS485 sensors, the device address and transmission parameters must be set correctly.
- **Wrong connection** – the wiring does not match the specifications.
- **Wrong voltage** – analog sensors require at least 2 V more than the signal voltage (for 0–10 V, at least 12 V). RS485 sensors require at least 5 V. DC only, no AC!

---

## 1. Check voltage and cable problems

### a) Cable ends (all types)

**Corrosion:** Check the cable ends for damage or corrosion. If the ends were in water, the copper starts to corrode (the copper turns black), which leads to increased resistance. Cut the cable ends back step by step until clean copper is visible again. Route the cable in a protective hose or conduit. Use [waterproof connectors](https://opensprinklershop.de/product/scotchlok-3m-314-wasserdichter-kabelverbinder/).

### b) Check the interface variant

Hold the sensor's green measuring surface up to the light. You will then see the marking **SMT100 XYZ**, where XYZ corresponds to the interface variant. *Modbus* and *ASCII/Text* are both RS485.

### c) Analog sensors (SMT50 and all analog versions of SMT100, Aquaflex, and HT100)

1. Check the wiring and power supply – a **DC power source** must be used.
2. Use a **multimeter** to measure the voltage between Brown (+V) and White (GND) – the voltage must match the **supply voltage**.
3. Then measure Green–White (temperature) and Yellow–White (soil moisture). You must be able to measure a voltage below the supply voltage here. If necessary, place the sensor in a glass of water so the soil moisture can be measured.
4. If no voltage can be measured, the cable is probably damaged.
5. In all other cases: continue with section 2.

### d) Digital sensors (SMT100 RS485 Modbus / TBus / ASCII, LV, TTL, SDI)

1. Check the wiring and power supply – a **DC power source** must be used.
2. Use a **multimeter** to measure the voltage between Brown (+V) and White (GND) – this must match the **supply voltage**.
3. **RS-485:** If you have a USB RS-485 adapter, download the [Truebner Modbus software](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip) and try reading the data with it. If that works perfectly, the sensor is okay.
4. Otherwise: record the **raw values** from your existing software.
5. The raw measurement values must be converted. Read on the [Truebner support page](https://www.truebner.de/de/smt100.php) how the **calculation** must be performed. Aquaflex and HT100 are calculated in the same way as the SMT100.
6. If the measured values do not match or the sensor no longer responds at all, continue with section 2.

---

## 2. Preparation for Truebner support

Before sending in the sensor, some **verification data** is required:

1. Did you follow the **instructions** above?
2. Take **photos** of your installation and the device connection.
3. Are you using **splitters/distributors**? If yes, which ones and how are they connected?
4. For **adapters/controllers** (the devices the sensors are connected to), note the name and type.
5. Record the measured **voltage values**.
6. Has it worked before, or is this a new **configuration**?
7. If values are incorrect: explain which value is wrong and what you would expect instead.

📧 Send this information to: **support@opensprinklershop.de**

---

## Further links

- [Truebner SMT100 product page & documentation](https://www.truebner.de/de/smt100.php)
- [Modbus Tool (download)](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip)
- [Cable extension guide](https://www.truebner.de/de/anleitung_kabelverlaengerung.php)
- [Truebner sensors in the shop](https://opensprinklershop.de)
- [[EN-Modbus-Sensoren|Configure Modbus sensors in OpenSprinkler]]
