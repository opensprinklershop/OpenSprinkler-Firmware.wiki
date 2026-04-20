# Journal des modifications

Toutes les modifications notables sont documentées ici, regroupées par version.

---

## 2.4.0 (Build 186) — 2026-03-15

### Binaires du firmware
- `firmware_zigbee.bin` — variante ESP32-C5 ZigBee + BLE
- `firmware_matter.bin` — variante ESP32-C5 Matter + BLE
- `firmware_esp8266.bin` — ESP8266 (OS 3.x)

---

### Nouvelles fonctionnalités

#### Protocole Matter (CHIP)
- Prise en charge complète du protocole Matter ajoutée pour l’ESP32-C5.
- Contrôle de la fenêtre de commissioning et affichage du QR code implémentés.
- Les informations d’appairage Matter sont fournies via l’API JSON.

#### Mode passerelle ZigBee
- Nouvelle API pour configurer la radio IEEE 802.15.4 : bascule à chaud entre les modes Matter et ZigBee.
- Mode passerelle ZigBee pour ESP32-C5 : joindre, gérer et interroger des appareils.
- Persistance de la configuration dans LittleFS au format JSON.
- Nouveaux endpoints : lecture/écriture du mode radio, jonction au réseau ZigBee, gestion des appareils en mode passerelle.

#### Mode client ZigBee — points de données locaux
- OpenSprinkler publie ses propres données de capteurs, zones, programmes et état du capteur de pluie vers un coordinateur ZigBee.
- Endpoints ZCL pour la température, l’humidité, le débit, les capteurs analogiques, les zones, les programmes et les capteurs de pluie.
- Synchronisation périodique des valeurs des capteurs et des états des zones avec le coordinateur ZigBee.

#### Mises à jour OTA du firmware en ligne
- Gestion des mises à jour en ligne dans `online_update.cpp` / `online_update.h`.
- Vérification du manifeste : détection automatique des versions de firmware disponibles.
- Nouveaux endpoints pour interroger l’état de mise à jour, démarrer une mise à jour et récupérer les données de sauvegarde.

#### Serveur MCP
- Serveur MCP OpenSprinkler implémenté sous `tools/mcp-server/`.
- Expose l’ensemble de l’API REST OpenSprinkler sous forme d’outils MCP pour les assistants IA (par ex. GitHub Copilot).
- Outils pris en charge : `get_all`, `get_debug`, `get_sensors`, `get_zigbee_devices`, `get_ble_devices`, `get_system_resources`, `get_station_status`, `get_options` et d’autres.

---

### Coexistence BLE & ZigBee

#### Gestionnaire de coexistence radio
- Nouveau module `radio_coex.h` / `radio_arbiter` pour la coexistence WiFi/ZigBee/BLE sur ESP32-C5.
- Arbitre radio avec contrôle priorisé : le trafic Web est prioritaire, tout en permettant des scans BLE périodiques en parallèle.
- ZigBee fonctionne avec une priorité plus basse pendant les scans BLE (`sensor_zigbee_pause` / `sensor_zigbee_resume`).
- Initialisation anticipée de BLE et ZigBee dans `sensors.cpp` afin d’assurer une allocation correcte des ressources.

#### Enrichissement des informations sur les appareils ZigBee
- Les informations fabricant et modèle sont reprises à partir des données de capteurs enregistrées dans `ZigbeeDeviceInfo`.
- Basic Cluster (ZCL) : `ManufacturerName` et `ModelIdentifier` sont interrogés et persistés pour les appareils ZigBee.
- Implémentation de recherches Vendor API pour les fabricants de capteurs ZigBee connus.
- Ajout d’indices de profil pour les appareils Tuya.

#### Améliorations BLE
- `BLEDeviceInfo` étendu avec les champs du service d’informations de l’appareil (DIS) (fabricant, modèle).
- Indicateur `adv_data_pending_push` pour gérer les envois de données d’advertising.
- Accès thread-safe à `discovered_ble_devices` via mutex dans `sensor_ble.cpp`.
- Initialisation de l’état de batterie à `UINT32_MAX` pour les valeurs pas encore mesurées.

---

