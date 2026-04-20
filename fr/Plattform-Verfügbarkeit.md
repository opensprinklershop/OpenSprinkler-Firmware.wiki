# Disponibilité des plateformes

Cette page donne un aperçu des fonctionnalités OpenSprinkler disponibles sur chaque plateforme matérielle.

---

## Plateformes

| Abréviation | Plateforme | MCU | Environnement de build | Description |
|:------------|:-----------|:----|:-----------------------|:------------|
| **ESP32-C5 Zigbee** | ESP32-C5 | RISC-V | `esp32-c5-zigbee` | Dernière carte de mise à niveau avec WiFi 6, Zigbee, BLE, RainMaker |
| **ESP32-C5 Matter** | ESP32-C5 | RISC-V | `esp32-c5-matter` | Comme ci-dessus, mais avec Matter au lieu de Zigbee |
| **ESP8266** | ESP8266 | Xtensa LX106 | `os3x_esp8266` | OpenSprinkler v3.0–3.3 (D1 Mini) |
| **OSPi** | Linux (Raspberry Pi) | ARM | `linux` | OpenSprinkler Pi, basé sur RPi |

---

## Fonctionnalités principales

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|
| **Contrôle d'irrigation** (Zones, Programmes, Calendriers) | ✅ | ✅ | ✅ | ✅ |
| **Interface Web** (HTTP) | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** (chiffrement TLS) | ✅ | ✅ | ❌ | ❌ |
| **Let's Encrypt / ACME** (certificats automatiques) | ✅ | ✅ | ❌ | ❌ |
| **Accès distant OTC** (OpenThings Cloud) | ✅ | ✅ | ✅ | ✅ |
| **Écran OLED** (128×64, I2C) | ✅ | ✅ | ✅ | ✅ |
| **Commande 3 boutons** | ✅ | ✅ | ✅ | ✅ |
| **Journalisation** (Flash/Système de fichiers) | ✅ | ✅ | ✅ | ✅ |
| **Serveur MCP** (intégré, `/mcp`) | ✅ | ✅ | ✅ | ✅ |
| **Zones maximales** | 72 | 72 | 72 | 200 |

---

