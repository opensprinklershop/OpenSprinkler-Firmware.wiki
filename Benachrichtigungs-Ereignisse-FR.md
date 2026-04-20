# Événements de notification

OpenSprinkler prend en charge un total de **17 événements de notification configurables**, qui peuvent être envoyés via les canaux d'intégration **MQTT**, **E-mail** et **IFTTT**.

> 📍 Accessible via : **Modifier les options → Intégrations → Événements de notification** (dans l'interface utilisateur : « Configurer les événements »)

---

## Vue d'ensemble de tous les événements

| N° | Événement | Constante du firmware | Clé de l'interface | Description |
|:---:|:---------|:-------------------|:-------------|:-------------|
| 0 | **Démarrage de programme** | `NOTIFY_PROGRAM_SCHED` (0x0001) | `program` | Notification au début d'un programme planifié. |
| 1 | **Mise à jour du capteur 1** | `NOTIFY_SENSOR1` (0x0002) | `sensor1` | Changement d'état du capteur 1 (pluie/sol/programme). |
| 2 | **Mise à jour du capteur de débit** | `NOTIFY_FLOWSENSOR` (0x0004) | `flow` | Mise à jour des valeurs de mesure de débit. |
| 3 | **Mise à jour du service météo** | `NOTIFY_WEATHER_UPDATE` (0x0008) | `weather` | Ajustement du taux d'arrosage par le service météo. |
| 4 | **Redémarrage du contrôleur** | `NOTIFY_REBOOT` (0x0010) | `reboot` | Notification lorsque le contrôleur redémarre. |
| 5 | **Circuit d'arrosage terminé** | `NOTIFY_STATION_OFF` (0x0020) | `run` | Une station a terminé son exécution. Contient la durée d'exécution et éventuellement le volume de débit. |
| 6 | **Mise à jour du capteur 2** | `NOTIFY_SENSOR2` (0x0040) | `sensor2` | Changement d'état du capteur 2. |
| 7 | **Mise à jour du retard de pluie** | `NOTIFY_RAINDELAY` (0x0080) | `rain` | Le retard de pluie a été activé, modifié ou désactivé. |
| 8 | **Démarrage du circuit d'arrosage** | `NOTIFY_STATION_ON` (0x0100) | `station` | Une station a été activée. |
| 9 | **Alerte de débit** | `NOTIFY_FLOW_ALERT` (0x0200) | `flow_alert` | Le débit dépasse le seuil défini dans le nom de la station. |
| 10 | **Erreur de sous/surintensité** | `NOTIFY_CURR_ALERT` (0x0400) | `curr_alert` | Sous-courant ou surintensité détecté – défaillance matérielle possible. |
| 11 | **Consommation d'eau mensuelle** | `NOTIFY_MONTHLY_REPORT` (0x0800) | `monthly_report` | Résumé mensuel de la consommation d'eau. |
| 12 | **Alarme absence de débit** | `NOTIFY_NOFLOW` (0x1000) | `noflow` | Aucun débit détecté malgré une zone active – obstruction ou panne de pompe possible. |
| 13 | **Alarme rupture de canalisation** | `NOTIFY_PIPE_BURST` (0x2000) | `pipe_burst` | Débit anormalement élevé détecté – rupture de canalisation possible. |
| 14 | **Niveau d'alerte bas de surveillance** | `NOTIFY_MONITOR_LOW` (0x4000) | `warning_low` | Le capteur de surveillance signale un niveau d'alerte bas. |
| 15 | **Niveau d'alerte moyen de surveillance** | `NOTIFY_MONITOR_MID` (0x8000) | `warning_med` | Le capteur de surveillance signale un niveau d'alerte moyen. |
| 16 | **Niveau d'alerte élevé de surveillance** | `NOTIFY_MONITOR_HIGH` (0x10000) | `warning_high` | Le capteur de surveillance signale un niveau d'alerte élevé. |

---

## Canaux de notification

Tous les événements sont envoyés via les canaux d'intégration configurés :

| Canal | Configuration | Description |
|:------|:-------------|:-------------|
| **MQTT** | Serveur, Port, Utilisateur, Mot de passe | Envoyer des messages vers un topic MQTT. Idéal pour la domotique (par exemple Home Assistant, Node-RED). |
| **E-mail** | Serveur SMTP, Expéditeur, Destinataire | Notifications par e-mail lors d'événements déclenchés. |
| **IFTTT** | Clé de webhooks | Intégration avec les applets IFTTT pour des automatisations personnalisées. |
| **InfluxDB** | URL du serveur, Jeton, Bucket | Envoyer des données de mesure vers une instance InfluxDB (par exemple pour les tableaux de bord Grafana). |

---

## Détails techniques

Les événements de notification sont stockés sous forme de **masques de bits** dans les options du contrôleur :

| Masque de bits | Couverture |
|:---------|:----------|
| **Option `o49` (`ife`)** | Bits 0–7 (événements 0–7) |
| **Option `ife2`** | Bits 8–15 (événements 8–15) |
| **Option `ife3`** | Bits 16+ (événements 16+) |

Chaque bit représente un événement. Si le bit est défini, la notification est activée.

### Exemple : Calculer le masque de bits

Pour activer par exemple **Démarrage de programme** (Bit 0), **Redémarrage du contrôleur** (Bit 4) et **Surintensité** (Bit 10) :

```
Bit 0 = 0x0001 = 1
Bit 4 = 0x0010 = 16
Bit 10 = 0x0400 = 1024

Masque total = 1 + 16 + 1024 = 1041

→ o49 (ife)  = 1 + 16 = 17   (Bits 0–7)
→ ife2       = 1024 >> 8 = 4  (Bits 8–15)
```

---

## Configuration recommandée

### Pour la plupart des utilisateurs

Activer uniquement les événements les plus importants :

| Événement | Raison |
|:---------|:------|
| **Erreur de sous/surintensité** (`curr_alert`) | Détection de rupture de câble ou de vanne magnétique défectueuse |
| **Alarme rupture de canalisation** (`pipe_burst`) | Avertissement immédiat en cas de débit anormalement élevé |
| **Redémarrage du contrôleur** (`reboot`) | Détection de redémarrages inattendus |

### Pour une surveillance avancée

En plus :

| Événement | Raison |
|:---------|:------|
| **Circuit d'arrosage terminé** (`run`) | Journalisation de tous les cycles d'arrosage avec durée d'exécution et débit |
| **Capteur de débit** (`flow`) | Surveillance du débit en temps réel |
| **Consommation d'eau mensuelle** (`monthly_report`) | Vue d'ensemble régulière de la consommation |

### Recommandation

> ⚠️ **Évitez** d'activer simultanément tous les événements, en particulier **Démarrage du circuit d'arrosage** (`station`) avec des durées d'exécution courtes, car cela peut entraîner une inondation de messages et des retards importants. Avec trop de notifications, des cycles d'arrosage courts peuvent être ignorés.

---

## Suite

- [Optionen-FR](Optionen-FR) – Retour à l'aperçu des options
- [[Heimautomatisierung-FR]] – MQTT, Home Assistant, Node-RED, IFTTT
- [[MCP-Server-FR]] – Intégration IA avec données de notification
- [[API-Referenz-FR]] – Documentation de l'API REST

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
