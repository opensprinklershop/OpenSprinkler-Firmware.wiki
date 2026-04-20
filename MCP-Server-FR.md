# Serveur MCP — intégration IA pour OpenSprinkler

Le serveur MCP (Model Context Protocol) d’OpenSprinkler permet à des assistants IA comme **GitHub Copilot**, **Claude** et **ChatGPT** d’interroger et de piloter directement votre système d’irrigation.

---

## Deux modes de fonctionnement

### 1. MCP intégré au firmware (ESP32 uniquement)

Le firmware ESP32 contient un endpoint MCP HTTP intégré directement sur l’appareil :

```
POST http://<controller-ip>/mcp
Content-Type: application/json
```

**Avantages :** aucun besoin de Node.js, aucun processus séparé — l’IA communique directement avec le contrôleur via HTTP (transport HTTP streamable, JSON-RPC 2.0).

**Outils disponibles (10) :** `get_all`, `get_controller_variables`, `get_options`, `get_stations`, `get_station_status`, `get_programs`, `get_debug`, `manual_station_run`, `change_controller_variables`, `pause_queue`

### 2. Serveur MCP externe Node.js (toutes plateformes)

Le serveur Node.js situé dans `tools/mcp-server/` fournit l’**API REST complète** (40+ outils) via un transport stdio.

**Avantages :** couverture complète de tous les endpoints API, y compris les capteurs, les programmes, les moniteurs et les ajustements.

---

## Configuration

### Prérequis

- **Node.js** ≥ 18
- Un **contrôleur OpenSprinkler** accessible sur le réseau

### Installation

```bash
cd tools/mcp-server
npm install
npm run build
```

### Configuration dans VS Code (GitHub Copilot)

Ajoutez ceci dans `.vscode/mcp.json` :

