# API des capteurs analogiques

L'**API des capteurs analogiques** étend OpenSprinkler pour prendre en charge les capteurs analogiques et numériques via le **Carte de capteurs analogiques (ASB)** et **Modbus RS485**.

> 📖 [Documentation de l'API des capteurs analogiques (PDF)](https://osshop.b-cdn.net/wp-content/uploads/2025/02/Analog-Sensor-API-Doku.pdf)

---

## Matériel pris en charge

| Matériel | Description |
|----------|-------------|
| **ASB 1.0/1.1** | Jusqu'à 8 entrées analogiques (0–5V) |
| **Adaptateur Truebner RS485** | Jusqu'à 64 capteurs Modbus RS485 |
| **OSPi PCF8591** | 4 entrées analogiques (8bit, I2C) |
| **OSPi ADS1115** | 2×4 entrées (16bit, I2C) |
| **Adaptateur USB RS485** | Pour OSPi, chemin du périphérique dans le fichier `rs485` |

---

## Créer un capteur

**Menu → Configuration des capteurs analogiques → Ajouter un capteur**

---

## Types de capteurs

### Modbus RS485 (Truebner)

| Type | Mesure |
|-----|-----------|
| SMT100 RS485 — moisture mode | Humidité du sol (% VWC) |
| SMT100 RS485 — temperature mode | Température du sol (°C) |
| SMT100 RS485 — permittivity mode | Permittivité |
| TH100 RS485 — humidity mode | Humidité de l'air (%) |
| TH100 RS485 — temperature mode | Température (°C) |

**Champ ID :** Adresse Modbus du capteur

### Carte de capteurs analogiques (ASB)

| Type | Mesure |
|-----|-----------|
| ASB — voltage mode | Tension en volts |
| ASB — 0..3.3V to 0..100% | Tension en % |
| ASB — SMT50 moisture | Humidité du sol |
| ASB — SMT50 temperature | Température du sol |
| ASB — SMT100-analog moisture | Humidité du sol |
| ASB — SMT100-analog temperature | Température du sol |
| ASB — Vegetronix VH400 | Humidité du sol |
| ASB — Vegetronix AquaPlumb | Niveau de remplissage % |
| ASB — user defined sensor | Personnalisé |

**Champ ID :** Numéro de connexion sur ASB (0–7 ; ID=0 = connexion 9)

### Capteurs virtuels

| Type | Description |
|-----|-------------|
| **MQTT** | Valeur du topic MQTT |
| **Remote Sensor** | Capteur d'un autre OpenSprinkler |
| **Weather — temperature/humidity/precipitation/wind** | Données météorologiques |
| **Sensor Group** | Min/Max/Moy/Somme de plusieurs capteurs |
| **FYTA Moisture / Temperature** | Capteurs cloud FYTA |

---

## Définir l'adresse Modbus

1. Débrancher tous les autres capteurs
2. Créer un capteur, entrer l'adresse souhaitée dans le champ **ID**
3. Appuyer sur le bouton **« Définir l'ID Modbus SMT100 »**
4. Étiqueter le capteur (marqueur permanent résistant à l'eau)

---

## Ajustements de programme

**Menu → Paramètres des capteurs → Ajustements de programme**

Ajuster automatiquement la durée d'arrosage en fonction des valeurs des capteurs.  
Exemple : Si l'humidité du sol > 60% → réduire la durée à 0%.

---

## Moniteurs

**Menu → Paramètres des capteurs → Moniteurs**

Démarrer/arrêter automatiquement les programmes selon des seuils.  
Exemple : Démarrer l'arrosage lorsque l'humidité du sol tombe en dessous de 25%.

---

## Documentation complète de l'API

# API des capteurs analogiques

## Vue d'ensemble

L'extension de capteurs analogiques pour le firmware OpenSprinkler offre une prise en charge complète pour l'intégration de divers capteurs dans votre système de contrôle d'irrigation. Cette extension permet des décisions d'irrigation basées sur des données, en fonction des conditions environnementales en temps réel, aidant à optimiser l'utilisation de l'eau et la santé des plantes.

### Fonctionnalités principales

**Prise en charge des capteurs :**
- **Capteurs RS485/Modbus :** Capteurs professionnels comme Truebner SMT100 (modes humidité du sol, température, permittivité) et TH100 (humidité, température)
- **Capteurs analogiques :** Prise en charge des cartes d'extension analogiques (ASB) avec entrées de tension (0-5V, 0-3,3V) et capteurs populaires comme Vegetronix VH400, SMT50, THERM200
- **Capteurs sans fil :** Intégration de capteurs MQTT, BLE et Zigbee
- **Capteurs distants :** Interroger les capteurs d'autres appareils OpenSprinkler sur votre réseau
- **Données météorologiques :** Intégration des données de services météorologiques (température, humidité, précipitations, vent, ETO)
- **Capteurs virtuels :** Créer des groupes de capteurs (min, max, moyenne, somme) pour combiner plusieurs lectures de capteurs
- **Capteurs définis par l'utilisateur :** Configurer des capteurs personnalisés avec des formules de conversion flexibles

**Gestion des données :**
- **Journalisation historique :** Système de journalisation à plusieurs niveaux (quotidien, hebdomadaire, mensuel) avec rétention configurable
- **Export de données :** Exporter les données des capteurs au format JSON ou CSV pour analyse
- **Filtrage et requêtes :** Filtrage avancé par plage de temps, type de capteur, seuils de valeur
- **Nettoyage automatique :** Supprimer automatiquement les valeurs aberrantes et les anciennes données

**Contrôle de l'irrigation :**
- **Ajustements de programme :** Ajuster automatiquement la durée d'arrosage en fonction des lectures des capteurs à l'aide d'une mise à l'échelle linéaire ou numérique
- **Règles de surveillance :** Créer des conditions complexes pour déclencher des programmes (seuils min/max, fenêtres temporelles, opérations logiques)
- **Logique multi-facteurs :** Combiner plusieurs capteurs et moniteurs à l'aide de portes logiques AND/OR/XOR/NOT
- **Fonctionnalités de sécurité :** Limites de durée d'exécution maximale, périodes de refroidissement, exécution basée sur les priorités

**Configuration :**
- **Système d'unités flexible :** Prise en charge de %, V, mV, °C, °F, kPa, cbar et unités personnalisées
- **Outils de calibrage :** Facteurs de décalage et d'échelle pour des mesures précises
- **Sauvegarde et restauration :** Exporter et importer des configurations complètes de capteurs
- **Intégration réseau :** Protocoles de capteurs basés sur RS485, MQTT, HTTP

### Authentification

Tous les points de terminaison de l'API nécessitent une authentification par mot de passe à l'aide du paramètre `pw`. Le mot de passe peut être fourni dans deux formats :

1. **Mot de passe en clair :** `pw=votre_mot_de_passe` (non recommandé pour la production)
2. **Hachage MD5 :** `pw=<passwordhash>` où `<passwordhash>` est le hachage MD5 de votre mot de passe

Pour des raisons de sécurité, tous les exemples de cette documentation utilisent l'espace réservé `<passwordhash>`. Remplacez-le par votre mot de passe réel ou son hachage MD5 lors des appels d'API.

**Exemple :**
```
# Utilisation du mot de passe en clair (développement uniquement)
/sl?pw=monmotdepasse

# Utilisation du hachage MD5 (recommandé)
/sl?pw=a94a8fe5ccb19ba61c4c0873d391e987
```

---

## Mises à jour récentes

### Février 2026

**Support IEEE 802.15.4 unifié (ESP32-C5) :**
- Prise en charge native de ZigBee et Matter fusionnée en un seul binaire de firmware (environnement PlatformIO `esp32-c5`)
- Mode radio sélectionnable au moment de l'exécution via les points de terminaison `/ir` et `/iw` (voir [IEEE802154_API.md](IEEE802154_API.md))
- Mode passerelle ZigBee (`activeMode=2`) : ESP32-C5 comme coordinateur ZigBee avec gestion des appareils (`/zg`)
- Mode client ZigBee (`activeMode=3`) : ESP32-C5 rejoint les réseaux ZigBee existants avec recherche de réseau (`/zj`)
- Nouveaux points de terminaison : `/ir`, `/iw`, `/zj`, `/zs`, `/zg` pour la configuration radio IEEE 802.15.4 et la gestion ZigBee
- Les points de terminaison ZigBee hérités (`/zd`, `/zo`, `/zc`) restent disponibles pour la compatibilité ascendante
- Point de terminaison d'appairage Matter (`/jm`) mis à jour avec le champ `matter_enabled` basé sur le mode d'exécution
- Documentation des capteurs ZigBee mise à jour (modes ZigBee natif et Zigbee2MQTT)

### Janvier 2025

**ID de types de capteurs :**
- Ajout de types de capteurs manquants : Zigbee (95), BLE (96), capteurs FYTA (60-61)
- Correction des ID de types de capteurs ASB (10, 11, 15-18, 30-32, 49)
- Ajout de types de capteurs de diagnostic (10000-10001)
- Mise à jour des types de groupes de capteurs (1000-1003)

**ID d'unités :**
- Ajout de nouveaux types d'unités : km/h (9), Niveau (10), Permittivité/DK (11), Lumen (12), Lux (13)
- Correction du schéma de numérotation des ID d'unités (0-13, 99)

**Types de moniteurs :**
- Correction des ID de types de moniteurs : AND (10), OR (11), XOR (12), NOT (13), TIME (14), REMOTE (100)
- Mise à jour des descriptions de types de moniteurs

**Améliorations supplémentaires :**
- Ajout des détails de configuration des drapeaux RS485 avec documentation au niveau des bits
- Ajout d'exemples d'utilisation de groupes de capteurs et d'explications
- Amélioration des exemples de configuration de capteurs MQTT
- Ajout de la prise en charge des types de données pour les capteurs RS485 (uint16, int16, uint32, int32, float, double)
- Ajout de guides de configuration détaillés pour tous les types de capteurs :
  - Capteurs BLE (ESP32 et OSPI/BlueZ)
  - Capteurs Zigbee (via Zigbee2MQTT)
  - Capteurs cloud FYTA
  - Capteurs OpenSprinkler distants
  - Capteurs de service météorologique
  - Capteurs internes/de diagnostic
- Ajout de la configuration UUID des caractéristiques GATT pour BLE
- Ajout de notes de coexistence RF pour ESP32 BLE/WiFi
- Ajout de détails d'intégration de l'API FYTA
- Ajout de directives d'utilisation des capteurs météorologiques

---

## Table des matières
- [Disponibilité de la plateforme](#disponibilité-de-la-plateforme)
- [Configuration des capteurs](#configuration-des-capteurs)
- [Récupération des données de capteurs](#récupération-des-données-de-capteurs)
- [Journalisation des capteurs](#journalisation-des-capteurs)
- [Ajustements de programme](#ajustements-de-programme)
- [Surveillance](#surveillance)
- [Points de terminaison utilitaires](#points-de-terminaison-utilitaires)

---

## Disponibilité de la plateforme

Tous les points de terminaison et types de capteurs ne sont pas disponibles sur toutes les plates-formes matérielles. Le tableau ci-dessous résume la prise en charge de la plateforme pour chaque groupe de points de terminaison.

### Disponibilité des points de terminaison

| Point de terminaison | Description | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|----------|-------------|:-----:|:--------:|:-------:|:----------:|
| `/si` | Configurer les paramètres de capteur définis par l'utilisateur | ✅ | ✅ | ✅ | ✅ |
| `/sc` | Configurer le capteur | ✅ | ✅ | ✅ | ✅ |
| `/sj` | Obtenir la configuration MQTT/URL | ✅ | ✅ | ✅ | ✅ |
| `/sk` | Définir la configuration MQTT/URL | ✅ | ✅ | ✅ | ✅ |
| `/sa` | Définir l'adresse RS485 | ✅ | ✅ | ✅ | ✅ |
| `/sl` | Lister tous les capteurs | ✅ | ✅ | ✅ | ✅ |
| `/sg` | Obtenir les valeurs des capteurs | ✅ | ✅ | ✅ | ✅ |
| `/sr` | Lire le capteur maintenant | ✅ | ✅ | ✅ | ✅ |
| `/sf` | Obtenir les types de capteurs | ✅ | ✅ | ✅ | ✅ |
| `/so` | Obtenir le journal des capteurs | ✅ | ✅ | ✅ | ✅ |
| `/sn` | Effacer le journal des capteurs | ✅ | ✅ | ✅ | ✅ |
| `/sb` | Configurer l'ajustement | ✅ | ✅ | ✅ | ✅ |
| `/se` | Lister les ajustements | ✅ | ✅ | ✅ | ✅ |
| `/sd` | Calculer l'ajustement | ✅ | ✅ | ✅ | ✅ |
| `/sh` | Obtenir les types d'ajustement | ✅ | ✅ | ✅ | ✅ |
| `/mc` | Configurer le moniteur | ✅ | ✅ | ✅ | ✅ |
| `/ml` | Lister les moniteurs | ✅ | ✅ | ✅ | ✅ |
| `/mt` | Obtenir les types de moniteurs | ✅ | ✅ | ✅ | ✅ |
| `/sx` | Sauvegarde de configuration | ✅ | ✅ | ✅ | ✅ |
| `/du` | Ressources système | ✅ | ✅ | ✅ | ✅ |
| `/ir` | Lecture du mode IEEE 802.15.4 | ❌ | ✅ | ❌ | ❌ |
| `/iw` | Écriture du mode IEEE 802.15.4 | ❌ | ✅ | ❌ | ❌ |
| `/zj` | Rejoindre le réseau ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zs` | Statut ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zg` | Gestion des appareils ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zd` | Appareils ZigBee découverts | ❌ | ✅¹ | ❌ | ❌ |
| `/zo` | Ouvrir le réseau ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/zc` | Effacer les drapeaux ZigBee | ❌ | ✅¹ | ❌ | ❌ |
| `/jm` | Informations d'appairage Matter | ✅² | ✅² | ❌ | ❌ |
| `/bd` | Scan des appareils BLE | ✅ | ❌ | ❌ | ❌ |
| `/bs` | Statut des appareils BLE | ✅ | ❌ | ❌ | ❌ |
| `/bc` | Effacer les appareils BLE | ✅ | ❌ | ❌ | ❌ |

> ¹ Nécessite le flag de compilation `OS_ENABLE_ZIGBEE`  
> ² Nécessite le flag de compilation `ENABLE_MATTER`

### Disponibilité des types de capteurs

| Type de capteur | Description | ESP32 | ESP32-C5 | ESP8266 | OSPi/Linux |
|-------------|-------------|:-----:|:--------:|:-------:|:----------:|
| 1–9 | RS485/Modbus | ✅ | ✅ | ✅ | ✅ |
| 10–49 | ASB (Carte de capteurs analogiques) | ✅ | ✅ | ✅ | ❌ |
| 50–54 | Entrées analogiques OSPI | ❌ | ❌ | ❌ | ✅ |
| 60–61 | Capteurs cloud FYTA | ✅ | ✅ | ✅ | ✅ |
| 90 | Abonnement MQTT | ✅ | ✅ | ✅ | ✅ |
| 95 | ZigBee (natif) | ❌ | ✅ | ❌ | ❌ |
| 95 | ZigBee (via Zigbee2MQTT/MQTT) | ✅ | ✅ | ✅ | ✅ |
| 96 | Capteur BLE | ✅ | ❌ | ❌ | ✅³ |
| 100 | Capteur OS distant | ✅ | ✅ | ✅ | ✅ |
| 101–110 | Service météorologique | ✅ | ✅ | 

---

## Suite : [[fr/Modbus-Sensoren]] | [[fr/FYTA-Sensoren]] | [[fr/MQTT-Sensor]] | [[fr/Remote-Sensor]]