## Connectivité

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|
| **WLAN 2,4 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ✅ WiFi 4 | ✅ (via RPi) |
| **WLAN 5 GHz** | ✅ WiFi 6 | ✅ WiFi 6 | ❌ | ✅ (via RPi) |
| **Ethernet** (W5500) | ✅ | ✅ | ✅ | ✅ (via RPi) |
| **Bluetooth Low Energy (BLE)** | ✅ | ✅ | ❌ | ✅ (via Bluetooth RPi) |
| **Zigbee** (IEEE 802.15.4) | ✅ | ❌ | ❌ | ❌ |
| **Mode AP** (Point d'accès pour configuration) | ✅ | ✅ | ✅ | ❌ |
| **PSRAM** | ✅ (8 MB) | ✅ (8 MB) | ❌ | — (RAM système) |

---

## Intégration domotique

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|
| **MQTT** (PubSubClient / Mosquitto) | ✅ | ✅ | ✅ | ✅ |
| **Notifications e-mail** | ✅ | ✅ | ✅ | ✅ |
| **IFTTT** (Webhooks) | ✅ | ✅ | ✅ | ✅ |
| **InfluxDB** | ✅ | ✅ | ✅ | ✅ |
| **Matter** (Apple Home, Google Home natif) | ❌ | ✅ | ❌ | ❌ |
| **ESP RainMaker** (Alexa, Google Home) | ✅ | ✅ | ❌ | ❌ |
| **Appareils Zigbee** (Capteurs, Actionneurs) | ✅ ¹ | ❌ | ❌ | ❌ |
| **Événements de notification** (17 événements) | ✅ | ✅ | ✅ | ✅ |

> ¹ Les capteurs Zigbee nécessitent une **connexion Ethernet**, car WiFi et Zigbee partagent la même bande 2,4 GHz.

---

## Capteurs

| Type de capteur | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:----------------|:---:|:---:|:---:|:---:|
| **Capteur pluie/humidité sol** (SN1/SN2, binaire) | ✅ | ✅ | ✅ | ✅ |
| **Capteur de débit** (SN1) | ✅ | ✅ | ✅ | ✅ |
| **Interrupteur de programme** (SN1/SN2) | ✅ | ✅ | ✅ | ✅ |
| **Capteurs RS485/Modbus** (Truebner SMT100, TH100 etc.) | ✅ | ✅ | ✅ | ✅ |
| **ASB Analog Extension Board** (ADS1115, x8 canaux) | ✅ | ✅ | ✅ | ❌ ² |
| **Entrées analogiques OSPi** (PCF8591 / ADS1115) | ❌ | ❌ | ❌ | ✅ |
| **Capteurs cloud FYTA** | ✅ | ✅ | ✅ | ✅ |
| **Capteurs MQTT** (valeurs externes abonnées) | ✅ | ✅ | ✅ | ✅ |
| **Capteurs distants** (d'un autre OpenSprinkler) | ✅ | ✅ | ✅ | ✅ |
| **Capteurs BLE** (Bluetooth Low Energy) | ✅ | ✅ | ❌ | ✅ |
| **Capteurs Zigbee** | ✅ ¹ | ❌ | ❌ | ❌ |
| **Capteurs service météo** (Température, Humidité, Précipitations) | ✅ | ✅ | ✅ | ✅ |
| **Température interne** (Température de puce) | ✅ | ✅ | ❌ | ✅ |
| **Capteur personnalisé** (User Defined, ASB) | ✅ | ✅ | ✅ | ❌ ² |
| **Groupes de capteurs & Moniteurs** | ✅ | ✅ | ✅ | ✅ |

> ² OSPi a ses propres entrées analogiques via PCF8591/ADS1115. La carte ASB est conçue pour les contrôleurs basés ESP.

---

## Météo & Ajustement d'irrigation

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|
| **%-Irrigation** (manuel) | ✅ | ✅ | ✅ | ✅ |
| **Méthode Zimmerman** | ✅ | ✅ | ✅ | ✅ |
| **ETo (Évapotranspiration)** | ✅ | ✅ | ✅ | ✅ |
| **Moyenne sur plusieurs jours** (Programmes à intervalles) | ✅ | ✅ | ✅ | ✅ |
| **Restrictions météo** (Pluie, Température, Règle CA) | ✅ | ✅ | ✅ | ✅ |
| **Fournisseurs de données météo** (Apple, OpenMeteo, AccuWeather, WU, DWD) | ✅ | ✅ | ✅ | ✅ |

---

## Alimentation & Matériel

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 < v3.4 | ESP8266 v3.4 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|:---:|
| **Fonctionnement CA** (24VAC) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Fonctionnement CC** (6–24VDC) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Fonctionnement Latch** (Vannes Latch) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **USB-C Power Delivery (PD/PPS/AVS)** | ❌ | ❌ | ❌ | ✅ | ❌ |
| **Mesure de courant** (Sous/Surintensité) | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Émetteur RF** (433/315 MHz) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Cartes d'extension** (Expander) | ✅ (jusqu'à 72) | ✅ (jusqu'à 72) | ✅ (jusqu'à 72) | ✅ (jusqu'à 72) | ✅ (jusqu'à 200) |

---

## Stations virtuelles (Types de zones)

| Type de zone | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:-------------|:---:|:---:|:---:|:---:|
| **Standard** (sortie physique) | ✅ | ✅ | ✅ | ✅ |
| **RF** (prises radiocommandées 433/315 MHz) | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (IP)** | ✅ | ✅ | ✅ | ✅ |
| **Remote Station (OTC)** | ✅ | ✅ | ✅ | ✅ |
| **GPIO** | ✅ | ✅ | ✅ | ✅ |
| **HTTP** | ✅ | ✅ | ✅ | ✅ |
| **HTTPS** | ✅ | ✅ | ❌ | ❌ |

---

## Mise à jour du firmware

| Fonctionnalité | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:---------------|:---:|:---:|:---:|:---:|
| **Mise à jour OTA** (via interface Web) | ✅ | ✅ | ✅ | ❌ ³ |
| **Mise à jour OTA** (manuelle, téléchargement fichier) | ✅ | ✅ | ✅ | ❌ ³ |
| **Partitions OTA duales** (Protection rollback) | ✅ | ✅ | ❌ | — |
| **Mise à jour par script** (SSH/Shell) | ❌ | ❌ | ❌ | ✅ |

> ³ Les mises à jour OSPi se font via la ligne de commande (`build.sh` / Git Pull) au lieu de l'interface Web.

---

## Système de build & Développement

| Propriété | ESP32-C5 Zigbee | ESP32-C5 Matter | ESP8266 | OSPi |
|:----------|:---:|:---:|:---:|:---:|
| **Système de build** | PlatformIO | PlatformIO | PlatformIO | PlatformIO / `build.sh` |
| **Framework** | Arduino (ESP-IDF) | Arduino (ESP-IDF) | Arduino | Natif (g++) |
| **Taille Flash** | 8 MB | 8 MB | 4 MB | — (carte SD) |
| **LTO** (Link-Time Optimization) | ✅ | ✅ | ❌ | ❌ |
| **Mode Debug** (`ENABLE_DEBUG`) | ✅ | ✅ | ✅ | ✅ |
| **Build Docker** | ❌ | ❌ | ❌ | ✅ |

---

## Légende

| Symbole | Signification |
|:-------:|:--------------|
| ✅ | Disponible et pris en charge |
| ❌ | Non disponible sur cette plateforme |
| — | Non applicable (architecture de plateforme différente) |

---

## Remarques

- **ESP32-C5 Zigbee vs. Matter :** Un seul des deux protocoles peut être actif à la fois, car les deux utilisent la même radio IEEE 802.15.4. Lors de l'installation du firmware, la variante souhaitée doit être choisie.
- **BLE sur OSPi :** Utilise la pile Bluetooth du Raspberry Pi (`libbluetooth`), pas la pile BLE ESP32.
- **MQTT sur OSPi :** Utilise la bibliothèque native `libmosquitto` au lieu de PubSubClient (Arduino).
- **InfluxDB sur OSPi :** Utilise l'implémentation C++ (`influxdb-cpp`) au lieu de la bibliothèque Arduino.
- **Coexistence Zigbee + WiFi :** Sur l'ESP32-C5, WiFi et Zigbee partagent le module radio 2,4 GHz. Pour les capteurs Zigbee, une **connexion Ethernet** est donc nécessaire. Pendant les scans BLE, la PTI (Packet Traffic Information) Zigbee est réduite pour diminuer les interférences.
- **PSRAM :** Seuls les contrôleurs basés ESP32-C5 disposent de PSRAM externe (8 MB), utilisé pour des tampons plus grands (pages Web, OTF, DB Zigbee).

---

## Suite

- [[fr/Optionen]] – Tous les paramètres du contrôleur en détail
- [[fr/Installation]] – Matériel et câblage
- [[fr/ESP32-Upgrade|Mise à niveau ESP32]] – Mise à niveau vers ESP32-C5
- [[fr/Benachrichtigungs-Ereignisse|Événements de notification]] – Tous les 17 événements de notification
- [[fr/API-Referenz]] – Documentation API REST

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
