# Dépannage (Troubleshooting)

> Cette page contient les étapes de dépannage les plus courantes. Pour une assistance technique supplémentaire, visitez le [portail de support](https://support.openthings.io) ou le [forum communautaire](https://opensprinkler.com/forums/). Avant une demande de support, veuillez lire la [[FR-FAQ]] et les problèmes courants sur cette page.

---

## Déterminer la version du matériel et du firmware

Avant de rechercher de l'assistance, vous devez connaître la version matérielle et du firmware de votre OpenSprinkler.

**Trouver la version matérielle :**
- **App/Interface Web** : Ouvrir le menu latéral (☰) → **À propos**.
- **Au redémarrage** : Éteignez et rallumez brièvement le contrôleur – la version matérielle est affichée brièvement sur l'écran LCD au démarrage.
- **Autocollant** : Au dos du boîtier se trouve souvent un autocollant avec la version.

**Trouver la version du firmware :**
- **App/Interface Web** : Menu latéral (☰) → **À propos** → La version du firmware y est indiquée.
- **Au redémarrage** : La version du firmware est affichée brièvement sur l'écran LCD au démarrage.

**Comprendre les versions :**

| Terme | Exemple | Description |
|---------|---------|-------------|
| **Matériel** | `v3.3`, `OSPi` | Version physique ; ne peut être modifiée qu'avec un nouveau contrôleur. |
| **Firmware** | `2.2.1(3)` | Logiciel sur le contrôleur ; composé de la version à points et du numéro de build. |
| **App** | `2.4.90` | Application mobile / Interface Web ; se met à jour automatiquement. |

---

## Câblage et électrovannes

### Mesurer la résistance de la vanne (test de résistance de solénoïde)

Avant d'allumer le système pour la première fois, effectuez un **test de résistance**. Pour cela, vous avez besoin d'un **multimètre** en mode de mesure de résistance (Ω).

1. Éteignez le système. Ne jamais mesurer la résistance lorsque le système est allumé !
2. Mesurez la résistance entre **le conducteur COM** et **chaque conducteur de zone** individuellement.
3. Vérifiez les résultats :

| Valeur mesurée | Signification |
|----------|-----------|
| **20–60 Ω** | Normal – vanne standard 24VAC |
| **~0 Ω** | Court-circuit – vanne défectueuse ou défaut de câble |
| **>1000 Ω** | Vanne grillée ou câble interrompu |
| **4–10 Ω** | Probablement une vanne Latch – vérifiez l'inscription « Latch/Latching » sur la vanne |

---

### Tension AC entre COM et zone même si zone éteinte

Si aucun consommateur (électrovanne) n'est connecté, la mesure d'une **tension parasite** est normale – même si aucune zone n'est activée. Ce n'est **pas une erreur du contrôleur**. La tension parasite disparaît dès que les vannes sont connectées.

---

### Plusieurs zones s'activent immédiatement à la mise sous tension

Probablement un **adaptateur DC** a été utilisé sur un **modèle AC**. Les modèles AC nécessitent un **adaptateur courant alternatif** (24VAC). Vérifiez l'autocollant sur l'adaptateur : la tension de sortie doit être indiquée comme **24V AC**. En cas de doute, mesurez avec un multimètre.

---

### Les zones s'activent mais ne s'éteignent pas (uniquement par coupure d'alimentation)

Même cause : **adaptateur DC** utilisé sur un **modèle AC**. Changez l'adaptateur.

---

### Aucune zone ne s'active / Consommation de courant très faible (<100 mA)

- Vérifiez si le contrôleur est allumé (écran LCD actif ?). Si non : vérifiez l'adaptateur secteur avec un multimètre.
- **Vérifiez le conducteur COM** : Un conducteur COM lâche ou défectueux empêche la commutation de toutes les zones.
- **Vérifiez le fusible** : Débranchez l'alimentation, ouvrez le boîtier, vérifiez le fusible (en bas à gauche sur la carte). Un fusible grillé indique un court-circuit.
- Test de résistance immédiat recommandé !

---

### Certaines zones fonctionnent, d'autres pas

Effectuez d'abord le test de résistance du solénoïde. En cas de valeurs de résistance normales : Ouvrez le boîtier, photographiez la carte pour détecter des dommages (points de brûlure, décolorations, composants gonflés). Ouvrez un ticket de support avec photo.

---

## Alimentation électrique et extensions

### Le contrôleur ne démarre pas

1. **Tout débrancher** : Débranchez l'alimentation, retirez tous les périphériques (extensions, module Ethernet, capteurs).
2. **Vérifiez l'adaptateur secteur** : Vérifiez avec un multimètre. L'adaptateur 24VAC devrait sortir ~24–30 VAC ; l'adaptateur 7,5VDC devrait sortir 7,5 VDC. Si 0 ou valeur très faible : remplacez l'adaptateur.
3. **Inspection visuelle** : Ouvrez le boîtier, vérifiez le fusible et les dommages visibles.
4. **Contactez le support** : Si l'adaptateur est correct et aucun dommage visible – branchez l'alimentation (sans périphériques), décrivez le problème et joignez une photo claire de la carte.

---

### Après connexion de la carte d'extension, le contrôleur ne démarre plus

Cela se produit lorsque la carte d'extension a été accidentellement branchée dans la **prise du module Ethernet** au lieu de la **prise d'extension**.

**Débranchez immédiatement l'alimentation**, retirez la carte d'extension et insérez-la dans la bonne prise (étiquetée « Expander »).

![Prise Expander vs. Ethernet](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

---

### La carte d'extension n'est pas reconnue par le contrôleur

![Détection d'extension dans l'interface Web](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

1. **Vérifiez la connexion** : La carte est-elle dans le bon port (voir ci-dessus) ?
2. **Redémarrez le contrôleur** : Permet une nouvelle détection.
3. **Vérifiez dans l'interface** : **Modifier les options → Gestion des zones → Nombre de zones** :
   - Plus de 8 zones disponibles = L'extension a été détectée. Sélectionnez le nombre de zones souhaité dans le menu déroulant.
   - Toujours 8 = Câble ou carte d'extension défectueux → Ouvrez un ticket de support avec demande d'échange.

---

### Carte d'extension détectée, mais les zones ne fonctionnent pas

1. **Confirmez la détection** (voir ci-dessus).
2. **Vérifiez le conducteur COM** : Toutes les zones (même sur les extensions) nécessitent un conducteur COM commun à la **borne COM du contrôleur principal**.
3. **Effectuez le test de résistance du solénoïde**.
4. **Testez les zones sur le contrôleur principal** : Si les 8 premières zones montrent le même problème, c'est probablement un fusible défectueux ou le conducteur COM. Sinon, c'est un problème spécifique à l'extension.

---

### Connecter plusieurs extensions

1. **Éteignez le contrôleur** (toujours avant de modifier les extensions).
2. **Chaînez les extensions** : Utilisez le câble ruban fourni.
3. **Définissez un index DIP unique** : Chaque carte **doit** avoir un index unique (1–4). En cas d'index double, le contrôleur ne peut pas distinguer les cartes.
4. **Allumez et vérifiez** : Toutes les extensions devraient être détectées.

---

## Réinitialisation et configuration

### Mot de passe d'appareil par défaut

Après une réinitialisation d'usine, le mot de passe par défaut est `opendoor`. Il n'y a **pas de nom d'utilisateur**. C'est le mot de passe pour la page d'accueil OpenSprinkler – pas votre connexion opensprinkler.com ou votre mot de passe Wi-Fi.

> 🔒 Pour des raisons de sécurité, définissez immédiatement un nouveau mot de passe après la première connexion !

---

### Mot de passe oublié – Restaurer l'accès au contrôleur

1. Redémarrez le contrôleur.
2. Dès que le **logo OpenSprinkler** apparaît, **maintenez B3 enfoncé** jusqu'à ce que « **Options de configuration** » s'affiche.
3. Appuyez plusieurs fois sur **B3** jusqu'à ce que « **Ignorer le mot de passe** » apparaisse. Appuyez sur **B1** ou **B2** pour sélectionner **Oui**.
4. **Maintenez B3 enfoncé** jusqu'à ce que le contrôleur redémarre.
5. Vous pouvez maintenant vous connecter avec n'importe quel mot de passe (ou vide).
6. Consigne de sécurité : Définissez immédiatement un nouveau mot de passe et remettez « Ignorer le mot de passe » sur **Non**.

---

### Réinitialiser le Wi-Fi après changement de routeur/SSID/mot de passe

**Réinitialiser en mode AP** : Maintenez **B3**, puis appuyez sur **B2** dans les 1–2 secondes (comme `Ctrl+C`). Confirmez. Le contrôleur démarre en mode AP. Suivez ensuite [[FR-WLAN-Einrichtung]] dans le guide de démarrage rapide.

Si cela ne fonctionne pas : Effectuez une réinitialisation d'usine (voir ci-dessous).

---

### Effectuer une réinitialisation d'usine

> ⚠️ Une réinitialisation d'usine supprime tous les programmes, paramètres, journaux et données. Si vous avez encore accès, **exportez la configuration** au préalable (menu latéral).

**OpenSprinkler v3.x :**
1. Redémarrez le contrôleur ; dès que le **logo OpenSprinkler** apparaît, **maintenez B1 enfoncé** jusqu'à ce que « **Factory Reset ?** » apparaisse.
2. Confirmez la réponse sur **Oui**.
3. **Maintenez B3 enfoncé** jusqu'à ce que le contrôleur redémarre.
4. Après la réinitialisation : Mot de passe par défaut `opendoor`, Wi-Fi en mode AP.

**OSPi :**
1. Ouvrez le terminal : `cd ~/OpenSprinkler-Firmware`
2. `sudo rm -f done.dat`
3. Redémarrez le Pi.

---

### Sauvegarder la configuration

Des exports réguliers facilitent la restauration après des mises à jour ou des réinitialisations.

**Accès normal** :  
Menu latéral (☰) → **Exporter la configuration** → Enregistrez le fichier.

**Pas d'accès normal (problème de page blanche)** :  
Accédez à `/ja` : Ouvrez `http://<IP>/ja` dans le navigateur et enregistrez le contenu JSON.

---

## Wi-Fi et réseau

### Problèmes de connexion Wi-Fi

Si votre OpenSprinkler v3.x ne peut pas se connecter à votre Wi-Fi, vérifiez :

1. **Vérifiez le mode** : Le contrôleur est-il toujours en **mode AP** ? (L'écran LCD affiche 4 lignes, point clignotant rapide). Si oui : Suivez la configuration Wi-Fi du guide de démarrage rapide.
2. **Routeur/SSID/Mot de passe modifié ?** Effectuez une [[FR-Schnellstart#étape-7--réinitialisation-wi-fi-si-nécessaire|réinitialisation Wi-Fi]].
3. **Liste de compatibilité du routeur** (ESP8266/ESP32 nécessite) :

| Paramètre | Recommandation |
|-------------|-----------|
| **Bande de fréquence** | Uniquement **2,4 GHz** (pas de 5 GHz !). Utilisez des SSID différents pour 2,4 et 5 GHz. |
| **Sécurité** | **WPA2-PSK (AES)** ou WPA2/WPA mixte. **Évitez WPA3 uniquement et Enterprise**. |
| **Mode radio** | Réglez 2,4 GHz sur mode Wi-Fi **b/g/n (pas de ax)**. |
| **Largeur de canal** | **20 MHz** ; de préférence canal **1, 6 ou 11**. |
| **Band-Steering** | **Désactiver** (Smart Connect / Band-Steering désactivé). |
| **PMF/802.11w** | Réglez sur **Optionnel** (pas « Requis »). |
| **Isolation AP** | **Désactiver** (Isolation client, filtrage MAC, portail captif désactivés). |
| **Mode hérité** | **Activer** le mode hérité 2,4 GHz, **désactiver** WMM et Airtime-Fairness. |

4. **Dépannage supplémentaire** : Si les problèmes persistent :
   - Testez avec un autre Wi-Fi (p. ex. point d'accès Wi-Fi depuis smartphone, 2,4 GHz).
   - Recherchez sur Google votre modèle de routeur + « ESP8266 » pour des problèmes de compatibilité connus.
5. **Utilisez le module LAN** : Le [module Ethernet](https://opensprinkler.com/product/wired_ethernet/) optionnel contourne complètement le Wi-Fi.

---

### Problèmes de connexion LAN (Ethernet filaire)

1. **Vérifiez les LED** : Sur le connecteur RJ-45 : une LED devrait être allumée en permanence (Link), l'autre clignote (Traffic). Si non : essayez un autre câble et un autre port routeur/commutateur.
2. **Désactivez PoE** : OpenSprinkler n'est **pas compatible PoE**. Désactivez PoE sur le port concerné dans le routeur.
3. **Paramètre DHCP** : Laissez DHCP activé ; utilisez la **réservation DHCP** (IP vers MAC) dans le routeur pour une attribution IP fixe. En cas d'IP statique : IP passerelle, DNS et masque de sous-réseau tous correctement et compatiblement définis.
4. **Utilisez un routeur dédié** : En cas de réseau très chargé, un routeur dédié pour OpenSprinkler peut aider.
5. **Programme de redémarrage automatique** : Si le contrôleur se connecte initialement mais perd la connexion, un programme de redémarrage quotidien peut aider (`:>reboot`).

---

### L'accès local fonctionne, mais pas l'accès à distance

L'accès à distance nécessite un **token OpenThings Cloud (OTC)**.

Vérifiez : Menu latéral → **Diagnostic système** → Le statut OTC doit être **Connecté**.

Dans l'application OpenSprinkler : Utilisez le token OTC au lieu de l'adresse IP.

---

## Interface, application, heure et LCD

### Page blanche lors de l'ouverture du contrôleur

1. **Firmware trop ancien** : Version du firmware antérieure à `2.2.0` ? Mettez à jour vers la dernière version.
2. **Vérifiez les erreurs** : Ouvrez un navigateur de bureau → Activez la **console de développement** (p. ex. Chrome : F12 → Console). Ouvrez la page d'accueil du contrôleur et notez les erreurs.
3. **Réinitialisez la source de l'interface** : Si une interface personnalisée est utilisée : Accédez à `http://<ip>/su` et réinitialisez **UI Source** sur la valeur par défaut.
4. **Test API** : Ouvrez `http://<ip>/ja` dans le navigateur. Si **INVALID JSON** apparaît : les données enregistrées sont corrompues.
5. **Réparez la corruption** : Vérifiez les données JSON (utilisez un validateur JSON), corrigez le champ défectueux et importez le fichier `.json` réparé comme configuration.
6. **Réinitialisation d'usine** : Si les données ne sont pas réparables, effectuez une réinitialisation d'usine.

---

### Les modifications de programme ne sont pas enregistrées

Généralement un problème avec les versions de firmware plus anciennes. Mettez à jour le firmware vers la dernière version.

---

### Heure incorrecte

OpenSprinkler obtient l'heure automatiquement à partir des **données de localisation** (fuseau horaire) et **NTP** (heure réseau).

1. **Vérifiez la localisation et Internet** :
   - **Modifier les options → Localisation** correctement saisi ?
   - En cas d'IP statique : IP passerelle, DNS et masque de sous-réseau corrects ?
   - Le contrôleur a-t-il accès à Internet (pas de blocage pare-feu) ?
2. **Réglez manuellement le fuseau horaire** (si nécessaire) :
   - Effacez le champ de localisation (symbole X) → Le menu déroulant du fuseau horaire devient éditable.
3. **Vérifiez les paramètres NTP** :
   - **Modifier les options → Avancé → Synchro NTP** activé ?
   - Serveur NTP `0.0.0.0` = automatique (recommandé).
4. **Pas d'Internet ? Réglez l'heure manuellement** :
   - **Désactivez la synchro NTP** → **Heure de l'appareil** devient éditable. Réglez manuellement.

---

### La zone fonctionne même si délai de pluie ou capteur de pluie actif

La zone a probablement l'attribut **« Ignorer la pluie »** ou **« Ignorer le capteur »** activé. Appuyez sur l'icône ⚙️ à côté du nom de la zone → La boîte de dialogue d'attribut s'ouvre.

---

### Le programme ne fonctionne pas comme prévu

- Le programme est-il **activé** ?
- **L'heure de l'appareil** est-elle correcte ?
- Y a-t-il un **délai de pluie** actif ou un **capteur de pluie actif** ?
- **« Utiliser la correction météo »** est-il activé et le **niveau d'irrigation 0%** ?
- Activez les notifications (e-mail, MQTT ou IFTTT) → Événement **Démarrage du programme** – Vous serez informé lorsqu'un programme est ignoré en raison d'un niveau d'irrigation de 0% ou d'une restriction météo active.

---

### L'écran LCD ne fonctionne pas / Remplacement

**Sous garantie** (achat dans l'année) : Ouvrez un ticket de support, demandez un remplacement gratuit.

**Hors garantie** : Recherchez un remplacement sur [Amazon](https://www.amazon.com) ou [AliExpress](https://www.aliexpress.com). Pour OpenSprinkler v3.x et OSPi v2.x : recherchez `"I2C OLED 0.96"` (numéro de pièce `SSD1315` ou `SSD1306`). **L'ordre des broches doit être `GND, VCC, SCL, SDA`** (type le plus courant). N'utilisez pas `VCC, GND, SCL, SDA` !

Remplacement : Éteignez le contrôleur, ouvrez le boîtier, retirez délicatement l'écran LCD existant, insérez le nouvel écran LCD, allumez et testez.

---

## Problèmes spécifiques à OSPi

### Erreurs de compilation

Le firmware OpenSprinkler se compile sur un Raspberry Pi OS moderne (Debian Bullseye/Bookworm/Trixie). La plupart des erreurs proviennent d'un OS/toolchain obsolète. **Mettre à jour Raspberry Pi OS** devrait corriger les erreurs. Si les problèmes persistent : recherchez le message d'erreur sur Google.

---

### Erreurs GPIO

Si le firmware fonctionne mais que des erreurs GPIO se produisent :

- **Problème de permissions** : Exécutez en tant que root (`sudo ...`) ou libérez les périphériques GPIO pour l'utilisateur.
- Dans Docker : Ajoutez le paramètre `--privileged` ou mappez les périphériques GPIO.

---

### Problèmes d'alimentation avec OSPi

1. **Éteignez OSPi**, retirez les périphériques, déconnectez le RPi de l'OSPi.
2. **Alimentez le RPi directement via USB** : S'il démarre normalement et que le Wi-Fi est stable, le problème vient de l'OSPi.
3. **Vérifiez l'adaptateur secteur** : Multimètre sur l'adaptateur 24VAC → devrait sortir ~24–30 VAC.
4. **Vérifiez le court-circuit** : Mesurez la résistance entre **+5V/VIN** et **GND** (pointe de mesure rouge sur +5V, noire sur GND). Devrait se stabiliser à >4,5 kΩ. Si <4 kΩ, il y a un court-circuit.
5. **Inspection visuelle** : Vérifiez le fusible et les dommages visibles.
6. **Vérifiez le rail +5V** : Adaptateur correct, pas de court-circuit, pas de dommage visible ? Laissez le RPi déconnecté, branchez l'alimentation → La LED sur OSPi devrait s'allumer, la tension DC entre +5V et GND devrait être ~5,0 V.
7. **Consommation de courant du RPi** : Si tous les tests réussis – reconnectez le RPi, allumez. Si le problème persiste : Le RPi tire trop de courant. Alimentez le RPi en plus via USB. Particulièrement RPi 4 & 5 nécessitent une alimentation supplémentaire.

---

### Réinitialisation d'usine pour OSPi

```bash
cd ~/OpenSprinkler-Firmware
sudo rm -f done.dat
sudo reboot
```

Alternativement : supprimez tout le dossier et réinstallez le firmware.

---

### Activer les messages de débogage

```bash
cd ~/OpenSprinkler-Firmware
sudo systemctl stop OpenSprinkler.service
# Dans defines.h : décommentez #define ENABLE_DEBUG
sudo ./build.sh ospi
sudo ./OpenSprinkler  # Exécutez au premier plan → Les messages de débogage apparaissent
# Après débogage : restaurez defines.h, reconstruisez, redémarrez le service
sudo systemctl start OpenSprinkler.service
```

---

## Suite

- [[FR-FAQ]] – Questions et réponses fréquentes
- [[FR-Installation]] – Matériel et câblage
- [[FR-Firmware-Update]] – Guide de mise à jour OTA
- [Portail de support](https://support.openthings.io) – Support officiel
