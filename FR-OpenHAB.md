# Intégration OpenHAB

> OpenSprinkler peut être intégré dans OpenHAB 1.3.0 et versions ultérieures via le **OpenHAB OpenSprinkler Binding**. Ce binding prend en charge deux modes de fonctionnement : **mode GPIO** (accès GPIO direct Raspberry Pi) et **mode HTTP** (API REST via réseau).

---

## Aperçu

| Propriété | Détails |
|-----------|---------|
| Nom du binding | OpenSprinkler Binding |
| Versions prises en charge | OpenHAB 1.3.0 et ultérieur |
| Modes OpenSprinkler | GPIO (direct via RPi) et HTTP (via API REST) |
| OpenHAB 2.x/3.x/4.x | Binding séparé disponible (recommandé pour versions récentes) |

---

## Prérequis

- OpenHAB 1.3.0+ (pour binding legacy) ou OpenHAB 2.x+ (pour nouveau binding)
- Contrôleur OpenSprinkler accessible sur le même réseau
- Adresse IP de l'appareil et hash MD5 du mot de passe de l'appareil

### Calculer le hash MD5 du mot de passe

L'API REST OpenSprinkler nécessite le **hash MD5** du mot de passe de l'appareil (par défaut : `opendoor`) :

```bash
# Terminal Linux / macOS
echo -n "opendoor" | md5sum | awk '{print $1}'
# Résultat : de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Ou avec md5 :
echo -n "VotreMotDePasse" | md5
```

---

## OpenHAB 1.x Binding – Configuration

### 1. Installer le binding

Copiez le fichier JAR du binding dans le dossier `addons` de votre installation OpenHAB :

```
/opt/openhab/addons/org.openhab.binding.opensprinkler-*.jar
```

### 2. Configurer openhab.cfg

Ajoutez les lignes suivantes à votre fichier `openhab.cfg` :

```properties
# Configuration OpenSprinkler Binding
# Mode : http pour accès réseau (recommandé), gpio pour accès GPIO direct (OSPi uniquement)
opensprinkler:mode=http

# Adresse IP du contrôleur OpenSprinkler
opensprinkler:httpUrl=http://192.168.1.122

# Hash MD5 du mot de passe de l'appareil (mot de passe par défaut : opendoor)
opensprinkler:password=de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Intervalle de rafraîchissement en millisecondes (par défaut : 60000 = 1 minute)
opensprinkler:refreshInterval=60000
```

> **Remarque** : En mode GPIO (`opensprinkler:mode=gpio`), le serveur OpenHAB est installé directement sur le Raspberry Pi avec OpenSprinkler Pi (OSPi). Les paramètres `httpUrl` et `password` ne sont alors pas nécessaires.

### 3. Configuration des items

Créez un fichier `.items` (par ex. `irrigation.items`) dans votre dossier `items` :

```
// Zone d'irrigation 1 (l'index des zones commence à 0)
Switch Station_0  "Zone 1 – Jardin avant"   { opensprinkler="station:0" }
Switch Station_1  "Zone 2 – Jardin arrière" { opensprinkler="station:1" }
Switch Station_2  "Zone 3 – Pelouse"        { opensprinkler="station:2" }
Switch Station_3  "Zone 4 – Fleurs"         { opensprinkler="station:3" }

// Capteur de pluie (l'index des capteurs commence à 0)
Contact Rain_Sensor "Capteur de pluie" { opensprinkler="sensor:0" }
```

**Explication** :
- `station:N` – Contrôle de la zone N (index base 0 ; zone 1 dans l'interface = index 0).
- `sensor:N` – État du capteur N (index base 0 ; 0 = capteur 1 dans l'interface).

### 4. Configurer la sitemap

Ajoutez les items dans votre sitemap :

```
sitemap irrigation label="Irrigation" {
    Frame label="Zones" {
        Switch item=Station_0 label="Zone 1 – Jardin avant"
        Switch item=Station_1 label="Zone 2 – Jardin arrière"
        Switch item=Station_2 label="Zone 3 – Pelouse"
        Switch item=Station_3 label="Zone 4 – Fleurs"
    }
    Frame label="Capteurs" {
        Text item=Rain_Sensor label="Capteur de pluie [MAP(rain.map):%s]"
    }
}
```

### 5. Fichier map pour le capteur de pluie

Créez le fichier `transform/rain.map` pour l'affichage lisible :

```
OPEN=Pas de pluie
CLOSED=Pluie détectée
-=Inconnu
NULL=Inconnu
```

---

## OpenHAB 2.x / 3.x / 4.x (recommandé pour installations récentes)

Pour OpenHAB 2.x et versions ultérieures, il existe un **binding OpenSprinkler mis à jour**, entièrement intégré dans l'interface OpenHAB :

1. **Installer le binding** : Ouvrir l'interface OpenHAB → Paramètres → Bindings → Rechercher « OpenSprinkler » → Installer.
2. **Configurer le thing** : Ajouter un nouveau thing de type « OpenSprinkler Bridge » et entrer l'adresse IP et le mot de passe.
3. **Channels** : Chaque zone apparaît automatiquement comme channel ; les items peuvent être liés directement.

Documentation détaillée : [OpenHAB Community Forum](https://community.openhab.org) ou [Documentation des add-ons OpenHAB](https://www.openhab.org/addons/).

---

## Exemple : Règle d'irrigation dans OpenHAB

```
// Irrigation quotidienne à 6 heures du matin pendant 10 minutes
rule "Irrigation matinale"
when
    Time cron "0 0 6 * * ?"
then
    Station_0.sendCommand(ON)   // Activer la zone 1
    Thread::sleep(600000)       // Attendre 10 minutes
    Station_0.sendCommand(OFF)  // Désactiver la zone 1
end

// Ignorer l'irrigation si le capteur de pluie est actif
rule "Blocage capteur de pluie"
when
    Item Rain_Sensor changed to CLOSED
then
    if (Station_0.state == ON) {
        Station_0.sendCommand(OFF)
        logInfo("Irrigation", "Irrigation arrêtée en raison de la pluie")
    }
end
```

---

## Conseils et remarques

- **Index de zone** : Dans l'API OpenSprinkler, l'index est **base 0** – la zone 1 dans l'interface correspond à l'index 0 dans le binding.
- **Hash du mot de passe** : Assurez-vous d'utiliser le hash MD5 du mot de passe, pas le mot de passe en clair.
- **Zones simultanées** : Respectez les paramètres de groupes séquentiels dans OpenSprinkler – certaines zones sont séquentielles par défaut et ne peuvent pas fonctionner simultanément.
- **MQTT comme alternative** : Pour une intégration plus simple, vous pouvez également utiliser [[FR-Heimautomatisierung|MQTT]], nativement pris en charge par OpenSprinkler.

---

## Suite

- [[FR-Heimautomatisierung]] – Aperçu de toutes les possibilités d'intégration
- [[FR-API-Referenz]] – Documentation complète de l'API REST
- [[FR-MQTT-Sensor]] – Configurer l'intégration MQTT
- [OpenHAB Community Forum](https://community.openhab.org) – Aide et discussions
