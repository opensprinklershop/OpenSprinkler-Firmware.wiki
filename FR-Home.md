# Firmware OpenSprinkler — Wiki

![OpenSprinkler](https://opensprinkler.com/wp-content/uploads/2012/06/os-logo.png)

## 🌍 Sprache / Language

| Sprache | Startseite |
|---------|------------|
| Deutsch | [[DE-Bedienoberfläche#bedienoberfläche|Deutsch]] |
| English | [[EN-Bedienoberfläche#user-interface|English]] |
| Français | [[FR-Bedienoberfläche#interface-utilisateur|Français]] |
| Italiano | [[IT-Bedienoberfläche#interfaccia-utente|Italiano]] |

**Accès direct :** [[FR-Bedienoberfläche#interface-utilisateur|Interface utilisateur]]

Bienvenue sur le wiki officiel du projet **OpenSprinkler Firmware** par [OpenSprinklerShop](https://opensprinklershop.de).

OpenSprinkler est un contrôleur d’irrigation open source, basé sur le web, conçu comme un véritable remplacement des programmateurs d’arrosage traditionnels. L’appareil offre une interface web intuitive, l’accès à distance, des ajustements d’arrosage basés sur la météo ainsi que de nombreuses possibilités d’intégration dans les systèmes de domotique.

---

## 📚 Vue d’ensemble du wiki

### Prise en main

| Page | Description |
|------|-------------|
| [[FR-So-funktionierts|Comment ça fonctionne]] | Vue d’ensemble : cas d’usage, prérequis et configuration pas à pas |
| [[FR-Schnellstart]] | Brancher l’appareil, configurer le Wi‑Fi et le mettre en service (15 minutes) |
| [[FR-Installation]] | Installation matérielle détaillée : câblage, extensions, module Ethernet |
| [[FR-WLAN-Einrichtung]] | Configurer le Wi‑Fi, raccorder le module Ethernet, définir une IP statique |
| [[FR-Firmware-Update]] | Mise à jour OTA du firmware pour toutes les variantes matérielles |

### Utilisation

| Page | Description |
|------|-------------|
| [[FR-Bedienoberfläche]] | Vue d’ensemble de l’interface web, de l’écran LCD et des boutons |
| [[FR-Programme]] | Créer des programmes d’arrosage, des planifications et des corrections météo |
| [[FR-Optionen]] | Vue détaillée de tous les paramètres du contrôleur |
| [[FR-Benachrichtigungs-Ereignisse|Événements de notification]] | Les 17 événements de notification configurables (MQTT, e-mail, IFTTT) |

### Capteurs & extensions

| Page | Description |
|------|-------------|
| [[FR-Analog-Sensor-API]] | Capteurs analogiques, carte ASB, Modbus RS485 – documentation API complète |
| [[FR-Modbus-Sensoren]] | Truebner SMT100, Aquaflex, TH100 et autres capteurs d’humidité du sol Modbus |
| [[FR-Truebner-FAQ|FAQ capteurs Truebner]] | Dépannage des capteurs Truebner : câbles, tension, interfaces |
| [[FR-FYTA-Sensoren]] | Configurer et intégrer les capteurs de plantes FYTA Cloud |
| [[FR-MQTT-Sensor]] | Configurer un capteur MQTT et recevoir des données |
| [[FR-Remote-Sensor]] | Intégrer des capteurs OpenSprinkler distants et des états de relais |

### Intégration & API

| Page | Description |
|------|-------------|
| [[FR-API-Referenz]] | Documentation complète de l’API REST pour vos propres intégrations |
| [[FR-MCP-Server]] | Intégration IA (GitHub Copilot, Claude) via le Model Context Protocol |
| [[FR-RainMaker]] | Intégration ESP RainMaker / Alexa / Google Home |
| [[FR-Heimautomatisierung]] | Vue d’ensemble de toutes les intégrations domotiques (MQTT, HA, Node-RED, IFTTT) |
| [[FR-OpenHAB]] | Configurer le binding OpenHAB pour OpenSprinkler |

### Référence

| Page | Description |
|------|-------------|
| [[FR-Plattform-Verfügbarkeit|Disponibilité par plateforme]] | Fonctions disponibles selon le matériel (ESP32-C5, ESP8266, OSPi) |

### Aide & référence

| Page | Description |
|------|-------------|
| [[FR-FAQ]] | Questions fréquentes – avant l’achat, installation, exploitation |
| [[FR-Troubleshooting]] | Diagnostic des erreurs et solutions pas à pas |
| [[FR-CHANGELOG]] | Historique des versions du firmware |

---

## Variantes matérielles

| Modèle | Description | Image |
|--------|-------------|-------|
| **OpenSprinkler v3.4** | Version la plus récente avec USB-C (modèle DC), boîtier compact (125×79×25 mm) | ![v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg) |
| **OpenSprinkler v3.0–3.3** | Version éprouvée, 140×56×33 mm, connecteur barrel jack | ![v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg) |
| **OpenSprinkler Pi (OSPi)** | Basé sur Raspberry Pi, extensible jusqu’à 200 zones | ![OSPi](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg) |

### Modèles d’alimentation (v3.x)

| Modèle | Alimentation | Types de vannes | Particularité |
|--------|--------------|-----------------|---------------|
| **AC** | Transformateur 24VAC (orange/rouge) | Électrovannes 24VAC standard, relais de pompe | Remplacement le plus simple si vous disposez déjà d’un câblage 24VAC |
| **DC** | 6–24VDC (barrel jack / USB-C) | 24VAC + vannes DC (non bistables) | Flexible, indépendant du secteur, compatible solaire |
| **Latch** | 6–24VDC (barrel jack) | Uniquement vannes bistables (polarisées) | Pour solénoïdes bistables à très faible courant de maintien |

---

## Caractéristiques techniques (aperçu)

| Caractéristique | OpenSprinkler v3.x | OpenSprinkler Pi (OSPi) |
|----------------|--------------------|-------------------------|
| Nombre de zones | 8 (extensible à 72) | 8 (extensible à 200) |
| Connectivité | Wi‑Fi 2,4 GHz + LAN en option | Raspberry Pi (Wi‑Fi/LAN) |
| Entrées capteurs | 2 × SN (pluie, sol, débit, interrupteur) | 2 × SN |
| LCD/Boutons | OLED 128×64, 3 boutons | OLED 128×64, 3 boutons |
| Mise à jour du firmware | Over-the-Air (OTA) | Script/réseau |
| Consommation | 0,5–0,9 W | 0,5 W + RPi |
| Dimensions v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Liens utiles

| Lien | Description |
|------|-------------|
| [opensprinklershop.de](https://opensprinklershop.de) | Boutique officielle pour l’Allemagne/l’Europe |
| [opensprinkler.com](https://opensprinkler.com) | Site du fabricant |
| [Dépôt GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware) | Code source du firmware |
| [Portail d’assistance](https://support.openthings.io) | Assistance officielle |
| [Forum communautaire](https://opensprinkler.com/forums/) | Forum des utilisateurs |
| [Documentation API](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) | Référence API REST (anglais) |
| [Tutoriels vidéo](https://openthings.freshdesk.com/support/solutions/articles/5000860920) | Vidéos d’introduction |
