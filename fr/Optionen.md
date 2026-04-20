# Options du contrôleur

> Accessible via : Menu de pied de page → **Modifier les options** (`Alt+O`)

Sur cette page, vous trouverez une description complète de tous les paramètres du contrôleur OpenSprinkler.

---

## Paramètres système

- **Localisation :** Appuyez sur *Localisation* pour ouvrir une carte et rechercher votre adresse ; ou cliquez sur l'icône crayon ✏️ pour saisir manuellement les coordonnées GPS.
  - **Emplacement PWS :** Lors de l'utilisation de **WUnderground (WU)** comme fournisseur de données météo, un emplacement **Personal Weather Station (PWS)** doit être sélectionné.
    1. Saisissez d'abord une **clé API WU** valide dans l'onglet [Météo et capteurs](#météo--capteurs) et envoyez-la.
    2. Revenez au paramètre de localisation – les emplacements PWS disponibles apparaissent sous forme de **points bleus** sur la carte.
    3. Cliquez sur l'un des points bleus comme emplacement PWS.
- **Fuseau horaire :** Le fuseau horaire et l'heure d'été sont automatiquement détectés en fonction de votre emplacement (via les requêtes météo ; nécessite Internet), la liste déroulante est donc grisée par défaut.
  - Pour **remplacer manuellement**, effacez le champ de localisation (icône croix ✖️) – le fuseau horaire devient alors modifiable.
- **Activer la journalisation :** Enregistre les données de journal dans la mémoire flash interne (activé par défaut).

---

## Paramètres de l'application

Ces paramètres sont enregistrés localement dans l'application/interface utilisateur et n'affectent pas le contrôleur.

| Paramètre | Description |
|:----------|:------------|
| **Utiliser le système métrique / l'heure 24h** | Choisir le système d'unités préféré (impérial ou métrique) et le format horaire (12h ou 24h). La détection automatique est par défaut. |
| **Trier les stations par groupes / noms** | Trier les zones sur la page d'accueil par groupes séquentiels et/ou noms (au lieu de l'index de zone uniquement). |
| **Afficher les désactivées** | Basculer la visibilité des stations et programmes désactivés. |
| **Afficher le numéro de station** | Afficher l'index numérique à côté du nom de zone. |

---

## Configurer le maître

Le firmware prend en charge jusqu'à **deux stations maître indépendantes** avec des paramètres personnalisables pour chacune :

| Paramètre | Description |
|:----------|:------------|
| **Station maître** | Sélectionnez une zone comme maître (relais de pompe). N'importe quelle zone peut être définie. Une zone maître est activée en même temps que d'autres zones. |
| **Réglage marche maître** | Réglage fin du moment où le maître **s'allume** (`−600` à `+600` secondes, par pas de 5 secondes). Exemple : `+15` → Le maître s'allume 15 secondes **après** le démarrage d'une zone associée. `−60` → Le maître s'allume 60 secondes **avant** le démarrage de la zone. |
| **Réglage arrêt maître** | Comme ci-dessus, mais pour le **moment d'arrêt** du maître. |

---

## Gestion des zones

| Paramètre | Description |
|:----------|:------------|
| **Nombre de stations** | OpenSprinkler détecte automatiquement les zones disponibles (y compris les expandeurs), mais le nombre doit être configuré manuellement. Il peut dépasser les zones physiques pour inclure les **zones virtuelles** (Remote, HTTP, RF, GPIO). Par défaut : `8` zones. |
| **Délai de station** | Intervalle de temps entre les zones successives (`−600` à `+600` s, par pas de 5 secondes). Par défaut : `0`. Exemple : `+60` → La zone suivante démarre 1 minute **après** la précédente. `−15` → La zone suivante démarre 15 secondes **avant** la fin de la précédente (chevauchement). |

---

## Météo & Capteurs

### Méthode d'ajustement

| Méthode | Description |
|:--------|:------------|
| **Manuel** (Par défaut) | Régler manuellement le **%-Irrigation**. |
| **Zimmerman** | Calcul automatique basé sur la température, l'humidité et les précipitations. |
| **ETo (Évapotranspiration)** | Calcul basé sur la mesure d'évaporation. |
| **Personnalisé** | Script de service météo personnalisé (URL personnalisée). |