```json
{
  "servers": {
    "opensprinkler": {
      "type": "stdio",
      "command": "node",
      "args": ["tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Configuration dans Claude Desktop

Ajoutez ceci dans `~/.config/claude/claude_desktop_config.json` :

```json
{
  "mcpServers": {
    "opensprinkler": {
      "command": "node",
      "args": ["/chemin/complet/vers/tools/mcp-server/dist/index.js"],
      "env": {
        "OS_BASE_URL": "http://<CONTROLLER-IP>",
        "OS_PASSWORD_HASH": "<MD5-HASH>"
      }
    }
  }
}
```

### Calculer le hash du mot de passe

```bash
echo -n "votre_mot_de_passe_admin" | md5sum | awk '{print $1}'
```

---

## Outils disponibles

### Outils de lecture (requêtes)

| Outil | Endpoint | Description |
|------|----------|-------------|
| `get_all` | `/ja` | Toutes les données (variables, options, stations, état, programmes) |
| `get_controller_variables` | `/jc` | Heure de l’appareil, report pluie, débit, file d’attente, MQTT/OTC |
| `get_options` | `/jo` | Version du firmware, fuseau horaire, configuration réseau, capteurs |
| `get_stations` | `/jn` | Noms des stations, opérations maître, indicateurs d’ignorance pluie/capteurs |
| `get_station_status` | `/js` | État marche/arrêt actuel de toutes les stations |
| `get_programs` | `/jp` | Tous les programmes : planifications, durées, indicateurs, noms |
| `get_special_stations` | `/je` | Stations RF, distantes, GPIO, HTTP/HTTPS, OTC |
| `get_log` | `/jl` | Journal d’arrosage (période ou fenêtre d’historique) |
| `get_debug` | `/db` | Infos de build, heap, flash, WiFi RSSI, PSRAM |
| `get_sensors` | `/sl` | Tous les capteurs configurés avec leurs valeurs actuelles |
| `get_sensor_values` | `/sg` | Valeurs des capteurs (filtrage optionnel par numéro de capteur) |
| `get_sensor_log` | `/so` | Données de journal des capteurs (JSON/CSV, période) |
| `get_sensor_types` | `/sf` | Types de capteurs disponibles |
| `list_adjustments` | `/se` | Ajustements de programme basés sur les capteurs |
| `list_monitors` | `/ml` | Moniteurs de capteurs (déclencheurs sur seuil) |
| `get_ieee802154_config` | `/ir` | Configuration du module radio IEEE 802.15.4 (ESP32-C5) |
| `get_zigbee_devices` | `/zg` | Liste des appareils ZigBee (ESP32-C5) |
| `get_zigbee_status` | `/zs` | État radio ZigBee (ESP32-C5) |
| `get_ble_devices` | `/bd` | Scan/liste des appareils BLE (ESP32) |
| `get_rainmaker_status` | `/rk` | État ESP RainMaker (ESP32) |
| `backup_sensor_config` | `/sx` | Exporter la configuration des capteurs / ajustements / moniteurs |
| `get_system_resources` | `/du` | Mémoire système et utilisation du stockage |

### Outils d’écriture / de contrôle

#### Gestion des programmes

| Outil | Endpoint | Description |
|------|----------|-------------|
| `change_program` | `/cp` | Créer ou modifier des programmes d’arrosage |
| `delete_program` | `/dp` | Supprimer un ou plusieurs programmes |
| `move_program_up` | `/up` | Réorganiser un programme dans la liste |
| `manual_program_start` | `/mp` | Démarrer manuellement un programme enregistré |

#### Commande des stations

| Outil | Endpoint | Description |
|------|----------|-------------|
| `manual_station_run` | `/cm` | Ouvrir / fermer manuellement une station |
| `run_once` | `/cr` | Exécuter un programme unique avec ses propres durées |
| `change_station` | `/cs` | Modifier les noms et attributs des stations |

#### Gestion du contrôleur

| Outil | Endpoint | Description |
|------|----------|-------------|
| `change_controller_variables` | `/cv` | Activer / désactiver, report pluie, redémarrage |
| `change_options` | `/co` | Fuseau horaire, réseau, capteurs, stations maître |
| `pause_queue` | `/pq` | Mettre en pause / reprendre la file d’arrosage |

#### Configuration des capteurs

| Outil | Endpoint | Description |
|------|----------|-------------|
| `configure_sensor` | `/sc` | Ajouter / modifier / supprimer des capteurs |
| `read_sensor_now` | `/sr` | Déclencher une lecture immédiate du capteur |
| `configure_adjustment` | `/sb` | Configurer un ajustement de programme basé sur un capteur |
| `configure_monitor` | `/mc` | Configurer un moniteur de seuil de capteur |

#### Système

| Outil | Endpoint | Description |
|------|----------|-------------|
| `set_password` | `/sp` | Modifier le mot de passe de l’appareil |
| `change_script_urls` | `/cu` | Modifier les URL des scripts UI / météo |
| `delete_log` | `/dl` | Supprimer les données de journal |

---

## Création de programmes assistée par IA

Un assistant IA peut créer des programmes d’arrosage complets à partir de demandes formulées en langage naturel.

### Comment cela fonctionne

1. L’IA appelle `get_stations` → apprend les noms des stations et leur nombre
2. L’IA appelle `get_options` → apprend le fuseau horaire, les réglages lever/coucher du soleil
3. L’IA appelle `get_programs` → voit les programmes existants (évite les conflits)
4. L’IA appelle `change_program` avec `pid=-1` → crée un nouveau programme

### Encodage des programmes

L’outil `change_program` utilise ce format :

```
v=[flag, days0, days1, [start0,start1,start2,start3], [dauer0,dauer1,...]]
```

#### Bits du flag

| Bit | Signification |
|-----|---------------|
| 0 | Activé (1=oui) |
| 1 | Utiliser l’ajustement météo (1=oui) |
| 2-3 | Restriction : 0=aucune, 1=jours impairs, 2=jours pairs |
| 4-5 | Type de planification : 0=hebdomadaire, 1=unique, 2=mensuel, 3=intervalle |
| 6 | Type d’heure de démarrage : 0=répétitif, 1=heures fixes |
| 7 | Activer la plage de dates |

#### Encodage des jours

- **Hebdomadaire :** days0 = masque de bits des jours de semaine (Bit0=lun., Bit1=mar., … Bit6=dim.)
- **Intervalle :** days0 = reste, days1 = intervalle en jours
- **Mensuel :** days0 = jour du mois (1–31, 32=dernier jour)

#### Heure de démarrage

- Minutes depuis minuit (0–1439)
- Lever du soleil : bit14 défini, bit12=signe, bits 0–11=décalage
- Coucher du soleil : bit13 défini, bit12=signe, bits 0–11=décalage

### Exemple

L’utilisateur dit : *« Arrose la pelouse (station 0) et les massifs de fleurs (station 1) chaque matin à 6 h, pendant 15 et 20 minutes, du lundi au vendredi, avec ajustement météo »*

```json
{
  "pid": -1,
  "name": "Arrosage du matin",
  "v": "[67,31,0,[360,-1,-1,-1],[900,1200,0,0,0,0,0,0]]"
}
```

- `flag=67` (activé + météo + heures fixes)
- `days0=31` (lun.–ven.)
- `start0=360` (6:00)
- `dauer0=900` (15 min), `dauer1=1200` (20 min)

---

## Ajustements de programme basés sur les capteurs

Adapter automatiquement la durée d’arrosage en fonction de valeurs de capteurs en temps réel.

### Types d’ajustement

| Type | Nom | Comportement |
|-----|------|--------------|
| 1 | LINEAR | Interpolation linéaire : capteur min→max est converti en facteur1→facteur2 |
| 2 | DIGITAL_MIN | Si capteur ≤ min : facteur1, sinon : facteur2 |
| 3 | DIGITAL_MAX | Si capteur ≥ max : facteur2, sinon : facteur1 |
| 4 | DIGITAL_MINMAX | Si capteur ≤ min OU ≥ max : facteur1, sinon : facteur2 |

### Formule linéaire (type 1)

Les valeurs de facteur sont des multiplicateurs d’arrosage (1.0 = 100 %, 0.5 = 50 %, 2.0 = 200 %).

Si facteur1 > facteur2 (décroissant) : `Résultat = (max - capteur) / (max - min) × (facteur1 - facteur2) + facteur2`

Si facteur1 < facteur2 (croissant) : `Résultat = (capteur - min) / (max - min) × (facteur2 - facteur1) + facteur1`

### Exemple : moins d’arrosage quand le sol est plus humide

```json
{
  "nr": 1,
  "type": 1,
  "sensor": 1,
  "prog": 0,
  "min": 10,
  "max": 90,
  "factor1": 2.0,
  "factor2": 0.0,
  "name": "Ajustement humidité"
}
```

À 10 % d’humidité → 200 % d’arrosage. À 50 % → 100 %. À 90 % → 0 % (ignoré).

### Exemple : plus d’arrosage à température plus élevée

```json
{
  "nr": 2,
  "type": 1,
  "sensor": 2,
  "prog": 0,
  "min": 15,
  "max": 40,
  "factor1": 0.5,
  "factor2": 1.5,
  "name": "Ajustement température"
}
```

À 15 °C → 50 % d’arrosage. À 27,5 °C → 100 %. À 40 °C → 150 %.

### Exemple : arrêt en cas de pluie (numérique)

```json
{
  "nr": 3,
  "type": 2,
  "sensor": 3,
  "prog": 0,
  "min": 5,
  "factor1": 0,
  "factor2": 1,
  "name": "Arrêt pluie"
}
```

Pluie ≤ 5 mm → arrêter l’arrosage (facteur 0). Pluie > 5 mm → fonctionnement normal.

---

## Système de moniteurs

Les moniteurs surveillent les valeurs des capteurs et déclenchent ou bloquent des programmes selon des conditions.

### Types de moniteurs

| Type | Nom | Description |
|-----|------|-------------|
| 1 | MIN | Déclencher si capteur ≤ seuil |
| 2 | MAX | Déclencher si capteur ≥ seuil |
| 3 | SENSOR12 | Lire un capteur numérique pluie / sol |
| 4 | SET_SENSOR12 | Définir un capteur numérique OS |
| 10 | AND | ET logique entre jusqu’à 4 moniteurs |
| 11 | OR | OU logique entre jusqu’à 4 moniteurs |
| 12 | XOR | XOR logique entre jusqu’à 4 moniteurs |
| 13 | NOT | NON logique d’un moniteur |
| 14 | TIME | Fenêtre horaire (jour de semaine + plage horaire) |
| 100 | REMOTE | Moniteur sur un autre OpenSprinkler |

### Paramètres MIN/MAX (types 1, 2)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `value1` | double | Seuil |
| `value2` | double | Valeur secondaire (hystérésis) |

### Paramètres des portes logiques (types 10, 11, 12)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `monitor1`–`monitor4` | uint16 | ID des moniteurs (jusqu’à 4) |
| `invers1`–`invers4` | 0/1 | Inverser la logique pour chaque entrée |

### Paramètres TIME (type 14)

| Paramètre | Type | Description |
|-----------|------|-------------|
| `from` | uint16 | Heure de début au format HHMM (par ex. 0630 = 6:30) |
| `to` | uint16 | Heure de fin au format HHMM (par ex. 1800 = 18:00) |
| `wdays` | uint8 | Masque de bits des jours de semaine (Bit0=lun. … Bit6=dim.) |

### Exemple : arroser seulement s’il fait sec ET le matin

```
Monitor A (MIN):  sensor=Humidité, value1=30 → déclenche si <30 %
Monitor B (TIME): from=0600, to=1000, wdays=127 → 6–10 h chaque jour
Monitor C (AND):  monitor1=A, monitor2=B → programme uniquement si les deux conditions sont remplies
```

### Exemple : protection contre le gel / la chaleur

```json
{
  "nr": 10,
  "type": 4,
  "sensor": 2,
  "prog": 0,
  "min": 3,
  "max": 35,
  "factor1": 0,
  "factor2": 1,
  "name": "Protection gel-chaleur"
}
```

En dessous de 3 °C ou au-dessus de 35 °C → arrêt de l’arrosage. Sinon → fonctionnement normal.

---

## Ressources MCP

Le serveur MCP fournit deux ressources dynamiques que les assistants IA peuvent lire pour obtenir du contexte :

| Ressource | URI | Contenu |
|-----------|-----|---------|
| `api-overview` | `opensprinkler://api-overview` | Référence API complète : encodage des programmes, types de capteurs, ajustements, moniteurs |
| `controller-summary` | `opensprinkler://controller-summary` | Données en direct : firmware, stations, programmes, état, Wi‑Fi |

