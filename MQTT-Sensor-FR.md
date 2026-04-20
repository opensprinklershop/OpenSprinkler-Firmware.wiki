# Capteur MQTT

Le capteur MQTT lit les valeurs de mesure depuis un broker MQTT et les met à disposition en tant que valeurs de capteur dans OpenSprinkler.

---

## Prérequis

- Connexion MQTT active (**Options → MQTT**)
- Broker MQTT sur le réseau (par ex. Mosquitto)

## Configurer MQTT

**Options → MQTT :**

| Champ | Exemple |
|-------|---------|
| IP du broker | `192.168.0.100` |
| Port | `1883` |
| Nom d'utilisateur/Mot de passe | optionnel |
| Préfixe du topic | `opensprinkler` |

---

## Créer un capteur MQTT

**Configuration capteur analogique → Ajouter un capteur :**

1. **Type :** MQTT subscription
2. **Nom :** Libre choix
3. **MQTT Topic :** par ex. `garden/soil/moisture`
4. **MQTT Filter :** Chemin JSON si payload JSON, par ex. `$.temperature`

---

## Formats de payload

**Valeur numérique directe :**
```
Topic: garden/soil/moisture
Payload: 42.5
```

**JSON avec filtre :**
```
Topic: garden/sensors
Payload: {"temperature": 22.3, "humidity": 65}
Filter: $.temperature
```

---

## Suite : [[Analog-Sensor-API-FR]] | [[Remote-Sensor-FR]] | [[Optionen-FR]]
