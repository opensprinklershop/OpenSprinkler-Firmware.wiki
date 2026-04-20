# Domotique – vue d’ensemble des intégrations

> OpenSprinkler peut être intégré à différents systèmes de domotique. Cette page donne une vue d’ensemble de tous les types d’intégration pris en charge.

---

## Vue d’ensemble des possibilités d’intégration

| Intégration | Méthode | Complexité | Description |
|-------------|---------|------------|-------------|
| **MQTT** | Intégré | Simple | Prise en charge MQTT native pour les événements et les commandes |
| **Home Assistant** | MQTT ou intégration HA | Simple | Prise en charge officielle de l’intégration HA |
| **OpenHAB** | Binding | Moyenne | Binding OpenHAB 1.x + alternative moderne |
| **Node-RED** | API HTTP / MQTT | Simple | Outil d’automatisation flexible basé sur des flux |
| **IFTTT** | Webhooks | Simple | Automatisation web simple |
| **Alexa / Google Home** | ESP RainMaker | Moyenne | Commande vocale via Amazon/Google |
| **API REST** | HTTP | Pour développeurs | API complète pour vos propres intégrations |

---

## Intégration MQTT

OpenSprinkler prend en charge **MQTT nativement**. Le contrôleur peut publier les événements d’arrosage vers un broker MQTT et recevoir des commandes de contrôle via MQTT.

### Configurer MQTT

1. **Modifier les options** (`Alt+O`) → **Intégration** → **MQTT**.
2. Saisissez les paramètres suivants :

| Paramètre | Description | Exemple |
|-----------|-------------|---------|
| **Hôte du broker** | IP ou nom d’hôte du broker MQTT | `192.168.1.10` |
| **Port du broker** | Port MQTT | `1883` |
| **Nom d’utilisateur** | Authentification MQTT (optionnelle) | `mqttuser` |
| **Mot de passe** | Mot de passe MQTT (optionnel) | `secret` |
| **Client-ID** | ID unique du contrôleur | `opensprinkler_01` |

3. Choisissez les **événements de notification** : quels événements doivent être publiés ?
   - Démarrage / arrêt de programme
   - Zones marche / arrêt
   - Report pluie
   - Changement d’état des capteurs
   - Débit

### Topics MQTT

OpenSprinkler publie sur les topics suivants (préfixe par défaut : `opensprinkler/`) :

| Topic | Contenu | Direction |
|-------|---------|-----------|
| `opensprinkler/availability` | `online` / `offline` | Publication |
| `opensprinkler/station/N` | `1` (marche) / `0` (arrêt) pour la zone N | Publication |
| `opensprinkler/sensor/1` | État du capteur 1 | Publication |
| `opensprinkler/raindelay` | Report pluie actif/inactif | Publication |
| `opensprinkler/flowrate` | Débit (si capteur de débit) | Publication |

> **Remarque** : les topics exacts dépendent de la version du firmware. Détails dans [[API-Referenz-FR]].

---

## Intégration Home Assistant (HA)

### Méthode 1 : intégration HA officielle (recommandée)

OpenSprinkler est pris en charge nativement par Home Assistant :

1. Dans Home Assistant : **Paramètres → Appareils & services → Ajouter une intégration**.
2. Recherchez et sélectionnez « OpenSprinkler ».
3. Saisissez l’adresse IP et le mot de passe du contrôleur.
4. Toutes les zones, tous les programmes et tous les capteurs apparaissent automatiquement comme entités HA.

L’intégration officielle permet :
- d’allumer / éteindre manuellement les zones
- de démarrer des programmes
- de définir un report pluie
- de surveiller l’état des capteurs
- de créer des automatisations

### Méthode 2 : intégration MQTT

Si l’intégration native n’est pas disponible ou si vous souhaitez plus de flexibilité :

```yaml
# configuration.yaml (exemple)
switch:
  - platform: mqtt
    name: "Irrigation zone 1"
    state_topic: "opensprinkler/station/0"
    command_topic: "opensprinkler/station/0/set"
    payload_on: "1"
    payload_off: "0"

sensor:
  - platform: mqtt
    name: "Capteur de pluie"
    state_topic: "opensprinkler/sensor/1"
    value_template: "{{ value }}"
```

### Exemple d’automatisation

```yaml
# Arrêter automatiquement l’irrigation en cas de pluie
automation:
  - alias: "Arrêter l'irrigation en cas de pluie"
    trigger:
      platform: state
      entity_id: sensor.opensprinkler_rain_sensor
      to: "1"
    action:
      service: opensprinkler.stop_all_stations
```

---

## Intégration Node-RED

Node-RED est un outil visuel de programmation par flux, idéal pour piloter OpenSprinkler.

### Via l’API HTTP

