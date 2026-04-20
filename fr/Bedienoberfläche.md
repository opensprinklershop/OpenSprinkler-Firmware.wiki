# Interface utilisateur

> OpenSprinkler propose une interface utilisateur entièrement web qui fonctionne sur smartphone, tablette et ordinateur de bureau dans tous les navigateurs modernes. Vous pouvez également utiliser l’application gratuite **OpenSprinkler** (iOS, Android, macOS).

---

## Écran LCD et commande par boutons

![Écran LCD](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

L’écran OLED 128×64 affiche l’heure, l’état des zones, l’état du système et les informations des capteurs.

### Symboles affichés sur le LCD

- **Master 1** (si activé) est affiché sous forme de lettre `M` ; **Master 2** sous forme de `N`.
- Par défaut, le LCD affiche l’état des 8 premières zones du contrôleur principal (`MC`). Chaque zone en cours est représentée par une animation à trois caractères : `. o O`
- Appuyez sur **B3** pour changer de groupe : `MC` (contrôleur principal), `E1`, `E2`, `E3`... (groupes d’extension).
- Lorsque le système est inactif, `(System Idle)` s’affiche en haut.
- En **mode extension distante**, une icône radar 📡 s’affiche.
- Lorsqu’une **file en pause** ou un **report pluie** est actif, une icône d’horloge 🕒 s’affiche.
- Si **capteur 1** est configuré, une lettre indique le type :
  - `r` : capteur de pluie
  - `s` : capteur d’humidité du sol
  - `p` : interrupteur de programme
  - `f` : capteur de débit
  - Capteur de pluie activé : 🌧️, capteur d’humidité du sol actif : 💧
- **Capteur 2** suit le même schéma.

---

### Affectation des boutons (référence complète)

| Bouton / combinaison | Fonction |
|----------------------|----------|
| **Appui court sur B1** | Afficher l’adresse IP, le port et l’état OTC |
| **Appui court sur B2** | Afficher l’adresse MAC |
| **Appui court sur B3** | Basculer entre le contrôleur principal (`MC`) et les groupes d’extension (`E1`, `E2`...) |
| **Maintien de B1** | Arrêter immédiatement toutes les zones |
| **Maintien de B2** | Redémarrer le contrôleur |
| **Maintien de B3** | Démarrer un programme manuellement |
| **B1 + B2** | Maintenir B1, puis appuyer sur B2 (comme `Ctrl+C`) → afficher l’IP de la passerelle (routeur) |
| **B2 + B1** | Afficher l’IP externe (WAN) |
| **B2 + B3** | Afficher l’horodatage de la dernière réponse du service météo |
| **B3 + B2** | Revenir au mode AP (reconfiguration Wi‑Fi) |
| **B1 + B3** | *(Interne uniquement)* lancer un programme de test rapide (2 s par zone) |
| **B3 + B1** | Afficher l’horodatage du dernier redémarrage et la raison du redémarrage |

**Au démarrage – tant que le logo OpenSprinkler est visible :**

| Bouton au démarrage | Fonction |
|--------------------|----------|
| **B1** | Lancer une réinitialisation d’usine |
| **B2** | Démarrer le mode test interne |
| **B3** | Ouvrir les options de configuration |

---

## Interface web – aperçu

### Accès local

1. Appuyez sur **B1** pour afficher l’IP de l’appareil et le port HTTP (par ex. `192.168.1.122:80`).
2. Ouvrez le navigateur et saisissez `http://<adresse-ip>`.
3. Mot de passe par défaut : **`opendoor`** (à changer immédiatement après la première connexion).
4. Dans l’application OpenSprinkler : **Ajouter un appareil manuellement** → saisir l’adresse IP.

### Accès à distance (via OTC)

1. Configurez un **jeton OpenThings Cloud (OTC)** dans les options.
2. Dans l’application : saisissez le **jeton OTC** à la place de l’adresse IP.
3. Dans le navigateur : ouvrez `https://cloud.openthings.io/forward/v1/<token>`.
4. Aucun transfert de port sur le routeur n’est nécessaire.

---

## Page d’accueil (Homepage)

La page d’accueil offre une vue d’ensemble de toutes les zones, de l’état actuel du système et des conditions météo :

- **Icône météo** et **température / informations de précipitations** actuelles
- **Heure de l’appareil**
- **Niveau d’arrosage (% Watering)** – mise à l’échelle globale des durées
- **Cartes des zones** – état de chaque zone
- **État de l’appareil** – en bas de page

L’**icône de cloche 🔔** (en haut à droite) apparaît lorsque des notifications sont disponibles.
L’**icône de menu ☰** (en haut à gauche) ouvre le menu latéral.

### Pied de page d’état de l’appareil

Le pied de page affiche les informations dans cet ordre de priorité :

1. État d’activation / de désactivation du système
2. Zones actuellement en cours
3. État actif de file en pause / report pluie
4. En cas d’inactivité : dernière zone exécutée ou « System Idle »

En plus, si les fonctions correspondantes sont activées :
- **Débit actuel** (si capteur de débit activé)
- **Consommation totale de courant** (si des zones sont actives)
- **Alerte de surintensité** (si une surintensité est détectée)

---

## Menu latéral

Vous pouvez ouvrir le menu latéral à tout moment en **balayant de gauche à droite** ou en appuyant sur l’**icône ☰** en haut à gauche.

| Élément du menu | Fonction |
|-----------------|----------|
| **Gérer les sites** | Gérer plusieurs contrôleurs (application mobile uniquement) |
| **Exporter / importer la configuration** | Sauvegarder ou restaurer les réglages et programmes |
| **À propos** | Afficher la version de l’application, du firmware et du matériel |
| **Localisation** | Changer la langue d’affichage |
| **Connexion OpenSprinkler.com** | Synchronisation cloud des photos de zones et de la configuration |
| **Désactiver le fonctionnement** | Désactiver l’arrosage des zones (par ex. pendant une longue pause) |
| **Changer le mot de passe** | Modifier le mot de passe de l’appareil |
| **Redémarrer OpenSprinkler** | Effectuer un redémarrage logiciel |
| **Diagnostic système** | Données de diagnostic détaillées : dernier redémarrage, dernier relevé météo, état OTC |

### Fonctions synchronisées dans le cloud

En vous connectant à **OpenSprinkler.com** (menu latéral → Connexion OpenSprinkler.com), les fonctions suivantes sont activées :

- **Photos de zones** : vous pouvez associer une photo à chaque zone, affichée comme image d’arrière-plan de la carte de zone dans l’application. Les photos sont synchronisées via le cloud sur tous les appareils.
- **Synchronisation de configuration** : les réglages et programmes de l’appareil peuvent être sauvegardés automatiquement dans le cloud puis restaurés sur un nouvel appareil (par ex. après le remplacement du contrôleur).

> 💡 La synchronisation cloud est optionnelle et ne fonctionne que si vous êtes connecté activement. Le contrôleur peut aussi être utilisé intégralement sans connexion cloud.

---

## Cartes de zones

Chaque zone (station) est représentée par une carte. L’**icône ⚙️** à côté du nom de la zone ouvre la **boîte de dialogue des attributs**.

### Réglages de base

- **Nom de la zone** : jusqu’à 32 caractères. Si le nom se termine par une valeur numérique sur les 5 derniers caractères, cela déclenche une **alerte de débit** en cas de dépassement (par ex. `Avant-jardin 1.357`).
- **Utiliser Master** : si activé, la zone maître associée est activée en même temps que cette zone.
- **Ignorer pluie / capteur1 / capteur2** : la zone ignore le report pluie manuel ou le(s) capteur(s).
- **Désactiver** : désactiver et masquer la zone.

### Réglages avancés

- **Groupe séquentiel** : affecter la zone à un **groupe séquentiel** (`A–D`) ou au **groupe parallèle** (`P`).
  - Les zones d’un même groupe fonctionnent **les unes après les autres**.
  - Les zones de groupes différents peuvent fonctionner **en même temps**.
  - **Parallèle (P)** : fonctionne indépendamment de toutes les autres zones.

### Types de zones (zones virtuelles)

| Type | Description |
|------|-------------|
| **Standard** | Sortie d’arrosage normale (par défaut) |
| **RF** | Commande des prises radio via un émetteur externe (433/315 MHz) |
| **Remote Station (IP)** | Commande une zone sur un autre OpenSprinkler (IP + port + index de zone) |
| **Remote Station (OTC)** | Comme IP-Remote, mais via jeton OpenThings Cloud (entre appareils) |
| **GPIO** | Commande directement un pin GPIO (High/Low configurable) |
| **HTTP** | Envoie une requête HTTP GET lors de l’activation/désactivation de la zone |
| **HTTPS** | Comme HTTP, mais chiffré |

---

## Menu de pied de page

Le **menu de pied de page** (icône grille #️⃣, en bas à droite) offre un accès rapide aux actions fréquentes :

| Action | Raccourci clavier |
|--------|--------------------|
| Prévisualiser les programmes | `Alt+V` |
| Afficher les journaux | `Alt+L` |
| Modifier le report pluie | `Alt+D` |
| Mettre l’arrosage en pause | `Alt+U` |
| Lancer un programme unique | `Alt+R` |
| Modifier les programmes | `Alt+P` |
| Modifier les options | `Alt+O` |
| Arrêter toutes les zones | — |
| Afficher / masquer les zones désactivées | — |

> 💡 Sur ordinateur portable / de bureau, vous pouvez aussi ouvrir ce menu avec la touche `M`.

---

## Démarrer / arrêter une zone manuellement

**Démarrer** : appuyez sur la carte de la zone → saisissez la durée → confirmez.
Si une autre zone du **même groupe séquentiel** est en cours, une case **« Démarrer immédiatement »** apparaît.

Si des zones sont déjà en cours, une **option de planification** apparaît :

| Option | Comportement |
|--------|--------------|
| **Ajouter** | La zone est placée **après** les zones existantes dans la file d’attente. |
| **Placer au début** | La zone démarre **immédiatement**, toutes les autres sont **mises en pause** (puis reprises à la fin). |
| **Remplacer** | La zone démarre **immédiatement**, toutes les autres zones en cours sont **interrompues**. |

**Arrêter** : appuyez sur la carte de la zone en cours → confirmez.
S’il reste d’autres zones dans la file d’attente du même groupe, l’option **« Avancer les zones restantes »** apparaît.

---

## Report pluie

Via **Menu de pied de page → Modifier le report pluie**, définissez un report personnalisé (en heures).
Les zones concernées s’arrêtent immédiatement. Pour l’annuler : cliquez sur la barre d’état du bas ou mettez le report à `0`.

---

## Mise en pause de l’arrosage

Met en pause toutes les zones actives et en attente :

- Les zones en cours s’arrêtent immédiatement et reprennent à l’expiration du minuteur.
- Les programmes dont l’heure de démarrage tombe pendant la pause sont décalés.
- Le pied de page affiche l’**état de pause**.

Modifier ou annuler la pause : cliquez sur la barre d’état ou utilisez **Menu de pied de page → Modifier la pause**.

---

## Journaux (Logs)

OpenSprinkler enregistre : **activités des zones**, **reports pluie**, **événements capteurs**, **volumes de débit** et **modifications du niveau d’arrosage**.

Accès : **Menu de pied de page → Afficher les journaux** (`Alt+L`)

- **Onglet Options** : choisir la date de début et de fin (par défaut : 7 derniers jours).
- **Onglet Tableau** : vue tabulaire.

---

## Modifier les options

Via **Menu de pied de page → Modifier les options** (`Alt+O`), configurez tous les réglages du contrôleur. Vous trouverez une description détaillée de toutes les options dans [[fr/Optionen]].

---

## Programme unique (Run-Once)

**Menu de pied de page → Programme unique** (`Alt+R`) lance un programme **ponctuel** sans l’enregistrer durablement. Vous pouvez ici :

- **Charger des durées d’arrosage prédéfinies** depuis un programme existant
- Démarrer un **programme de test rapide**
- Ajuster manuellement la durée d’arrosage de chaque station
- Choisir si le **% d’arrosage** actuel doit être appliqué

Tous les attributs pertinents des zones sont appliqués (utiliser Master, groupe séquentiel, délai de station, réglage Master marche/arrêt).

Si des zones sont déjà en cours, une **option de planification** apparaît :

| Option | Comportement |
|--------|--------------|
| **Ajouter** | Le programme est exécuté **après** les zones existantes. |
| **Placer au début** | Le programme démarre **immédiatement**, les autres zones sont **mises en pause**. |
| **Remplacer** | Le programme démarre **immédiatement**, les autres zones en cours sont **interrompues**. |

> 💡 **Conseil – Démarrer un programme via les boutons du contrôleur :** maintenez **B3** jusqu’à ce que **« Run a Program »** s’affiche, naviguez avec **B3** parmi les programmes disponibles puis maintenez **B3** pour le lancer.

> 💡 **Conseil – Créer un programme manuel :** pour un programme qui ne s’exécute pas automatiquement mais reste disponible pour un lancement manuel, créez un programme et définissez-le sur **Désactivé**.

---

## Suite

- [[fr/Programme]] – Créer et gérer les programmes d’arrosage
- [[fr/Optionen]] – Toutes les options de réglage en détail
- [[fr/Benachrichtigungs-Ereignisse|Événements de notification]] – Événements de notification configurables
- [[fr/Installation]] – Matériel et câblage
- [[fr/Troubleshooting]] – Résoudre les problèmes

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Tickets](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
