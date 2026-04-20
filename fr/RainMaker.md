# Provisionnement ESP RainMaker

Ce document décrit la manière dont le firmware OpenSprinkler gère le provisionnement ESP RainMaker, en couvrant à la fois les méthodes **BLE Claiming** et **On-Network**.

## Vue d’ensemble

ESP RainMaker requiert deux choses avant qu’un appareil puisse être piloté depuis le cloud :

1. **Claiming** — L’appareil obtient des certificats TLS depuis le serveur de claiming d’Espressif. Ces certificats authentifient l’appareil pour la communication MQTT avec le cloud RainMaker.
2. **Association utilisateur-nœud** — L’appareil est lié au compte RainMaker d’un utilisateur afin qu’il puisse le contrôler depuis l’application mobile.

## Méthodes de provisionnement

### BLE Claiming (configuration initiale)

Utilisé lorsque l’appareil **ne possède aucun certificat TLS** (premier démarrage ou après une réinitialisation d’usine).

**Flux :**

1. Le firmware détecte l’absence de certificat client TLS dans la factory NVS (`esp_rmaker_factory_get("client_cert")`)
2. Le cœur RainMaker démarre (`RMaker.start()`)
3. Le provisionnement BLE commence via `WiFiProv.beginProvision(NETWORK_PROV_SCHEME_BLE, ...)`
4. L’appareil s’annonce comme appareil BLE (nom de service : `PROV_XXXXXX`)
5. L’utilisateur ouvre l’application mobile ESP RainMaker → « Add Device » → scanne le BLE
6. L’application mobile se connecte via BLE et :
   - transmet le CSR (Certificate Signing Request) au serveur de claiming d’Espressif
   - renvoie le certificat TLS signé à l’appareil
   - fournit éventuellement les identifiants Wi‑Fi
7. L’appareil stocke les certificats TLS dans la factory NVS
8. `RMAKER_EVENT_CLAIM_SUCCESSFUL` est déclenché
9. L’appareil se connecte à MQTT via le Wi‑Fi ou Ethernet

**Priorité :** pendant le BLE claiming, la radio BLE est utilisée exclusivement pour le provisionnement. Le scan BLE des capteurs (`sensor_radio_early_init()`) est **différé** jusqu’à la fin du claiming. Après l’événement `CLAIM_SUCCESSFUL`, les ressources BLE sont libérées et le scan des capteurs reprend.

### Provisionnement On-Network (association utilisateur-nœud)

Utilisé lorsque des certificats TLS existent déjà mais que l’appareil doit encore être associé à un compte utilisateur.

**Flux :**

1. Le firmware détecte un certificat client TLS valide → mode normal
2. Le cœur RainMaker démarre et connecte MQTT
3. Le service de contrôle local démarre (`esp_local_ctrl`) sur un port TCP
4. mDNS publie `_esp_local_ctrl._tcp` pour la découverte par l’application mobile
5. L’utilisateur ouvre l’application ESP RainMaker → « Add Device » → « On Network »
6. Le téléphone trouve l’appareil via mDNS sur le réseau local
7. L’utilisateur saisit le code PIN PoP (Proof of Possession)
8. La demande d’association utilisateur-nœud est envoyée au cloud RainMaker

**Condition requise :** le téléphone et l’appareil doivent se trouver sur le même réseau (Wi‑Fi ou Ethernet).

## Prise en charge Ethernet

Les deux méthodes de provisionnement fonctionnent avec Ethernet :

- **Ethernet + BLE Claiming :** l’appareil dispose du réseau via Ethernet. Le BLE n’est utilisé que pour l’échange de claiming (le téléphone relaie le CSR). L’interface web reste accessible via Ethernet pendant le BLE claiming. Après le claiming, MQTT se connecte via Ethernet.

- **Ethernet + On-Network :** le contrôle local et mDNS sont annoncés à la fois sur les interfaces Wi‑Fi STA et Ethernet. L’application mobile découvre l’appareil sur le réseau local via l’une ou l’autre interface.

## Priorité des capteurs

Pendant le BLE claiming, les capteurs utilisant le BLE (par ex. des capteurs de température BLE) sont différés :

- `sensor_radio_early_init()` est **ignoré** lorsque `OSRainMaker::sensors_deferred()` renvoie true
- `sensor_api_connect()` est **retardé** jusqu’à la fin du claiming
- Après `CLAIM_SUCCESSFUL`, une période de grâce de 3 secondes permet le nettoyage BLE (`HANDLER_FREE_BLE`)
- Ensuite `sensor_radio_early_init()` s’exécute automatiquement, suivi de `sensor_api_connect()`

Il s’agit d’un délai ponctuel lors de la configuration initiale de l’appareil. Aux démarrages suivants (certificats présents), les capteurs s’initialisent immédiatement.

## Endpoint API

`GET /rk?pw=<hash>` renvoie l’état du provisionnement :

| Champ | Type | Description |
|-------|------|-------------|
| `provisioning` | 0/1 | Un provisionnement quelconque est actif (BLE ou On-Network) |
| `ble_claiming` | 0/1 | Claiming assisté par BLE en cours |
| `sensors_deferred` | 0/1 | Initialisation BLE des capteurs en attente de la fin du provisionnement |
| `local_ctrl_active` | 0/1 | Découverte On-Network disponible |
| `pop` | string | Code PIN Proof of Possession (depuis l’eFuse) |
| `prov_service` | string | Nom du service BLE pour l’application mobile |

## PoP (Proof of Possession)

Le PoP est dérivé de l’adresse MAC eFuse de l’appareil et est unique pour chaque appareil. Il est toujours affiché :

- dans le journal série au démarrage
- sur le LCD pendant le provisionnement BLE
- dans l’interface web (popup RainMaker → code PIN PoP)
- via l’endpoint API `/rk`

## Délai d’expiration et repli

- Le provisionnement BLE a un **délai d’expiration de 5 minutes** dans la machine d’état Wi‑Fi
- Si l’application mobile ne se connecte pas dans les 5 minutes, l’appareil revient en mode STA+AP
- L’interface web redevient accessible via l’AP (`192.168.4.1`) ou via Ethernet
- Un redémarrage relance le BLE claiming si les certificats n’existent toujours pas

## Journalisation de débogage

Tous les événements de provisionnement sont consignés avec le tag `RMAKER` au niveau INFO à l’aide des macros `RM_LOGI` / `RM_LOGW` / `RM_LOGE`. Messages clés :

```
I (xxx) RMAKER: === RainMaker BLE CLAIMING mode ===
I (xxx) RMAKER: BLE provisioning has PRIORITY over sensor BLE — sensors deferred
I (xxx) RMAKER: Starting BLE provisioning: service=PROV_XXXXXX pop=XXXXXXXX
I (xxx) RMAKER: Event: CLAIM_STARTED — contacting claiming server...
I (xxx) RMAKER: Event: CLAIM_SUCCESSFUL — TLS certs provisioned!
I (xxx) RMAKER: === Claiming successful — TLS certs received ===
I (xxx) RMAKER: Sensor BLE init will resume after BLE cleanup (~3s)
```

## Fichiers source

- `opensprinkler_rainmaker.h` / `.cpp` — intégration RainMaker, logique de provisionnement
- `main.cpp` — machine d’état Wi‑Fi, report d’initialisation des capteurs
- `opensprinkler_server.cpp` — endpoint API `/rk`
- `sensors.cpp` — `sensor_radio_early_init()`, `is_radio_early_init_done()`
