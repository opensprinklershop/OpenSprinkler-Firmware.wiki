# Installation et câblage

> Cette page décrit l’installation matérielle complète d’OpenSprinkler : consignes de sécurité, câblage, cartes d’extension et module Ethernet en option.

---

## Consignes de sécurité

> ⚠️ **Modèle AC (utilisateurs internationaux)** : utilisez exclusivement un **transformateur 24VAC** correspondant à la **tension secteur de votre pays**. Un transformateur inadapté peut endommager le contrôleur. Si aucun transformateur 24VAC approprié n’est disponible, choisissez plutôt le **modèle DC** (6–24 VDC ; le v3.4 utilise l’USB-C). **Ne raccordez jamais** directement la tension secteur au contrôleur.

> ⚠️ **OpenSprinkler n’est pas étanche** : en cas de montage extérieur, installez-le impérativement dans un [boîtier résistant aux intempéries](https://www.amazon.com/Orbit-57095-Weather-Resistant-Outdoor-Mounted-Controller/dp/B000VYGMF2).

> 💡 **Tutoriels vidéo** : des vidéos explicatives sont disponibles sur la [page d’assistance OpenSprinkler](https://support.opensprinkler.com).

---

## Interface matérielle

### OpenSprinkler v3.4 (modèle actuel)

![Interface matérielle OpenSprinkler v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3

![Interface matérielle OpenSprinkler v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

### OpenSprinkler Pi (OSPi)

![Interface matérielle OpenSprinkler Pi](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg)

---

## Schéma de câblage des zones

![Schéma de câblage des zones](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

### Principes de base

- Chaque solénoïde de vanne possède **deux fils**. Regroupez **un fil de chaque vanne** (du contrôleur principal et de toutes les extensions) et rassemblez-les en un **câble COM (retour commun)**. Connectez ce câble à la **borne COM** du contrôleur (et non à GND).
- OpenSprinkler dispose de **deux bornes COM** : elles sont reliées en interne ; vous pouvez utiliser l’une ou l’autre.
- Le second fil de chaque vanne va sur la borne de zone correspondante (1, 2, 3...).

### Polarité

- Les **vannes AC** n’ont pas de polarité – chaque conducteur peut être utilisé comme COM ou comme fil de zone.
- Les **vannes bistables (Latch) sont polarisées** – connectez le **conducteur positif** (habituellement rouge) à **COM** et le conducteur négatif (habituellement noir) à une borne de zone.
- Certaines vannes DC non bistables sont également polarisées : positif → COM, négatif → sortie de zone.

### Vanne maîtresse / relais de pompe

Si vous avez une vanne maîtresse ou un relais de démarrage de pompe, raccordez-le à n’importe quelle sortie de zone – OpenSprinkler définit les zones maître/pompe par logiciel.

---

## Étape 1 : préparation

Étiquetez soigneusement puis retirez tous les fils de votre ancien programmateur d’irrigation. Vous trouverez généralement :

- des **fils d’alimentation** (si vous souhaitez réutiliser l’alimentation existante)
- un **fil COM** (retour commun)
- un ou plusieurs **fils de zone**
- (optionnel) un fil **zone maître / relais de démarrage de pompe**
- (optionnel) des fils de **capteur de pluie / sol / débit**

---

## Étape 2 : câbler OpenSprinkler

Reportez-vous aux illustrations des interfaces matérielles ci-dessus ainsi qu’au schéma de câblage des zones.

OpenSprinkler utilise des **borniers amovibles** pour faciliter le câblage. Pour retirer un bloc, saisissez-le fermement par une extrémité, remuez-le légèrement puis tirez. Insérez complètement les fils et serrez bien les vis.

### Alimentation

| Modèle | Connexion |
|--------|------------|
| **v3.4 AC** | Transformateur 24VAC sur le **barrel jack rouge**. Pour des fils nus : utilisez l’adaptateur à bornes vissées fourni. |
| **v3.0–3.3 AC** | Fils 24VAC sur le **bornier orange**. Pas de polarité (AC). |
| **v3.4 DC** | Câble USB-C sur le port USB-C (PWR). |
| **v3.0–3.3 DC et Latch** | Adaptateur DC sur le **barrel jack noir**. Remarque : la borne **COM** est **positive (+)**. |

### Connexions des capteurs

- Connectez les **fils du capteur à SN1 + GND** (ou **SN2 + GND** pour un second capteur).
- OpenSprinkler utilise **GND** (et non COM) comme connexion commune pour les entrées de capteur. **NE PAS** raccorder les câbles de capteur à COM.
- Avec le **modèle AC** : si un capteur a besoin d’une alimentation 24VAC (par ex. des capteurs radio), ses fils d’alimentation peuvent être raccordés à COM et GND (cela fournit 24VAC).
- Les **modèles DC et Latch** ne fournissent **pas de 24VAC** – ces capteurs ne peuvent donc pas être utilisés directement.

---

## Étape 3 : cartes d’extension (optionnel)

> ⚠️ **Toujours éteindre le contrôleur avant de câbler des extensions !**

> ⚠️ **Vérifiez le bon connecteur** : ne branchez **pas** les cartes d’extension sur le connecteur « Ether » (réservé au module Ethernet). Branchez-les uniquement sur le connecteur marqué « Expander ».

![Connecteur Expander vs. Ethernet](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

### Câblage de l’extension

1. Branchez une extrémité du câble de liaison sur le **port d’extension de zones** du contrôleur OpenSprinkler (détrompé ; ne rentre que dans un seul sens).
2. L’autre extrémité :
   - **OpenSprinkler v3** : sur l’un des deux côtés de la carte d’extension (les deux sont équivalents). Pour plusieurs extensions : chaînez les cartes avec d’autres câbles.
   - **OpenSprinkler Pi (OSPi)** : sur le port **IN** de la carte d’extension. Pour plusieurs cartes : chaînez-les selon le principe **OUT → IN**.

### Configurer les commutateurs DIP

![Configuration des commutateurs DIP](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/dip_switch.png)

Pour **OpenSprinkler v3**, chaque carte d’extension doit avoir un **indice unique (1–4)**. Le commutateur DIP se trouve au dos de la carte :

| Extension | Indice | Position du commutateur DIP |
|-----------|--------|------------------------------|
| 1re extension | Indice 1 | BAS – BAS |
| 2e extension | Indice 2 | HAUT – BAS |
| 3e extension | Indice 3 | BAS – HAUT |
| 4e extension | Indice 4 | HAUT – HAUT |

> Avec **OSPi**, il n’y a pas de commutateur DIP – l’indice dépend de l’ordre de chaînage.

### Attribution des zones

| Appareil | Zones |
|----------|-------|
| Contrôleur principal | Zones 1–8 |
| 1re extension | Zones 9–24 |
| 2e extension | Zones 25–40 |
| 3e extension | Zones 41–56 |
| 4e extension | Zones 57–72 |

### Définir le nombre de zones dans le logiciel

Le firmware détecte automatiquement l’indice d’extension le plus élevé. En revanche, le **nombre total de zones doit être défini manuellement** dans les paramètres logiciels :

**Modifier les options → Gestion des zones → Nombre de zones**

Vous pouvez aussi activer plus de zones qu’il n’en existe physiquement – elles seront alors utilisées comme **zones virtuelles** (Remote/HTTP(S)/RF). Voir [[FR-Bedienoberfläche]].

---

## Étape 4 : configurer le Wi‑Fi / Ethernet

### Wi‑Fi (toutes les versions OpenSprinkler v3)

1. Au premier démarrage (ou après une réinitialisation Wi‑Fi), OpenSprinkler démarre en **mode AP (point d’accès)** et diffuse une SSID du type `OS_xxxxxx`, affichée sur le LCD.
2. Connectez votre smartphone/ordinateur à cette SSID ouverte.
   - *Android* : si « Le Wi‑Fi n’a pas de connexion Internet » s’affiche → choisissez **Accepter**.
3. Ouvrez un navigateur sur `192.168.4.1` pour accéder à la **page de configuration Wi‑Fi**.
4. Saisissez la SSID et le mot de passe de votre réseau domestique. La BSSID et le canal sont remplis automatiquement.
5. Cliquez sur **Connecter**. Si la connexion réussit, le contrôleur redémarre en mode station Wi‑Fi.
6. Appuyez sur **B1** sur le contrôleur pour afficher l’**IP de l’appareil** attribuée. Saisissez ensuite cette IP dans le navigateur ou dans l’application OpenSprinkler.
   - Le mot de passe par défaut de l’appareil est **opendoor**. Pour des raisons de sécurité, changez-le immédiatement après la configuration !

### LAN (Ethernet filaire) – à partir d’OpenSprinkler v3.2

![Ethernet filaire](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_wired_ether.png)

1. **Éteignez le contrôleur principal**.
2. **OpenSprinkler v3.4** : branchez fermement le câble ruban sur le connecteur marqué **Ether** (à droite du contrôleur). **Ne le branchez pas** sur le port d’extension !
3. **OpenSprinkler v3.2–3.3** : branchez le câble ruban dans le module Ethernet (détrompé ; un seul sens possible).
4. Branchez un câble réseau RJ45 du routeur au module.
5. Remettez le contrôleur sous tension. Il détecte le réseau et se connecte automatiquement.

---

## Réinitialiser le Wi‑Fi

Voici comment revenir en mode AP sans effacer les autres réglages :

- Laissez le contrôleur allumé ; **maintenez B3**, puis dans les 1 à 2 secondes **appuyez sur B2** (comme `Ctrl+C`) jusqu’à ce que « **Réinitialiser en mode AP ?** » s’affiche.
- Confirmez avec **B3**.
- Alternative via l’application / l’interface web : **Modifier les options → Réinitialisation → Réinitialiser le Wi‑Fi**.
- Si cela ne fonctionne pas, effectuez une réinitialisation d’usine (voir ci-dessous).

---

## Réinitialiser le mot de passe

Si vous avez oublié le mot de passe de l’appareil :

1. Éteignez puis rallumez le contrôleur.
2. Dès que le **logo OpenSprinkler** apparaît, **maintenez B3 enfoncé** jusqu’à ce que « **Options de configuration** » s’affiche.
3. Appuyez plusieurs fois sur **B3** jusqu’à voir « **Ignorer le mot de passe** ». Appuyez sur **B1** pour choisir **Oui**.
4. **Maintenez B3 enfoncé** jusqu’au redémarrage du contrôleur.
5. Vous pouvez maintenant vous connecter avec n’importe quel mot de passe (ou sans mot de passe).
6. Pour des raisons de sécurité, définissez immédiatement un nouveau mot de passe et remettez « Ignorer le mot de passe » sur **Non**.

---

## Réinitialisation d’usine

> ⚠️ Une réinitialisation d’usine efface tous les programmes, réglages, journaux et données. Si vous avez accès au contrôleur, exportez auparavant votre configuration (**menu latéral → Exporter la configuration**).

**OpenSprinkler v3.x :**
1. Éteignez puis rallumez le contrôleur.
2. Dès que le **logo OpenSprinkler** apparaît, **maintenez B1 enfoncé** jusqu’à voir « **Factory Reset?** ».
3. Réglez la réponse sur **Yes**.
4. **Maintenez B3 enfoncé** jusqu’au redémarrage du contrôleur.

Après la réinitialisation : le mot de passe par défaut est `opendoor`, et le Wi‑Fi est en mode AP.

**OSPi :**
1. Ouvrez un terminal, puis allez dans le dossier du firmware : `cd ~/OpenSprinkler-Firmware`
2. Supprimez `done.dat` : `sudo rm -f done.dat`
3. Redémarrez le Raspberry Pi.

---

## Configuration des capteurs (aperçu)

OpenSprinkler prend en charge **deux entrées capteur indépendantes** (SN1, SN2) :

| Type de capteur | Description | Connexion |
|-----------------|-------------|------------|
| **Capteur de pluie** | Arrête l’arrosage en cas de pluie | SN1/SN2 + GND |
| **Capteur d’humidité du sol** | Arrête lorsque le sol est suffisamment humide (signal binaire) | SN1/SN2 + GND |
| **Interrupteur de programme** | Démarre le programme 1 (SN1) ou le programme 2 (SN2) par simple pression | SN1/SN2 + GND |
| **Capteur de débit** | Mesure le débit en temps réel (SN1 uniquement) | SN1 + GND (2 fils) ou GND/+5V/SN1 (3 fils) |

Pour les **capteurs analogiques** (par ex. mesure analogique d’humidité du sol), utilisez un [adaptateur analogique-numérique](https://opensprinkler.com/product/a2dadapter/).

---

## Vérifier la détection des extensions

![Détection des extensions dans l’interface web](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

Après avoir raccordé une carte d’extension :

1. Redémarrez le contrôleur pour que les extensions soient détectées.
2. Dans l’interface web : vérifiez **Modifier les options → Gestion des zones → Nombre de zones**.
   - Si plus de 8 zones sont affichées, l’extension a bien été détectée.
   - Sélectionnez le nombre de zones souhaité dans la liste déroulante.

---

## Caractéristiques techniques

| Caractéristique | OpenSprinkler v3.x | OSPi |
|----------------|--------------------|------|
| Tension d’entrée AC | 22–28 VAC | 22–28 VAC |
| Tension d’entrée DC | 6–24 VDC | — |
| Consommation | 0,5–0,9 W | 0,5 W + RPi |
| Nombre de zones | 8 (extensible à 72) | 8 (extensible à 200) |
| Commande des vannes AC | 1 A/zone (Triac) | 1 A/zone (Triac) |
| Commande des vannes DC | 2 A/zone (MOSFET) | — |
| Commande des vannes Latch | 6 A de pointe/zone | — |
| Dimensions v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Suite

- [[FR-Schnellstart]] – Guide rapide pour la première mise en service
- [[FR-WLAN-Einrichtung]] – Configuration réseau avancée
- [[FR-Bedienoberfläche]] – Vue d’ensemble de l’interface web
- [[FR-Troubleshooting]] – Problèmes d’installation courants et solutions
