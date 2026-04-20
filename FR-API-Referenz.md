# Référence API

Documentation complète de l’API REST pour OpenSprinkler Firmware 2.2.1(4).

**URL de base :** `http://<controller-ip>/`  
**Authentification :** hash MD5 du mot de passe comme paramètre `pw`

---

## Référence API du firmware 2.2.1(4) [1 nov. 2025]

### 0. Vue d’ensemble

* **Authentification** (`pw`) : tous les appels API nécessitent le mot de passe de l’appareil via le paramètre `pw`. La valeur doit être fournie sous forme de hash MD5 en minuscules. L’application OpenSprinkler et les interfaces web gèrent automatiquement ce hachage. Si vous effectuez des appels API directs, vous devez hacher votre mot de passe en clair avant d’envoyer la requête. Vous pouvez utiliser n’importe quel [outil standard de génération MD5](https://www.md5hashgenerator.com/) à cet effet.
* **IP de l’appareil** : dans ce document, `os-ip` désigne l’adresse IP ou le nom d’hôte du contrôleur.
* **Paramètres de commande** : les paramètres peuvent être envoyés dans n’importe quel ordre. Vous n’êtes PAS obligé d’inclure tous les paramètres dans une requête – tout paramètre omis conserve sa valeur actuelle sur l’appareil.
* **Valeurs de retour** : elles sont toutes formatées en JSON, par exemple : `{"fwv":221}`, `{"result":1}`. Voici la liste des codes d’erreur :

|Code|Signification|
|:---|:------------|
|`1` |Succès|
|`2` |Non autorisé (mot de passe manquant ou incorrect)|
|`3` |Incohérence (le nouveau mot de passe et la confirmation ne correspondent pas)|
|`16`|Données manquantes (paramètres requis absents)|
|`17`|Hors plage (la valeur dépasse la plage autorisée)|
|`18`|Erreur de format de données (les données fournies ne correspondent pas au format attendu)|
|`19`|Erreur de code RF (le code RF ne correspond pas au format attendu)|
|`32`|Page introuvable (page absente ou fichier demandé manquant)|
|`48`|Non autorisé (par ex. opération impossible sur la station demandée)|
|`64`|Échec du téléversement (par ex. échec de la mise à jour OTA du firmware)|

---
### 1. Modifications majeures

* **Prise en charge d’OpenSprinkler v3.4 alimenté en DC** : comprend deux nouvelles variables liées à **USB-PD (Power Delivery)** :
    * `tpdv` (Target PD Voltage), dans les [options du contrôleur](#4-obtenir-les-options-jo) (`/jo`), définit la tension PD cible.
    * `apdv` (Actual PD Voltage), dans les [variables du contrôleur](#2-obtenir-les-variables-du-controleur-jc) (`/jc`), indique la tension PD active.
* **Option de file d’attente pour les lancements manuels** : les actions manuelles peuvent désormais choisir si les nouvelles zones doivent démarrer immédiatement ou plus tard. Cela s’applique à [**Exécution manuelle d’une station**](#11-execution-manuelle-dune-station-cm), [**Run-Once**](#17-programme-unique-cr) et [**Démarrage manuel d’un programme**](#12-demarrer-manuellement-un-programme-mp).
    * Un nouveau paramètre `qo` a été ajouté à ces commandes, permettant soit d’ajouter les zones à la file d’attente, soit de les insérer en tête, soit de remplacer la file existante.

Dans ce qui suit, <span class="hl">les nouveautés depuis le dernier firmware sont surlignées en vert comme ici.</span>

---

### 2. Obtenir les variables du contrôleur `/jc`
**Utilisation** : <code>http://os-ip/jc?**pw**=xxx</code>

|Variable |Explication |
|:--------|:-----------|
|`devt` | Heure de l’appareil en secondes d’époque Unix (heure locale, ajustée selon le fuseau horaire de l’appareil).|
|`nbrd` | Nombre de groupes/cartes de 8 stations, y compris le contrôleur principal.|
|`en`   | Bit d’activation du fonctionnement (`1` : activé ; `0` : désactivé).|
|`sn1`  | État du capteur 1 (`1` : actif ; `0` : inactif).|
|`sn2`  | État du capteur 2 (OS v3.x et OSPi uniquement).|
|`rd`   | Indicateur de report pluie (`1` : report pluie manuel actif ; `0` : inactif).|
|`rdst` | Heure de fin du report pluie (secondes d’époque) ; `0` : aucun report pluie actif.|
|`sunrise`| Heure du lever du soleil aujourd’hui, en nombre de minutes depuis minuit.|
|`sunset` | Heure du coucher du soleil aujourd’hui, en nombre de minutes depuis minuit.|
|`eip`  | IPv4 externe, sous forme d’entier 32 bits : `(ip[3]<<24)+(ip[2]<<16)+(ip[1]<<8)+ip[0]`.|
|`lwc`  | Horodatage (secondes d’époque) de la dernière **requête** météo.|
|`lswc` | Horodatage (secondes d’époque) de la dernière **réponse** météo. `0` signifie qu’aucune réponse n’a encore réussi.|
|`lupt` | Heure du dernier redémarrage de l’appareil (secondes d’époque).|
|`lrbtc`| Code de la cause du dernier redémarrage (voir [Liste des causes de redémarrage](#24-liste-des-causes-de-redemarrage)).|
|`lrun` | Dernier enregistrement d’exécution : `[station_index, program_index, duration, end_time_epoch]`.|
|`RSSI` | Intensité du signal Wi‑Fi (`dBm`, OS 3.x uniquement).|
|`mac`  | Adresse MAC matérielle.|
|`loc`  | Coordonnées GPS de l’emplacement de l’appareil.|
|`jsp`  | URL JavaScript. Par défaut : `https://ui.opensprinkler.com/js`|
|`wsp`  | URL du script météo. Par défaut : `weather.opensprinkler.com`|
|`wto`  | Options d’ajustement météo (les champs dépendent de la méthode d’ajustement sélectionnée).|
|`wtdata`| Données brutes relayées par le serveur météo ; utilisées pour calculer le pourcentage d’arrosage.|
|`wterr`| Code d’erreur de la dernière réponse du serveur météo (voir [Liste des codes d’erreur météo](#25-liste-des-codes-derreur-meteo)).|
|`ifkey`| Clé Webhooks IFTTT (active les notifications IFTTT).|
|`mqtt` | Paramètres de configuration MQTT.|
|`curr` | Intensité totale de toutes les zones (`mA`). Disponible uniquement sur les contrôleurs capables de mesurer le courant.|
|`sbits`| Bits d’état des stations. Tableau dans lequel chaque octet est un champ de bits LSB pour un groupe de 8 stations. Exemple : `2` (`0b00000010`) → la `2e` station est ouverte ; `192` (`0b11000000`) → les `7e` et `8e` stations sont ouvertes.|
|`ps`   | État de programme par station : chaque élément représente une station avec quatre nombres `[pid, rem, start, gid]` où `pid` = index du programme (`0` : pas en cours), `rem` = secondes restantes, `start` = heure de début, `gid` = identifiant du groupe séquentiel. Si `sbit=0` mais `pid!=0`, la station est en file d’attente (en attente mais pas encore lancée). |
|`flwrt`| Fenêtre de comptage du débit (secondes). Cette valeur dépend du firmware et n’est <u>**PAS**</u> la fréquence d’échantillonnage du débit. À la place, `flcrt/flwrt` donne le débit (clics par seconde).|
|`flcrt`| Nombre de clics du capteur de débit sur la fenêtre courante : nombre de clics pendant les dernières `flwrt` secondes.|
|`flcto` | <span class="hl">Nombre de clics du débit (total) : cumul des clics du capteur de débit depuis la mise sous tension (réinitialisé au redémarrage).|
|`pq`   | État de pause (`0` : inactif ; `1` : actif).|
|`pt`   | Compte à rebours d’une pause active (secondes).|
|`nq`   | Nombre d’éléments dans la file des programmes (zones en cours ou en attente).|
|`otc`  | Paramètres de configuration OpenThings Cloud (OTC).|
|`otcs` | État de connexion OTC (`0` : non activé ; `1` : connexion en cours ; `2` : déconnecté ; `3` : connecté).|
|`dname`| Nom de l’appareil (inclus dans les messages de notification pour identifier le contrôleur).|
|`gpio` | Tableau des broches GPIO libres/disponibles (utilisables pour les stations GPIO).|
|`email`| Paramètres de notification par e-mail.|
|`ocs`  | État de surintensité. `0` : aucune ; `255` : surintensité système ; autre : index de la station ayant déclenché la surintensité (l’index de station commence à `1`).|
|`wtrestr`| État de restriction météo (`0` : inactif ; `1` : actif).|
|`wls`  | Tableau des niveaux d’arrosage moyens actuels sur plusieurs jours. La longueur dépend du fournisseur (par ex. Apple jusqu’à 10 jours ; d’autres peuvent en prendre en charge moins).|
|`apdv` | <span class="hl">Tension USB-PD active/réelle (V) ; lecture seule, pour OS v3.4 alimenté en DC.</span>|


---

### 3. Modifier les variables du contrôleur `/cv`

**Utilisation** : <code>http://os-ip/cv?**pw**=xxx&**rsn**=x&**rrsn**=x&**rbt**=x&**en**=x&**rd**=x&**re**=x&**update**=x&**ap**=x&**rocs**=x</code>

|Paramètre |Signification |
|:----------|:-------------|
|`rsn`  |Réinitialiser toutes les stations (celles en cours et celles en attente). `1` déclenche la réinitialisation ; `0` : aucun effet.|
|`rrsn` |Réinitialiser toutes les stations **en cours** (mais pas celles en attente). `1` déclenche la réinitialisation.|
|`rbt`  |Redémarrer le contrôleur. `1` déclenche le redémarrage.|
|`en`   |Activer / désactiver le fonctionnement. `1` : activer ; `0` : désactiver.|
|`rd`   |Définir un report pluie (heures). Plage : `0–32767`. `0` supprime tout report pluie actif.|
|`re`   |Mettre le contrôleur en mode extension distante. `1` : activer ; `0` : désactiver.|
|`ap`   |Réinitialiser en mode AP pour reconfigurer le Wi‑Fi sans effacer les réglages/programmes. Effectif uniquement sur OS 3.x.|
|`update`|Déclencher une mise à jour du firmware (OSPi/Linux uniquement).|
|`rocs` |Effacer l’état de surintensité (ocs). `1` : efface.|

<br>**Exemples :**

* `http://os-ip/cv?pw=xxx&rbt=1` : redémarrer le contrôleur
* `http://os-ip/cv?pw=xxx&en=0` : désactiver le fonctionnement
* `http://os-ip/cv?pw=xxx&rd=24` : définir un report pluie de 24 heures

---

### 4. Obtenir les options `/jo`
**Utilisation** : <code>http://os-ip/jo?**pw**=xxx</code>

<u>Remarque</u> : les options marquées **RO** sont en lecture seule et ne peuvent pas être modifiées via la commande `/co`

|Variable |Explication|
|:--------|:----------|
| `fwv`             | Version du firmware (par ex. `221` → v2.2.1). **RO**|
| `fwm`             | Numéro de révision mineure du firmware. **RO**|
| `tz`              | Fuseau horaire (`offset_hours*4+48`). Exemples : `GMT+0`→`48`; `GMT−4`→`32`; `GMT+9:30`→`86`. La valeur doit être comprise entre `0–108`.|
| `dhcp`            | Utiliser DHCP (`1` : oui, `0` : non).|
| `ip{1,2,3,4}`     | IP statique (ignorée si `dhcp=1`).|
| `gw{1,2,3,4}`     | IP de la passerelle (routeur) (ignorée si `dhcp=1`).|
| `dns{1,2,3,4}`    | IP du serveur DNS (ignorée si `dhcp=1`).|
| `subn{1,2,3,4}`   | Masque de sous-réseau (ignoré si `dhcp=1`).|
| `ntp`             | Utiliser la synchronisation NTP (`1` : oui, `0` : non).|
| `ntp{1,2,3,4}`    | IP d’un serveur NTP personnalisé (ignorée si `ntp=0`).|
| `hp{0,1}`         | Octets bas et haut du port HTTP : `http_port=(hp1<<8)+hp0`.|
| `hwv`             | Version matérielle. **RO**|
| `hwt`             | Type de matériel (`0xAC` : alimenté en AC ; `0xDC` : alimenté en DC ; `0x1A` : Latch). **RO**|
| `ext`             | Nombre de cartes d’extension de 8 stations (hors contrôleur principal).|
| `sdt`             | Délai entre stations (secondes). Plage `[-600, 600]` (soit `[-10, 10]` minutes), par pas de `5` secondes.|
| `mas`/`mas2`      | Indices des stations maître 1 et 2 (`0` : aucune).|
| `mton`/`mton2`    | Temps ajusté d’activation du maître 1 et 2 (secondes). Plage `[-600, 600]`, pas `5`.|
| `mtof`/`mtof2`    | Temps ajusté de désactivation du maître 1 et 2 (secondes). Plage `[-600, 600]`, pas `5`.|
| `sn1t`            | Type du capteur 1. `0` : aucun, `1` : pluie, `2` : débit, `3` : sol, `240` : interrupteur de programme.|
| `sn1o`            | Option du capteur 1. `0` : normalement fermé, `1` : normalement ouvert (par défaut).|
| `sn1on`/`sn1of`   | Activation retardée / désactivation retardée du capteur 1 (minutes).|
| `sn2t`/`sn2o`     | Type / option du capteur 2 (même sémantique que pour le capteur 1).|
| `sn2on`/`sn2of`   | Activation retardée / désactivation retardée du capteur 2 (minutes).|
| `wl`              | Niveau d’eau (% d’arrosage). Plage `0–250`.|
| `den`             | Bit d’activation du fonctionnement. Pour le modifier, utilisez la commande `/cv`.|
| `ipas`            | Ignorer le mot de passe. `1` : ignorer ; `0` : ne pas ignorer.|
| `devid`           | Identifiant de l’appareil.|
| `con`/`lit`/`dim` | Valeurs de contraste / rétroéclairage / atténuation du LCD.|
| `bst`             | Temps de boost (millisecondes) pour les contrôleurs DC et Latch. Plage `0–1000`, pas `4`.|
| `uwt`             | Méthode d’ajustement météo. `0` : manuel ; `1` : Zimmerman ; `2` : délai pluie automatique ; `3` : ETo ; `4` : mensuel. <u>REMARQUE</u> : auparavant `uwt.bit[7]` signalait la restriction d’eau californienne ; ce bit n’est plus utilisé. La restriction d’eau est désormais indiquée dans la variable `wto` (weather options).|
| `lg`              | Activer la journalisation (`1` : activée, `0` : désactivée).|
| `fpr{0,1}`        | Taux d’impulsions de débit (mis à l’échelle par `100`), calculé par `((fpr1<<8)+fpr0)/100.0`.|
| `re`              | Mode extension distante. Pour le modifier, utilisez la commande `/cv`.|
| `dexp`/`mexp`     | Extensions de zones détectées / maximales (`-1` : détection automatique impossible). **RO**|
| `sar`             | Actualisation automatique des stations spéciales. Quand la valeur vaut `1`, les stations spéciales (par ex. RF, HTTP) sont rafraîchies automatiquement pour rester synchronisées avec le contrôleur principal.|
| `fwire`           | Forcer la connexion filaire (OS 3.x uniquement). `1` : rester en filaire ; `0` : autoriser le Wi‑Fi.|
| `ife`             | Bits d’activation des événements de notification. Champ de bits :<br>• `b0` : programme planifié<br>• `b1` : mise à jour capteur1<br>• `b2` : mise à jour état capteur de débit<br>• `b3` : mise à jour météo (par ex. changement du niveau d’eau, changement d’eip)<br>• `b4` : redémarrage<br>• `b5` : fin de station<br>• `b6` : mise à jour capteur2<br>• `b7` : mise à jour du report pluie<br>|
| `ife2`            | Bits de notification étendus :<br>• `b0` : démarrage station<br>• `b1` : alerte débit<br>• `b2` : alerte courant.|
| `imin`            | Seuil de sous-courant en mA (`/10`). Exemple : `imin=10`→100 mA.|
| `imax`            | Seuil de surintensité en mA (`/10`). `0` : valeur système par défaut ; `255` : désactivé. Exemple : `imax=120`→1200 mA.|
| `tpdv`            | <span class="hl">Tension USB-PD cible (en décivolts) pour OS v3.4+ alimenté en DC.</span> Exemple : `tpdv=78`→7,8 V|


---

### 5. Modifier les options `/co`

**Utilisation** : <code>http://os-ip/co?**pw**=xxx&**[opn]**=[opv]&**loc**=x&**wto**=x&**ifkey**=x&**ttt**=x<br>&**otc**=x&**dname**=x&**mqtt**=x&**email**=x</code>

|Paramètre |Signification |
|:----------|:-------------|
| `[opn]`   | Nom de l’option à modifier (voir la [liste des options](#4-obtenir-les-options-jo) ci-dessus). Les champs **RO** ne peuvent pas être modifiés. Vous pouvez inclure plusieurs modifications d’options dans un même appel (par ex. `&tz=32&dhcp=1`). |
| `[opv]`   | Nouvelle valeur à attribuer à `[opn]`.|
| `loc`     | Chaîne de localisation (encodée en URL). Accepte `"ville,état"`, un code postal ou `"lat,lon"`. Lorsque vous définissez la localisation via l’UI/l’application, elle est toujours convertie en GPS.|
| `wto`     | Options météo au format JSON encodé en URL **sans** les accolades externes `{}`. Les champs dépendent de la méthode sélectionnée (par ex. Zimmerman possède six paramètres pour les poids et bases de la température `t`, de l’humidité `h` et de la pluie `r`).|
| `ifkey`   | Clé Webhooks IFTTT.|
| `ttt`     | Définir manuellement l’heure de l’appareil (secondes d’époque). Ignoré si `ntp=1`|
| `otc`     | Configuration OpenThings Cloud (OTC) au format JSON **sans** les accolades externes `{}`. Exemple : `otc="en":1,"token":"token","server":"ws.cloud.openthings.io","port":80`|
| `mqtt`    | Configuration MQTT au format JSON **sans** les accolades externes `{}`. Exemple : `mqtt="en":1,"host":"x","port":1883,"pubt":"opensprinkler","subt":""`|
| `email`   | Configuration e-mail au format JSON **sans** les accolades externes `{}`. Exemple : `email="en":1,"host":"x","port":465,"user":"a@b.io","pass":"","recipient":""`|
| `dname`   | Nom de l’appareil.|

<br>**Exemples :**

* `os-ip/co?pw=xxx&loc=42.01,-75.22` : changer la localisation en coordonnées GPS `42.01,-75.22`
* `os-ip/co?pw=xxx&hp0=144&hp1=31` : changer le port HTTP en `8080` (`31*256+144=8080`)
* `os-ip/co?pw=xxx&sdt=30` : définir un délai de station de `30` secondes
* `os-ip/co?pw=xxx&sn1t=1&sn1o=1` : configurer sensor1 comme capteur de pluie, type normalement ouvert

---

### 6. Définir le mot de passe de l’appareil `/sp`
**Utilisation** : <code>http://os-ip/sp?**pw**=xxx&**npw**=xxx&**cpw**=xxx</code>

|Paramètre |Signification |
|:----------|:-------------|
| `npw`   | Nouveau mot de passe (hash MD5) |
| `cpw`   | Confirmation (hash MD5) |

<br>**Exemples :**

* `os-ip/sp?pw=xxx&npw=e0ff85143dfa717536cbb668cc8f8e8b&cpw=e0ff85143dfa717536cbb668cc8f8e8b` : changer le mot de passe vers le hash MD5 du mot de passe en clair `sprinkler`.
* Si `npw` ou `cpw` est omis, l’erreur `Data Missing` est renvoyée. Si `npw` et `cpw` ne correspondent pas, l’erreur `Mismatch` est renvoyée. Voir la [liste des codes d’erreur](#0-vue-densemble).

---

### 7. Obtenir les noms et attributs des stations `/jn`

**Utilisation** : <code>http://os-ip/jn?**pw**=xxx</code>

|Variable |Explication|
|:- ------|:----------|
| `snames` | Tableau des noms de station (la longueur correspond au nombre de zones).|
| `maxlen` | Nombre maximal de caractères autorisés par nom de station.|
| `stn_grp` | Groupe séquentiel de chaque zone

---

## Documentation complète

Pour la référence API complète, voir :
- [docs/docs/2.2.1/221_4_api.md](https://github.com/opensprinklershop/OpenSprinkler-Firmware/blob/master/docs/docs/2.2.1/221_4_api.md)
