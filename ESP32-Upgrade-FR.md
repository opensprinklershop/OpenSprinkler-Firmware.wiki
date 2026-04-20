# Carte de mise à niveau ESP32

La **carte de mise à niveau ESP32-C5** d’OpenSprinklerShop permet de remplacer le module processeur ESP8266 d’origine d’un **OpenSprinkler 3.2 ou 3.3** par un puissant module ESP32-C5 — transformant ainsi le contrôleur d’irrigation éprouvé en une plateforme de commande moderne et connectée.

> ⚠️ **Compatibilité :** la carte de mise à niveau s’adapte **uniquement** aux **OpenSprinkler v3.2 et v3.3**. Elle n’est **pas** compatible avec l’OpenSprinkler v3.4 (déjà équipé en usine d’un matériel plus puissant).

[![Comparatif ESP32 vs ESP8266](https://osshop.b-cdn.net/wp-content/uploads/2026/03/IMG_20260315_185538-600x800.avif)](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
*Comparaison : ESP8266 (en bas) et carte de mise à niveau ESP32-C5 (en haut, installée)*

---

## Pourquoi faire une mise à niveau ?

L’**ESP8266** d’origine dans l’OpenSprinkler 3.x est éprouvé et fiable — mais il atteint ses limites face aux exigences modernes :

| Caractéristique | ESP8266 (origine) | ESP32-C5 (mise à niveau) |
|---------|-------------------|-------------------|
| Wi-Fi | 2,4 GHz (WiFi 4) | 2,4 + 5 GHz (**WiFi 6**) |
| Bluetooth | ❌ | ✅ BLE (lecture des capteurs) |
| ZigBee | ❌ | ✅ Hub + client |
| Matter | ❌ | ✅ expérimental |
| Alexa / Google Home | limité | ✅ via ESP RainMaker |
| Mémoire Flash | 4 MB | **16 MB** (+12 MB) |
| Intégration IA (MCP) | ❌ | ✅ intégrée |
| Pérennité | limitée | ✅ élevée |

> La carte de mise à niveau ESP32 est **100 % compatible API** — toutes les applications, tous les programmes et toutes les configurations existants fonctionnent après l’échange exactement comme avant.

---

## Fonctionnalités en détail

### 🌐 WiFi 6 (2,4 + 5 GHz)

Le module ESP32-C5 prend en charge le **WiFi 6** sur les deux bandes de fréquence. La connexion Wi-Fi devient ainsi plus stable et pérenne, en particulier dans les environnements avec de nombreux appareils connectés.

### 📡 ZigBee

Deux modes de fonctionnement :

- **Mode hub ZigBee** : OpenSprinkler devient coordinateur ZigBee et peut gérer directement des capteurs et appareils ZigBee. Requiert une **connexion Ethernet** (module W5500), car la radio WiFi est utilisée pour ZigBee.
- **Mode client ZigBee** : OpenSprinkler se connecte comme appareil à un réseau ZigBee existant (par ex. hub ZigBee Home Assistant). Le WiFi reste alors disponible.

### 🔵 Bluetooth BLE

Les capteurs BLE (par ex. capteurs d’humidité du sol, tags de température) peuvent être lus directement — sans passerelle supplémentaire.

### 🏠 Matter (expérimental)

Matter permet l’intégration directe dans **Apple Home**, **Google Home**, **Amazon Alexa** et d’autres plateformes domotiques compatibles Matter. Toutes les zones et données de capteurs peuvent être pilotées et lues via l’interface Matter.

> ⚠️ Comme ZigBee et Matter reposent tous deux sur **IEEE 802.15.4**, **une seule technologie à la fois** peut être active. Matter peut aussi être complètement désactivé.

### 🗣️ ESP RainMaker (Alexa & Google Home)

Avec **ESP RainMaker**, OpenSprinkler se connecte nativement à Amazon Alexa et Google Home — sans cloud tiers ni détour via IFTTT.

Plus d’informations : [[RainMaker-FR]]

### 🤖 Intégration IA (MCP)

L’**endpoint MCP** intégré (`/mcp`) permet un pilotage direct par des assistants IA comme GitHub Copilot ou Claude.

Plus d’informations : [[MCP-Server-FR]]

---

## Installation

### Prérequis

- OpenSprinkler **v3.2** ou **v3.3** (avec ESP8266)
- Petit tournevis cruciforme
- Environnement de travail antistatique recommandé

### Étape par étape

1. **Sauvegarder la configuration** : Menu → Exporter la configuration (créer une sauvegarde JSON !)
2. **Éteindre le contrôleur** et couper l’alimentation
3. Ouvrir le contrôleur (vis du couvercle du boîtier)
4. **Retirer délicatement le module ESP8266** de son support (tirer uniformément et à plat)
5. **Insérer la carte de mise à niveau ESP32-C5** dans le support — veiller à la bonne orientation (repère/encoche)
6. Refermer le boîtier et rebrancher l’alimentation
7. Le contrôleur démarre automatiquement en **mode AP** (un nouveau réseau Wi-Fi `OS_xxxxxx` apparaît)
8. Configurer le Wi-Fi : ouvrir `192.168.4.1` dans le navigateur → saisir SSID + mot de passe
9. Restaurer la configuration : Menu → Importer la configuration

### Choisir le firmware

Après l’installation, vous pouvez choisir la variante de firmware adaptée :

| Variante de firmware | Description |
|------------------|-------------|
| `firmware_zigbee.bin` | ZigBee (hub ou client) + BLE |
| `firmware_matter.bin` | Matter (expérimental) + BLE |

Mise à jour du firmware : [[Firmware-Update-FR]]

---

## Comparaison : mise à niveau ESP32 vs OSPi

| | Mise à niveau ESP32 | OSPi (Raspberry Pi) |
|-|--------------|-------------------|
| Format | Compact (directement dans l’OpenSprinkler) | Système RPi séparé |
| Consommation électrique | Très faible | Plus élevée (système Linux) |
| Smart home | RainMaker, Matter, ZigBee | Via add-ons (OpenHAB, HASS) |
| Maintenance | Aucune maintenance Linux | Mises à jour Linux nécessaires |
| Zones | Jusqu’à 72 | Jusqu’à 200 |
| Installation | Simple (plug & play) | Plus technique |

> 💡 **Recommandation :** si vous cherchez une solution compacte, économe en énergie, avec des fonctions domotiques modernes et sans administrer un Raspberry Pi, la carte de mise à niveau ESP32 est idéale.

---

## Produit & sources d’approvisionnement

- 🛒 [Carte ESP32 pour OpenSprinkler 3.3 — Upgrade](https://opensprinklershop.de/product/esp32-board-fuer-opensprinkler-3-3-upgrade/)
- 📝 [Article de blog sur la carte d’upgrade](https://opensprinklershop.de/2026/04/06/upgrade-board/)

---

## Suite : [[Installation-FR]] | [[Firmware-Update-FR]] | [[RainMaker-FR]] | [[MCP-Server-FR]]
