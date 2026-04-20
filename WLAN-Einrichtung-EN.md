# Wi-Fi Setup

## Initial setup via access point

On first startup (or after a factory reset), OpenSprinkler starts in **AP mode**:

1. Wi-Fi **`OS_xxxxxxx`** appears in the network list
2. Connect to this network
3. Open a browser → `192.168.4.1`
4. Enter your home network SSID and password
5. Click **“Connect”**

After a successful connection:
- The controller restarts in station mode
- Display the IP address with button **B1**
- Access it via `http://<ip-address>`

---

## Wired Ethernet

Available as an optional accessory starting with OpenSprinkler v3.2:

1. Connect the ribbon cable of the Ethernet module (polarized)
2. Connect the RJ45 cable
3. Connect the module **before** powering on
4. The controller detects the module automatically

---

## Reset Wi-Fi

1. Press **B3 + B2** at the same time
2. “Reset to AP mode?” appears
3. Confirm with **B3** → set up the new Wi-Fi

---

## Set a static IP

**Recommended:** DHCP reservation on the router (MAC address → fixed IP).

**Alternative:** Disable DHCP in the OpenSprinkler options and enter IP/gateway/DNS manually.

---

## Notes

| Topic | Info |
|-------|------|
| Wi-Fi frequency | **2.4 GHz only** (no 5 GHz) |
| WPA2/WPA3 | Supported |
| Hidden SSID | Supported |

---

## Next: [[Bedienoberfläche-EN|User Interface]] | [[Optionen-EN|Options]] | [[Firmware-Update-EN|Firmware Update]]
