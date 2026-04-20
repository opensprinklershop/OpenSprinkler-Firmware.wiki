# Guide de démarrage rapide

> **Objectif :** raccorder OpenSprinkler en 15 à 30 minutes, le connecter au Wi‑Fi et configurer le premier programme.  
> Des informations détaillées sont disponibles dans [[Installation-FR]] et [[Bedienoberfläche-FR]].

---

## Vue d’ensemble du matériel

### OpenSprinkler v3.4 (modèle actuel)

![Interface matérielle OpenSprinkler v3.4](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3 (anciens modèles)

![Interface matérielle OpenSprinkler v3.0–3.3](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

---

## Étape 1 : câblage et matériel

### Raccorder les vannes

![Schéma de câblage des zones](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

Chaque électrovanne possède **deux fils** :

1. **Fil COM** (retour commun) : reliez **un fil de chaque vanne** à un câble commun puis amenez ce câble à la **borne COM** du contrôleur.
2. **Fils de zone** : le second fil de chaque vanne va à la borne de zone correspondante (zone 1, 2, 3...).

> ⚠️ **Modèle AC** : utilisez un **transformateur 24VAC** adapté à la tension secteur de votre pays.  
> ⚠️ **Modèle DC/Latch** : utilisez un adaptateur DC (6–24 VDC). Sur le **v3.4 DC**, l’USB-C sert d’alimentation.  
> ⚠️ **Modèle Latch** : conducteur positif (rouge) → COM ; conducteur négatif (noir) → sortie de zone.  
> ⚠️ OpenSprinkler n’est **pas étanche** – pour une installation extérieure, utilisez un boîtier résistant aux intempéries.

Les borniers verts sont amovibles, ce qui facilite le câblage.

### Raccorder les capteurs (optionnel)

- Connectez les fils du capteur à **SN1 + GND** (ou **SN2 + GND** pour un second capteur).
- **Attention** : ne connectez **pas** le câble du capteur à COM, uniquement à GND !

---

## Étape 2 : premier démarrage – mode point d’accès

### Écran LCD au démarrage

![Écran LCD](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

Au premier démarrage (ou après une réinitialisation Wi‑Fi), OpenSprinkler démarre en **mode point d’accès (AP)** :

1. Une SSID comme **`OS_xxxxxx`** apparaît sur l’écran LCD (par ex. `OS_A1B2C3`).
2. Un point clignote rapidement en haut de l’écran LCD – cela indique le mode AP.

---

## Étape 3 : configurer le Wi‑Fi

1. Connectez votre smartphone ou ordinateur portable au Wi‑Fi **`OS_xxxxxx`** (aucun mot de passe nécessaire).
   - **Android** : si le message « Le Wi‑Fi n’a pas de connexion Internet » apparaît, appuyez sur **Oui / Rester connecté**.
2. Ouvrez un navigateur et rendez-vous sur **`http://192.168.4.1`**.
3. La **page de configuration Wi‑Fi** s’ouvre :
   - **SSID** : sélectionnez votre réseau domestique dans la liste ou saisissez-le manuellement.
   - **Mot de passe** : saisissez le **mot de passe Wi‑Fi du routeur** (pas le mot de passe OpenSprinkler !).
   - La BSSID et le canal sont remplis automatiquement.
4. Cliquez sur **Connecter**.
5. OpenSprinkler redémarre et se connecte à votre réseau Wi‑Fi.

> 💡 **Conseil :** pendant la configuration, placez l’appareil à portée du routeur Wi‑Fi.

---

## Étape 4 : déterminer l’adresse IP

Après une connexion Wi‑Fi réussie, vous pouvez récupérer l’adresse IP attribuée de deux façons :

1. **Appuyez sur la touche B1** du contrôleur → l’adresse IP s’affiche sur le LCD (par ex. `192.168.1.122:80`).
2. **Vérifiez dans le routeur** : ouvrez la table DHCP du routeur et cherchez l’entrée « OpenSprinkler » ou « esp\_xxxxxx ».

---

## Étape 5 : première connexion

1. Ouvrez dans le navigateur `http://<adresse-ip>` (par ex. `http://192.168.1.122`).
2. **Mot de passe par défaut** : `opendoor`

> 🔒 **Conseil de sécurité :** modifiez le mot de passe après la première connexion dans **Modifier les options → Changer le mot de passe** dans le menu latéral.

---

## Étape 6 : installer l’application

Installez l’application gratuite **OpenSprinkler** :

- **iOS** : [App Store](https://apps.apple.com/app/opensprinkler/id1499936106)
- **Android** : [Google Play](https://play.google.com/store/apps/details?id=com.albahra.sprinklers)
- **macOS** : [Mac App Store](https://apps.apple.com/app/opensprinkler/id1499936106)

Dans l’application, choisissez **Ajouter un appareil manuellement** et saisissez l’adresse IP.

### Accès à distance (sans VPN)

Pour l’accès à distance, configurez un **jeton OpenThings Cloud (OTC)** dans **Optionen-FR → Intégrations → OTC**. Saisissez ensuite ce jeton dans l’application à la place de l’adresse IP.

---

## Étape 7 : réinitialisation Wi‑Fi (si nécessaire)

Si le mauvais mot de passe Wi‑Fi a été saisi ou si le routeur a changé :

### Méthode 1 : via les boutons (recommandé)

1. Le contrôleur est allumé et fonctionne.
2. Maintenez **B3** enfoncé, puis dans les 1 à 2 secondes, appuyez aussi sur **B2** (comme `Ctrl+C`).
3. Le LCD affiche « **Réinitialiser en mode AP ?** ».
4. Confirmez avec **B3**.
5. Reprenez l’étape 3.

### Méthode 2 : via l’interface web

**Modifier les options → Réinitialisation → Réinitialiser le Wi‑Fi**

### Méthode 3 : réinitialisation d’usine (dernier recours)

Si les méthodes ci-dessus ne fonctionnent pas :

1. Éteignez puis rallumez le contrôleur.
2. Dès que le **logo OpenSprinkler** apparaît, **maintenez B1 enfoncé** jusqu’à voir « **Factory Reset?** ».
3. Réglez la réponse sur **Yes**, puis **maintenez B3 enfoncé** jusqu’au redémarrage du contrôleur.

> ⚠️ **Attention :** une réinitialisation d’usine efface tous les programmes, paramètres et données de journal !

---

## Référence des boutons (aperçu)

| Bouton | Fonction |
|--------|----------|
| Appui court sur B1 | Afficher l’adresse IP |
| Appui court sur B2 | Afficher l’adresse MAC |
| Appui court sur B3 | Basculer entre le contrôleur (MC) et les groupes d’extensions |
| Maintien de B1 | Arrêter immédiatement toutes les zones |
| Maintien de B2 | Redémarrer le contrôleur |
| Maintien de B3 | Démarrer un programme manuellement |
| B3 + B2 | Retour au mode AP (réinitialisation Wi‑Fi) |
| B1 au démarrage | Lancer la réinitialisation d’usine |

---

## Suite

- [[Installation-FR]] – Câblage détaillé et cartes d’extension
- [[Bedienoberfläche-FR]] – Interface web et aperçu de toutes les fonctions
- [[Programme-FR]] – Créer des programmes d’arrosage
- [[FAQ-FR]] – Questions fréquentes et réponses