```json
// Exemple de flux : activer la zone 1 pendant 5 minutes
[
    {
        "id": "start-zone",
        "type": "http request",
        "method": "GET",
        "url": "http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300",
        "name": "Démarrer zone 1 (5 min)"
    }
]
```

**Paramètres API** :
- `pw` : hash MD5 du mot de passe
- `sid` : ID de la zone (base 0)
- `en` : `1` = allumer, `0` = éteindre
- `t` : durée d’exécution en secondes

### Via MQTT

Les nœuds MQTT de Node-RED peuvent s’abonner et publier directement sur les topics OpenSprinkler. C’est la méthode la plus flexible pour les automatisations complexes.

### Exemple : planning d’arrosage avec vérification météo

```
[Inject: Tous les jours à 7 h] 
  → [HTTP: Interroger l’API météo]
  → [Function: Vérifier la pluie]
  → [Si pas de pluie : API HTTP démarrer la zone]
  → [Delay 10 min]
  → [API HTTP arrêter la zone]
  → [MQTT: Publier l’état]
```

---

## Intégration OpenHAB

Guide complet dans [[OpenHAB-FR]].

**Résumé rapide** :
- **OpenHAB 1.x** : binding legacy avec configuration `openhab.cfg`
- **OpenHAB 2.x+** : binding moderne installable via l’interface OpenHAB
- Prise en charge du mode GPIO (OSPi direct) et du mode HTTP (via API REST)

---

## Intégration IFTTT

OpenSprinkler prend en charge les **Webhooks IFTTT** pour des automatisations web simples.

### Configuration

1. **Modifier les options → Intégration → IFTTT** → saisir la clé API Webhooks.
2. Créer un applet IFTTT avec le déclencheur « Webhooks → Receive a web request ».
3. Choisir un nom d’événement correspondant à celui d’OpenSprinkler.

### Exemples d’utilisation

- Envoyer une notification d’arrosage sur smartphone
- Journaliser le démarrage d’un arrosage (par ex. dans Google Sheets)
- Si de la pluie est annoncée → désactiver l’arrosage

---

## Alexa & Google Home (via ESP RainMaker)

OpenSprinkler prend en charge **ESP RainMaker** pour l’intégration avec Amazon Alexa et Google Home.

Guide complet dans [[RainMaker-FR]].

**Démarrage rapide** :
1. Configurez **Optionen-FR → Intégration → RainMaker**.
2. Installez l’application ESP RainMaker et associez le contrôleur.
3. Activez la compétence RainMaker dans l’application Alexa ou Google Home.
4. Des commandes vocales comme « Alexa, démarre la zone 1 » sont alors possibles.

---

## API REST pour vos propres intégrations

OpenSprinkler propose une API REST complète pour les développeurs :

```bash
# Récupérer toutes les données
GET http://192.168.1.122/ja?pw=HASH

# Démarrer la zone 1 pendant 5 minutes
GET http://192.168.1.122/cm?pw=HASH&sid=0&en=1&t=300

# Arrêter toutes les zones
GET http://192.168.1.122/cv?pw=HASH&rsn=1

# Démarrer le programme 1
GET http://192.168.1.122/mp?pw=HASH&pid=0&uwt=0
```

Documentation API complète dans [[API-Referenz-FR]].

---

## Serveur MCP pour l’intégration IA

OpenSprinkler prend en charge le **Model Context Protocol (MCP)** pour l’intégration avec des assistants IA comme GitHub Copilot et Claude.

Guide complet dans [[MCP-Server-FR]].

---

## Conseils et bonnes pratiques

| Conseil | Description |
|--------|-------------|
| **MQTT pour le temps réel** | MQTT est idéal pour les événements temps réel et les mises à jour d’état rapides. |
| **API HTTP pour les commandes** | Pour les commandes directes (démarrer/arrêter une zone), l’API HTTP est souvent plus simple. |
| **Sécurité** | Pour l’accès à distance, utilisez toujours HTTPS ou un tunnel sécurisé (VPN/OTC). |
| **Hash du mot de passe** | L’API utilise le hash MD5 du mot de passe – ne stockez jamais le mot de passe en clair dans des scripts. |
| **Réservation DHCP** | Attribuez une IP fixe au contrôleur via une réservation DHCP afin que les intégrations ne cassent pas lors d’un changement d’IP. |

---

## Suite

- [[OpenHAB-FR]] – Configuration détaillée du binding OpenHAB
- [[RainMaker-FR]] – Alexa/Google Home via ESP RainMaker
- [[MCP-Server-FR]] – Intégration IA (GitHub Copilot, Claude)
- [[API-Referenz-FR]] – Documentation complète de l’API REST
- [[MQTT-Sensor-FR]] – Configurer des capteurs MQTT