### Capteurs & API capteurs

#### Améliorations
- Nouveaux tests Scratch pour ADS1115 et SC16IS752 afin d’améliorer la détection fiable des capteurs.
- Fonction `detect_asb_board` mise à jour avec de nouvelles méthodes de détection pour ADS1115.
- Logique de détection I2C adaptée pour ADS1115 afin d’éviter les faux négatifs sur ESP8266.
- Refonte du mapping des unit IDs des capteurs ; ajout de la nouvelle unité « litre » ; augmentation du nombre maximal de noms d’unités de capteur.
- Amélioration du gestionnaire interne des données capteurs : le drapeau `data_ok` est désormais aussi défini lorsque les données restent inchangées.

#### Protocole Tuya
- Implémentation du protocole ZigBee spécifique à Tuya : les rapports DP sont traités et mappés vers des attributs standard.
- Logique de passerelle améliorée pour les inscriptions d’appareils et les requêtes Basic Cluster.

#### MQTT Deferred Push & coordination
- Les messages MQTT sont mis en file d’attente en cas de panne réseau puis envoyés une fois la connexion rétablie.
- Le démarrage MQTT est ignoré pendant le mode ZigBee Join ou un verrou ZigBee afin d’éviter les interférences.
- Logique de rapport des capteurs ZigBee améliorée avec gestion du boost et prise en compte du mode Join.

---

### API Web / serveur HTTP

#### Nouvel endpoint : consommation d’eau mensuelle (`/jw`)
- Renvoie les données mensuelles de consommation d’eau, y compris le taux d’impulsion et les enregistrements de débit actuels.
- `server_json_matter` et `server_zigbee_status` incluent désormais l’état des capteurs pour SN1/SN2 ainsi que les données météo.

#### Appairage Matter
- Sortie JSON des informations d’appairage Matter (QR code et code d’appairage manuel) disponible via l’API.

---

### Optimisations mémoire ESP32-C5

#### PSRAM
- Utilitaires d’analyse PSRAM introduits (`psram_debug.cpp`, `analyze_psram.py`).
- Le tableau d’animation de l’UI et le ticker de redémarrage utilisent `EXT_RAM_BSS_ATTR` pour une meilleure gestion mémoire.

#### TLS 1.3
- TLS 1.3 activé ; anciens protocoles (TLS 1.2, DTLS) désactivés.
- Accélération matérielle configurée pour AES, SHA, ECC et MPI.
- Seules les courbes ECC et les algorithmes cryptographiques nécessaires à TLS 1.3 sont conservés.

#### Fallback logiciel AES
- `aes_sw_fallback.cpp` : wrapper de repli logiciel AES pour les situations de faible RAM interne.
- Les allocateurs mémoire mbedTLS personnalisés utilisent la SPIRAM lorsque la RAM interne est épuisée.
- Script de pré-build `pre_build_sdkconfig.py` pour optimiser automatiquement la sdkconfig.

---

### Corrections de bugs

| Domaine | Description |
|---|---|
| Réseau | Machine d’état WiFi : suppression d’une condition STA impossible dans la branche du mode AP ; cela empêchait la logique correcte de reconnexion (IP `0.0.0.0` après une coupure de connexion). |
| Capteurs | Suppression de l’ancienne logique de chargement binaire des capteurs ; les fichiers de capteurs corrompus sont renommés au chargement au lieu de provoquer un crash. |
| ESP8266 | Ajout des définitions de broches ESP8266 dans `defines.cpp` / `defines.h`. |
| Zigbee | Les types de capteurs non pris en charge sont désormais correctement gérés au chargement ; les données JSON brutes sont conservées. |
| Build | Correction des commandes d’upload et des configurations dans `platformio.ini`. |

---

### Limitations connues
- Les variantes ZigBee et Matter ne peuvent pas être actives simultanément sur ESP32-C5 ; le mode radio doit être changé via l’API.
- Les mises à jour en ligne nécessitent une connexion Internet active et un manifeste de mise à jour accessible.

---

## Versions antérieures

Pour les journaux des versions plus anciennes (2.3.x et antérieures), voir [`archive.md`](archive.md) ou la [page GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases).
