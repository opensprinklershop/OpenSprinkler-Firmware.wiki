# Questions fréquentes (FAQ)

> Vous trouverez ici les réponses aux questions les plus fréquentes sur OpenSprinkler. Pour l’assistance technique, consultez le [portail d’assistance](https://support.openthings.io) ou le [forum communautaire](https://opensprinkler.com/forums/).

---

## Avant l’achat

**Qu’est-ce qu’OpenSprinkler ?**

OpenSprinkler est un contrôleur d’irrigation open source, basé sur le web — un véritable remplacement des programmateurs d’arrosage traditionnels. Avantages :

- **Interface utilisateur intuitive** : utilisation via navigateur et applications gratuites au lieu de boutons et d’interrupteurs.
- **Accès à distance** : accès depuis n’importe où — à la maison, au bureau ou en déplacement.
- **Pilotage intelligent** : utilise des données météo en temps réel pour ajuster automatiquement l’arrosage (arrêt en cas de pluie, adaptation à la température et à l’humidité de l’air).
- **Options de connectivité** : Wi‑Fi et Ethernet filaire. Fonctionne en local sans cloud ou avec un accès distant cloud en option.
- **Extensible** : contrôleur principal avec 8 zones, extensible jusqu’à 72 (OS v3.x) ou 200 (OSPi).
- **Fonctions avancées** : MQTT, zones distantes, zones HTTP(S), notifications par e-mail, stations RF, capteur de débit, deux zones maîtres, heures de démarrage répétitives, prise en charge multilingue.

---

**À qui s’adresse OpenSprinkler ?**

Aux particuliers comme aux professionnels : jardiniers, agriculteurs, terrains de golf, prestataires de services et passionnés d’électronique. Le système évolue de quelques zones jusqu’à de grandes installations multi-zones / multi-contrôleurs.

---

**Quelles variantes matérielles existent ?**

| Modèle | Description |
|--------|-------------|
| **OpenSprinkler 3.x AC** | Transformateur 24VAC (orange/rouge), électrovannes standard et relais de pompe |
| **OpenSprinkler 3.x DC** | Adaptateur DC (6–24 VDC ; v3.4 : USB-C), électrovannes 24VAC standard + DC non bistables |
| **OpenSprinkler 3.x Latch** | Adaptateur DC, uniquement pour les électrovannes bistables (latch) |
| **OpenSprinkler Pi (OSPi)** | Basé sur Raspberry Pi, jusqu’à 200 zones, plus de liberté de configuration |

---

**Comment choisir entre un modèle AC / DC / Latch ?**

- **Relais de pompe présent ?** → Modèle AC (prend en charge tous les relais de pompe 24VAC). Un modèle DC avec relais statique (SSR) est également possible.
- **Électrovannes bistables ?** → Seul le modèle Latch prend en charge les électrovannes bistables.
- **Sinon** : choisissez AC ou DC. Les deux fonctionnent avec des électrovannes 24VAC standard. Le DC est plus flexible (indépendant du réseau, compatible solaire) ; l’AC est le remplacement le plus simple si un câblage 24VAC existe déjà.

---

**Combien de zones sont prises en charge ?**

Le contrôleur principal prend en charge **8 zones** ; chaque extension ajoute **16 zones**. Maximum : **72 zones** sur OS 3.x et **200 zones** sur OSPi.

---

**J’ai 12 zones. De quoi ai-je besoin ?**

D’un contrôleur principal (8 zones) et d’une extension (16 zones supplémentaires) = 24 zones. Remarque : OpenSprinkler utilise des zones maîtres définies par logiciel, ce qui signifie qu’une zone maître compte comme une zone à part entière (par ex. 12 zones + maître = 13 zones).

---

**Combien de programmes et d’heures de démarrage sont pris en charge ?**

Jusqu’à **40 programmes**. Chaque programme prend en charge :
- Des durées d’exécution par station (0–18 h, **précision à la seconde**)
- Des planifications hebdomadaires, mensuelles, ponctuelles ou par intervalle
- Jusqu’à 4 heures de démarrage fixes arbitraires, ou des heures de démarrage répétitives avec un nombre de répétitions quelconque

---

**La fonction météo fonctionne-t-elle en dehors de l’Amérique du Nord ?**

Oui. Vous pouvez choisir parmi différents fournisseurs de données météo (Apple, OpenMeteo, AccuWeather, Weather Underground, DWD, etc.), dont la plupart sont disponibles dans le monde entier.

---

**Une connexion cloud est-elle nécessaire ?**

Non. Par défaut, l’appareil se connecte uniquement à votre Wi‑Fi local et **ne dépend pas d’Internet**. La connexion cloud est facultative et n’est nécessaire que pour l’accès à distance.

---

**Y a-t-il des frais d’abonnement ?**

Non. OpenSprinkler est un achat unique. Toutes les fonctions sont **gratuites**, sans frais récurrents.

---

**Quel Wi‑Fi est pris en charge ?**

OS v3.x est compatible avec le **Wi‑Fi 2,4 GHz**. **Le 5 GHz n’est actuellement pas pris en charge**. Assurez-vous que votre routeur émet en 2,4 GHz (la plupart des routeurs bi-bande prennent en charge les deux fréquences).

---

**Qu’est-ce qui distingue OpenSprinkler de la concurrence ?**

- Interface web intégrée pour le contrôle local — sans obligation de cloud.
- Fonctions avancées : précision à la seconde, fonctionnement parallèle des zones, plusieurs capteurs et zones maîtres, pause, capteur de débit, notifications par e-mail, types de zones spéciaux (distantes, RF, HTTP(S)).
- Wi‑Fi et Ethernet filaire.
- Extension économique jusqu’à 72 zones (ou 200 avec OSPi).
- Accès cloud en option — le contrôleur fonctionne aussi sans Internet.
- **Matériel et logiciel open source** : fichiers de conception accessibles publiquement.

---

## Matériel et modèles

**Quelles sont les différences entre les versions ?**

| Caractéristique | OS v3.x AC / DC / Latch | OSPi |
|-----------------|-------------------------|------|
| Compatibilité des vannes | AC / DC : 24VAC. DC : aussi DC non bistable. Latch : uniquement vannes bistables | 24VAC |
| Alimentation | AC : 24VAC ; DC / Latch : DC 6–24V | 24VAC |
| Nombre de stations | 8 (extensible à 72) | 8 (extensible à 200) |
| Processeur | ESP8266 / ESP32-C5 | Raspberry Pi |
| Connectivité | Wi‑Fi 2,4 GHz + LAN en option | Connectivité du RPi |
| Assemblage | Entièrement assemblé | RPi à fournir par l’utilisateur |

---

**Quelles vannes sont prises en charge ?**

- **Modèle AC (y compris OSPi)** : électrovannes 24VAC standard, vannes à boisseau motorisées (24VAC), relais de démarrage de pompe, capteurs radio avec 24VAC.
- **Modèle DC** : électrovannes 24VAC standard, vannes DC non bistables, vannes à boisseau motorisées (DC), relais statiques DC.
- **Modèle Latch** : exclusivement des électrovannes bistables (deux fils de couleurs différentes, par ex. noir et rouge).

---

**Les vannes à boisseau motorisées sont-elles prises en charge ?**

Oui. Les types « 2 fils Auto-Return » et « 2 fils 9–24V AC/DC » sont directement compatibles. Le type « 3 fils 9–24V AC/DC » est également compatible, mais nécessite 2 zones (pour ouverture et fermeture).

---

**Y a-t-il des stations maîtres / pompes ?**

Oui : **deux zones maîtres / pompes indépendantes**, définies par logiciel. Chaque zone peut être définie comme maître.

---

**Puis-je insérer deux fils dans une borne de zone ?**

Oui, ces deux zones s’activeront alors toujours ensemble.

---

**Quels capteurs sont pris en charge ?**

OpenSprinkler dispose de deux ports de capteur, chacun pouvant être configuré indépendamment comme :
- **Capteur de pluie** (contact normalement ouvert ou normalement fermé)
- **Capteur de débit** (contact sec 2 fils ; certains types 3 fils)
- **Capteur numérique d’humidité du sol** (signal binaire)
- **Interrupteur de démarrage de programme**

---

**Les capteurs analogiques d’humidité du sol sont-ils pris en charge ?**

Pas directement. OpenSprinkler n’accepte que les capteurs avec un signal numérique (High/Low). Pour les capteurs analogiques, utilisez l’[adaptateur analogique-numérique](https://opensprinkler.com/product/a2dadapter/).

---

**Longueur maximale du câble entre le contrôleur et les vannes ?**

| Section du câble | Longueur maximale |
|------------------|-------------------|
| 0,5 mm² (20 AWG) | env. 200 m (700 ft) |
| 0,75 mm² (18 AWG) | env. 300 m (1000 ft) |
| 1,0 mm² (16 AWG) | env. 450 m (1500 ft) |

---

**Longueur maximale du câble entre le contrôleur principal et la carte d’extension ?**

Dépend de la section du câble. Le câble fourni est en 24 AWG et mesure environ 38 cm. Des liaisons plus longues sont possibles avec un câblage adapté (par ex. câble Ethernet).

---

## Installation et câblage

**Je débute avec les systèmes d’irrigation. Comment l’installer ?**

OpenSprinkler remplace un contrôleur existant. L’installation DIY est simple :
1. Étiquetez soigneusement les fils de l’ancien contrôleur et retirez-les.
2. Montez OpenSprinkler et reconnectez les fils.
3. Connectez-le au routeur (Wi‑Fi ou LAN).
4. Regardez les tutoriels vidéo sur la [page d’assistance](https://opensprinkler.com/support/).

En cas de nouvelle installation sans câblage existant : chaque vanne a deux fils — l’un vers COM, l’autre vers une sortie de zone.

---

**Le contrôleur est-il étanche ?**

Non. Pour les installations extérieures, utilisez un boîtier résistant aux intempéries.

---

**À quoi servent l’écran LCD et les boutons ?**

L’écran LCD affiche l’heure, l’état des zones / du contrôleur / des capteurs. Les boutons permettent d’afficher l’adresse IP, d’effectuer une réinitialisation d’usine et de démarrer manuellement des programmes.

---

**Comment récupérer l’adresse IP ?**

Appuyez sur le bouton **B1** → l’adresse IP s’affiche sur l’écran LCD.

---

**Comment démarrer un programme à l’aide des boutons ?**

**Maintenez B3 enfoncé** jusqu’à l’apparition de « Démarrer le programme », puis suivez les instructions affichées sur le LCD.

---

**Que se passe-t-il en cas de panne de courant ?**

Les programmes et paramètres sont stockés dans la mémoire non volatile (Flash) et restent conservés en cas de panne de courant.

---

**Plusieurs zones peuvent-elles fonctionner en même temps ?**

Oui. Les zones du groupe **Parallel (P)** peuvent fonctionner simultanément avec d’autres zones. Nombre testé en interne : jusqu’à 8. Recommandation : 4 au maximum en même temps (selon la puissance de l’adaptateur et la consommation des vannes).

---

**OpenSprinkler peut-il commander d’autres appareils ?**

Oui. Le firmware prend en charge les stations GPIO / HTTP(S) / RF : il peut commuter une broche GPIO, envoyer une commande HTTP(S) ou piloter des prises radio RF. Cela permet de commander des lampes, chauffages, pompes et ventilateurs. Des relais 24VAC peuvent également être utilisés.

---

**Existe-t-il une protection contre les surintensités / sous-intensités ?**

Oui. Le firmware actuel prend en charge une limite de surintensité réglable (arrête les zones en cas de dépassement) ainsi qu’un avertissement de sous-intensité. Les deux aident à diagnostiquer des vannes ou un câblage défectueux.

---

## Wi‑Fi et réseau

**Le Wi‑Fi est-il intégré ? Qu’en est-il de l’Ethernet filaire ?**

Oui, OpenSprinkler v3.x inclut le Wi‑Fi (ESP8266). Un module Ethernet en option est disponible. Les options réseau de l’OSPi dépendent du Raspberry Pi utilisé.

---

**Ai-je besoin d’un routeur Wi‑Fi ?**

En général, vous connectez le contrôleur à un routeur (Wi‑Fi ou LAN). Sans routeur, OS v3.x peut fonctionner en **mode AP** (son propre hotspot). Les fonctions dépendantes d’Internet (comme la météo) ne fonctionnent pas en mode AP pur.

---

**Comment accéder à OpenSprinkler ?**

OpenSprinkler dispose d’une interface web intégrée qui fonctionne dans tous les navigateurs modernes. Saisissez l’adresse IP dans le navigateur. Vous pouvez aussi utiliser l’application gratuite OpenSprinkler (iOS, Android, macOS).

Pour l’accès à distance : activez le jeton **OTC (OpenThings Cloud)** dans les paramètres.

---

**OpenSprinkler peut-il fonctionner hors ligne sans Internet ?**

Oui. Après configuration, OpenSprinkler exécute tous les programmes hors ligne. Le contrôleur dispose d’une horloge temps réel intégrée avec batterie. Les programmes peuvent également être démarrés manuellement à l’aide des boutons.

---

**Les notifications push sont-elles prises en charge ?**

Oui. Le firmware actuel prend en charge les notifications par **e-mail**, **MQTT** et **IFTTT**.

---

**Plusieurs OpenSprinkler peuvent-ils communiquer entre eux ?**

Oui. Le firmware prend en charge les « Remote Stations » : un OpenSprinkler agit comme maître et envoie des commandes à d’autres contrôleurs.

---

## Programmes et arrosage

**Comment définir une adresse IP statique ?**

Recommandé : **réservation DHCP** sur le routeur (liaison IP ↔ MAC). Alternative : désactiver DHCP sur le contrôleur et définir manuellement une adresse IP statique + l’adresse IP de la passerelle.

---

**Les zones fonctionnent-elles simultanément ou l’une après l’autre ?**

Par défaut, elles fonctionnent l’une après l’autre (toutes les zones dans le groupe A). Vous pouvez attribuer les zones à différents groupes (A–D) ou au groupe Parallel (P) pour permettre le fonctionnement simultané.

---

**Que signifie « % d’arrosage » ?**

Un facteur global de mise à l’échelle pour toutes les durées d’exécution. À 75 %, toutes les durées sont multipliées par 0,75. S’applique uniquement aux programmes pour lesquels « utiliser la correction météo » est activé.

---

**Comment créer un programme ponctuel ?**

**Menu de pied de page → Programme ponctuel** (`Alt+R`). Saisissez les durées puis démarrez. Le programme n’est pas enregistré de façon permanente.

---

**Que se passe-t-il si un programme et un démarrage manuel s’exécutent en même temps ?**

Vous pouvez choisir : **Ajouter à la file** (après les zones existantes), **Insérer au début** (immédiatement, les autres sont mises en pause) ou **Remplacer** (immédiatement, les autres sont interrompues).

---

## Capteurs

**Quelles combinaisons de capteurs sont possibles ?**

Deux ports de capteur indépendants (SN1, SN2). Chacun peut être configuré indépendamment comme : capteur de pluie, capteur d’humidité du sol, interrupteur de programme ou capteur de débit.

---

**Comment utiliser un capteur de débit ?**

Connectez un capteur de débit à contact sec 2 fils à **SN1 + GND**. Saisissez les **impulsions / volume** indiquées dans la fiche technique du capteur dans les options. Le firmware enregistrera alors automatiquement le volume de débit après chaque fonctionnement de zone.

---

**Puis-je utiliser des capteurs analogiques ?**

Pas directement. Utilisez l’[adaptateur analogique-numérique](https://opensprinkler.com/product/a2dadapter/) pour convertir un signal analogique en signal numérique ON/OFF avec seuil de commutation réglable.

Pour la prise en charge avancée des capteurs analogiques : [[fr/Analog-Sensor-API|API des capteurs analogiques]].

---

## Cloud et accès à distance

**Comment configurer l’accès à distance ?**

Configurez le jeton OTC (OpenThings Cloud) dans les options (Options → Intégration → OTC). Saisissez le jeton dans l’application OpenSprinkler à la place de l’adresse IP. Aucun transfert de port n’est nécessaire.

---

**Comment intégrer OpenSprinkler dans mon système de domotique ?**

- **MQTT** : les événements d’arrosage sont publiés via MQTT (Options → Intégration → MQTT).
- **Home Assistant** : via MQTT ou via l’intégration HA officielle.
- **OpenHAB** : via le binding OpenSprinkler (voir [[fr/OpenHAB|OpenHAB]]).
- **Node-RED** : via l’API HTTP ou MQTT.
- **Alexa / Google Home** : via ESP RainMaker (voir [[fr/RainMaker|RainMaker]]).
- **IFTTT** : renseignez la clé Webhooks dans les options d’intégration.

Vue d’ensemble complète dans [[fr/Heimautomatisierung|Domotique]].

---

## Technique

**Comment effectuer une mise à jour du firmware ?**

- **OS v3.x** : mise à jour Over-the-Air (OTA) via Wi‑Fi ou LAN.
- **OSPi** : mises à jour via le réseau ou par script.

Instructions détaillées dans [[fr/Firmware-Update|Mise à jour du firmware]].

---

**Une mise à jour du firmware efface-t-elle mes paramètres ?**

- **Mises à jour de version mineure** (par ex. `2.2.0` → `2.2.1`) : déclenchent automatiquement une **réinitialisation d’usine**.
- **Mises à jour du numéro de build** (par ex. `2.2.1(2)` → `2.2.1(4)`) : les paramètres sont conservés.

> ⚠️ Sauvegardez votre configuration avant chaque mise à jour !

---

**Comment effectuer une réinitialisation d’usine ?**

- **OS v3.x** : redémarrez le contrôleur ; dès que le logo OpenSprinkler apparaît, **maintenez B1 enfoncé** jusqu’à l’apparition de « Factory Reset? » ; confirmez avec Oui ; **maintenez B3 enfoncé** jusqu’au redémarrage.
- **OSPi** : supprimez `done.dat` dans le dossier du firmware puis redémarrez le Pi.

---

**Puis-je créer ma propre application / intégration Home Assistant ?**

Oui. La [documentation complète de l’API OpenSprinkler](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/) est disponible. Il existe aussi une [[fr/API-Referenz|référence API]] dans le wiki.

---

**Comment aider à la traduction ?**

La localisation linguistique d’OpenSprinkler est pilotée par la communauté. Ouvrez la page **À propos** dans l’interface web → trouvez le lien vers la localisation.

---

**Où puis-je trouver la documentation et le code source ?**

| Ressource | Lien |
|-----------|------|
| Manuel utilisateur | [[fr/Installation|Installation et câblage]], [[fr/Bedienoberfläche|Interface utilisateur]], [[fr/Programme|Programmes]] |
| Référence API | [[fr/API-Referenz|Référence API]] |
| Dépôt GitHub | [github.com/opensprinklershop/OpenSprinkler-Firmware](https://github.com/opensprinklershop/OpenSprinkler-Firmware) |
| Tutoriels vidéo | [Page d’assistance](https://openthings.freshdesk.com/support/solutions/articles/5000860920) |
| Forum communautaire | [opensprinkler.com/forums](https://opensprinkler.com/forums/) |

---

## Suite

- [[fr/Schnellstart|Démarrage rapide]] – Mise en service rapide
- [[fr/Troubleshooting|Dépannage]] – Résolution des problèmes
- [[fr/Installation|Installation et câblage]] – Guide d’installation détaillé