Des explications détaillées sont disponibles sur [OpenSprinkler Support](https://openthings.freshdesk.com/support/solutions/articles/5000823370).

### Ajuster les programmes à intervalles selon la moyenne sur plusieurs jours

Disponible pour **Zimmerman** ou **ETo**. Permet aux programmes à intervalles d'utiliser la **valeur moyenne d'irrigation** sur l'ensemble de l'intervalle du programme au lieu de celle du jour précédent uniquement.

- **Exemple :** Un programme à intervalle de 4 jours utilise la moyenne sur 4 jours.
- S'applique uniquement lorsque l'ajustement météo est activé pour le programme.
- Limité par les données historiques du fournisseur (par ex. Apple = 10 jours).
- Les moyennes sur plusieurs jours sont affichées dans le **Diagnostic système**.

### Restrictions météorologiques

Disponibles pour toutes les méthodes d'ajustement (y compris Manuel) :

| Restriction | Description |
|:------------|:------------|
| **Pluie** | Ignorer l'irrigation si les **prévisions totales de pluie** dépassent une quantité définie sur un nombre de jours (par ex. 12,7 mm dans les 3 prochains jours). La valeur `0` désactive la règle. |
| **Température** | Ignorer l'irrigation si la **température actuelle** tombe en dessous d'une valeur (par ex. 10 °C). La valeur `−40` désactive la règle. |
| **Règle Californie** | Règle ancienne – ignore l'irrigation si >2,54 mm de pluie dans les dernières 48 heures. |

Les restrictions météorologiques actives sont affichées sur la page d'accueil et dans le diagnostic système.

### Fournisseurs de données météorologiques

| Fournisseur | Description |
|:------------|:------------|
| **Apple** (Par défaut) | Mondial, prévisions 10 jours |
| **OpenMeteo** | Open-Source, mondial |
| **AccuWeather** | Clé API requise |
| **Weather Underground (WU)** | Clé API + emplacement PWS requis |
| **DWD** | Allemagne uniquement |

### %-Irrigation

Facteur d'échelle global pour les durées d'irrigation. Par défaut : `100%`.

- Directement modifiable uniquement avec la méthode d'ajustement **Manuel**.
- Exemple : `75%` → Toutes les durées d'irrigation sont multipliées par 0,75.
- S'applique uniquement aux programmes avec **Ajustement météo** activé.

---

## Configuration des capteurs

OpenSprinkler prend en charge **deux capteurs indépendants** (`SN1`, `SN2`) avec types configurables :

| Type de capteur | Fonction | Connexion |
|:----------------|:---------|:----------|
| **Capteur de pluie** | Arrête l'irrigation en cas de pluie | SN1/SN2 + GND |
| **Capteur d'humidité du sol** | Arrête si sol suffisamment humide (signal binaire) | SN1/SN2 + GND |
| **Interrupteur de programme** | Démarre le programme 1 (SN1) ou le programme 2 (SN2) par appui bouton | SN1/SN2 + GND |
| **Capteur de débit** | Mesure le débit et le volume total (SN1 uniquement) | SN1 + GND (2 fils) ou GND/+5V/SN1 (3 fils) |

> ⚠️ **Important :** Connecter le câble du capteur sur **SN + GND**. **NE PAS** connecter les fils du capteur sur **COM** ! OpenSprinkler utilise **GND** (pas COM) comme connexion commune pour les entrées de capteurs.

### Capteur de pluie/sol

- Choisissez **Normalement ouvert** ou **Normalement fermé** (type le plus courant).
- Prend en charge uniquement les capteurs avec **signaux binaires ON/OFF** (interrupteur à contact sec).
  - Pour **capteurs analogiques** : Utilisez un [adaptateur Analogique-Numérique](https://opensprinkler.com/product/a2dadapter/), qui convertit un signal analogique avec seuil réglable en ON/OFF.
- **Activation retardée :** Le capteur doit être actif pendant une durée minimale avant déclenchement (évite les faux déclenchements).
- **Désactivation retardée :** Temps de maintien après désactivation du capteur (prolonge l'activation du capteur).

### Capteur de débit

- Prend en charge tous les **capteurs de débit 2 fils à contact sec** (recommandé) : Connecter les deux fils sur **SN1 + GND**.
- Prend également en charge les **capteurs 3 fils** avec +5V : `GND` (noir) → `GND`, `5V` (rouge) → `+5V` (VIN), `Données` (jaune) → `SN1`.
- **Taux d'impulsions de débit :** À trouver dans la fiche technique du capteur (pour convertir le nombre d'impulsions en volume d'eau).
- La fréquence du signal ne doit **pas dépasser 50 Hz**, car des fréquences plus élevées peuvent entraîner des imprécisions.
- Pour **mesure d'humidité du sol analogique**, utilisez un [adaptateur Analogique-Numérique](https://opensprinkler.com/product/a2dadapter/).

---

## Intégrations

| Intégration | Description |
|:------------|:------------|
| **OTC** | Token OpenThings Cloud pour accès à distance. Voir [Article support OTC](https://openthings.freshdesk.com/support/solutions/articles/5000879535). |
| **MQTT** | Configurer le broker MQTT (serveur, port, utilisateur, mot de passe, topic). Voir [Article support MQTT](https://openthings.freshdesk.com/support/solutions/articles/5000859089). |
| **E-mail** | Serveur SMTP, expéditeur, destinataire pour les notifications par e-mail. Voir [Article support e-mail](https://openthings.freshdesk.com/support/solutions/articles/5000889759). |
| **IFTTT** | Clé webhooks pour les applets IFTTT. Voir [Article support IFTTT](https://openthings.freshdesk.com/support/solutions/articles/5000716372). |
| **Événements de notification** | Configurer les événements qui déclenchent des notifications. Voir [[fr/Benachrichtigungs-Ereignisse|Événements de notification]]. |

> ⚠️ **Avertissement d'utilisation :** L'activation de trop d'événements ou de méthodes de notification peut entraîner des retards importants, des non-réponses ou même des cycles d'irrigation courts ignorés.

- **Nom de l'appareil :** Un nom personnalisé pour ce contrôleur, affiché sur la page d'accueil et dans les notifications.

---

## Écran LCD

| Paramètre | Description |
|:----------|:------------|
| **Luminosité en veille** | Régler la luminosité LCD lorsque le contrôleur est inactif. Diminuer prolonge la durée de vie du LCD. La valeur `0` éteint complètement le LCD en cas d'inactivité. Appuyer sur n'importe quel bouton réactive le LCD. |

---

## Paramètres avancés

| Paramètre | Description |
|:----------|:------------|
| **Port HTTP** | Modifier le port HTTP de l'appareil. Par défaut : `80`. |
| **Seuil de sous-courant** | Déclenche une notification de sous-courant si la consommation de courant d'une zone (`mA`) tombe en dessous de cette valeur à la fin de son fonctionnement (par ex. fil cassé ou électrovanne défectueuse). Par défaut : `100 mA`. La valeur `0` désactive la détection. |
| **Limite de surintensité** | Déclenche une alarme de surintensité si la consommation de courant `mA` dépasse cette valeur à tout moment. Si détectée au démarrage de la zone : la zone affectée est immédiatement arrêtée. Si détectée en fonctionnement : toutes les zones actives sont arrêtées. Valeur `0` = défaut système. Valeur `2550` (max.) désactive la fonction (⚠️ **non recommandé**). |
| **Temps de boost** *(DC/Latch uniquement)* | Durée d'augmentation de tension (`0–1000 ms`). Par défaut : `320 ms`. Augmenter en cas d'utilisation d'un adaptateur DC faible. |
| **Tension PD cible** *(DC v3.4 uniquement)* | Tension USB-C PD (Power Delivery) souhaitée. Valeur `0` = défaut système. Valeur idéale : Courant de maintien × Résistance de bobine (par ex. 0,25 A × 30 Ω = 7,5 V). Affiché uniquement si l'alimentation prend en charge PD/PPS/AVS. |
| **Tension Latch On/Off** *(Latch uniquement)* | Tensions de boost pour activer/désactiver les électrovannes à verrouillage. Maximum : `24V`. |
| **Adresse IP NTP** | Serveur NTP personnalisé. `0.0.0.0` = défaut système. |
| **Ignorer le mot de passe** | Si activé, tout mot de passe d'appareil est accepté. |
| **Mise à jour auto stations spéciales** | Envoie périodiquement des commandes aux stations virtuelles (RF/Remote/HTTP) pour les synchroniser avec le contrôleur principal. |
| **Synchronisation NTP** | Synchronisation automatique de l'heure. Pour régler manuellement l'heure de l'appareil : désactiver. |
| **Utiliser DHCP** | Obtenir automatiquement l'adresse IP du routeur. **Recommandation : Laisser activé.** Pour IP fixe : utiliser la réservation DHCP sur le routeur. En cas de désactivation, IP statique, passerelle, sous-réseau et DNS doivent être saisis manuellement. |

---

## Réinitialisation

| Action | Description |
|:-------|:------------|
| **Effacer les données de journal** | Supprimer tous les journaux enregistrés. |
| **Réinitialiser toutes les options** | Réinitialiser toutes les options aux paramètres d'usine. |
| **Supprimer tous les programmes** | Supprimer tous les programmes. |
| **Réinitialiser les attributs de station** | Réinitialiser tous les paramètres de station aux valeurs par défaut d'usine. |
| **Réinitialiser WLAN** *(v3 uniquement)* | Revenir au mode AP WLAN pour reconfiguration. |

---

## Sauvegarder la configuration

- **Export :** Menu de page → Exporter la configuration → Fichier JSON
- **Import :** Menu de page → Importer la configuration → Sélectionner le fichier JSON

> 💡 **Conseil :** Sauvegardez la configuration avant chaque mise à jour du firmware !

---

## Suite

- [[fr/Benachrichtigungs-Ereignisse|Événements de notification]] – Tous les 17 événements de notification configurables
- [[fr/Programme|Programmes]] – Créer et gérer les programmes d'irrigation
- [[fr/Firmware-Update|Mise à jour du firmware]] – Mettre à jour le firmware
- [[fr/Analog-Sensor-API|API Capteur analogique]] – Capteurs analogiques et Modbus RS485

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
