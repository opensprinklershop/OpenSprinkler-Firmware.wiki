# Remote-Sensor

Avec le Remote-Sensor, les données de capteur d'un OpenSprinkler distant peuvent être utilisées localement.

---

## Prérequis

- Les deux contrôleurs sur le même réseau
- **Même mot de passe** sur les deux contrôleurs

---

## Créer un Remote-Sensor

**Configuration Analog Sensor → Ajouter un capteur :**

| Champ | Valeur |
|------|------|
| **Type** | Remote opensprinkler |
| **IP** | IP du contrôleur distant |
| **Port** | Port (par défaut : `80`) |
| **ID** | Numéro du capteur sur le contrôleur distant |

---

## Cas d'utilisation

Le contrôleur A (jardin principal) utilise l'humidité du sol du contrôleur B (bâtiment annexe) :

1. Contrôleur B : Créer le capteur en tant que n° 1
2. Contrôleur A : Créer Remote-Sensor avec IP=Contrôleur B, ID=1
3. Contrôleur A : Adapter le programme ou configurer le moniteur

---

## Suite : [[Analog-Sensor-API-FR]] | [[MQTT-Sensor-FR]] | [[Programme-FR]]