Ces ressources donnent à l’IA toute la documentation nécessaire pour comprendre le système et créer des programmes, configurer des capteurs ainsi que paramétrer correctement les ajustements et moniteurs.

---

## Vue d’ensemble des types de capteurs

| ID | Nom | Description |
|----|-----|-------------|
| 1–5 | SMT100/TH100 | Capteurs RS485 Truebner (humidité, température, permittivité) |
| 9 | MODBUS_RTU | Capteur Modbus RTU générique |
| 10–11 | ANALOG_EXT | Carte d’extension analogique (tension / pourcentage) |
| 15–18 | SMT50/SMT100 | Capteurs analogiques d’humidité du sol et de température |
| 30–32 | Vegetronix | VH400, THERM200, Aquaplumb |
| 49 | USERDEF | Personnalisé (formule propre) |
| 50–54 | OSPI | Capteurs analogiques OSPi + température interne |
| 60–61 | FYTA | Capteurs cloud FYTA (humidité, température) |
| 90 | MQTT | Abonné MQTT |
| 95 | ZIGBEE | Capteur ZigBee (ESP32-C5) |
| 96 | BLE | Capteur Bluetooth Low Energy (ESP32) |
| 100 | REMOTE | Capteur OpenSprinkler distant |
| 101–110 | WEATHER | Service météo (temp., humidité, précipitations, vent, ETO, rayonnement) |
| 1000–1003 | GROUP | Groupes de capteurs (min, max, moyenne, somme) |
| 10000–10001 | DIAG | Diagnostic (mémoire libre, espace disque libre) |
