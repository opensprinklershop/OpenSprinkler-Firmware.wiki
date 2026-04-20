# Mise à jour du firmware

> Gardez toujours le firmware à jour afin de bénéficier des nouvelles fonctions, des corrections de bugs et des améliorations de sécurité. OpenSprinkler v3.x prend en charge les mises à jour **Over-the-Air (OTA)** directement depuis le navigateur.

---

## Remarques importantes avant la mise à jour

> ⚠️ **Sauvegarde avant mise à jour** : exportez toujours votre configuration actuelle avant d’effectuer une mise à jour. Pour cela, ouvrez le menu latéral (☰) et choisissez **Exporter la configuration**.

### Types de version

| Type de mise à jour | Exemple | Impact |
|---------------------|---------|--------|
| **Mise à jour de version** (version principale) | `2.2.0` → `2.2.1` | Déclenche une **réinitialisation d’usine** – tous les réglages et programmes sont effacés ! |
| **Mise à jour de numéro de build** | `2.2.1(2)` → `2.2.1(4)` | Les réglages sont conservés – mise à jour sûre. |

> ⚠️ **Important** : une **mise à jour de version principale** (par ex. de 2.1.x à 2.2.x) efface tous les réglages, programmes et journaux. Sauvegardez auparavant !

---

## Déterminer la version du firmware et la version matérielle

**Via l’application / l’interface web :**

1. Ouvrez le menu latéral (☰ en haut à gauche ou balayez vers la droite).
2. Appuyez sur **À propos**.
3. Vous y trouverez : **version matérielle** (par ex. `v3.3`) et **version du firmware** (par ex. `2.2.1(3)`).

**Pendant le redémarrage :**

- Éteignez puis rallumez le contrôleur → la version matérielle et la version du firmware s’affichent brièvement sur le LCD.

**Comprendre les versions :**

| Version | Signification |
|---------|---------------|
| **Matériel** | Version physique (par ex. `v3.4`, `OSPi`). Ne peut être modifiée qu’en achetant un nouveau matériel. |
| **Firmware** | Logiciel sur le contrôleur (par ex. `2.2.1(3)`). Composé d’une version principale et d’un numéro de build. |
| **App** | Application mobile / interface web (par ex. `2.4.90`). Se met à jour automatiquement. |

---

## Mise à jour OTA pour OpenSprinkler v3.x

### Méthode 1 : mise à jour via l’interface web (recommandée)

1. Ouvrez le menu latéral (☰) → **À propos**.
2. Si un firmware plus récent est disponible, un **bouton de mise à jour** apparaît.
3. Cliquez sur **Mettre à jour** et suivez les instructions.
4. Le contrôleur télécharge le nouveau firmware puis redémarre.
5. Après le redémarrage, vérifiez le numéro de version (toujours dans **À propos**).

### Méthode 2 : téléverser manuellement un fichier de firmware

Si aucune mise à jour automatique n’est disponible ou si le contrôleur n’a pas accès à Internet :

1. Téléchargez le fichier de firmware actuel depuis [GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases) ou la [page d’upgrade](https://opensprinklershop.de/upgrade/).
2. Ouvrez l’interface web → menu latéral → **À propos** → **Téléverser un firmware**.
3. Sélectionnez le fichier `.bin` téléchargé et téléversez-le.
4. Le contrôleur redémarre automatiquement une fois le téléversement réussi.

---

## Mise à jour du firmware pour OpenSprinkler Pi (OSPi)

OSPi utilise des **mises à jour basées sur des scripts** via la ligne de commande :

```bash
# Aller dans le dossier du firmware
cd ~/OpenSprinkler-Firmware

# Arrêter le service en arrière-plan
sudo systemctl stop OpenSprinkler.service

# Sauvegarder l’état actuel (optionnel)
cd ~ && tar -czf opensprinkler_backup_$(date +%Y%m%d).tar.gz OpenSprinkler-Firmware/

# Mettre à jour le firmware
cd ~/OpenSprinkler-Firmware
git pull
sudo ./build.sh ospi

# Redémarrer le service
sudo systemctl start OpenSprinkler.service
```

---

## Dépannage de la mise à jour

### La mise à jour échoue / le contrôleur ne répond plus

1. **Attendre** : le processus de mise à jour peut parfois durer jusqu’à 5 minutes. Patientez, ne l’interrompez pas.
2. **Vérifier l’alimentation** : assurez-vous que le contrôleur est alimenté de manière stable.
3. **Essayer un redémarrage** : éteignez puis rallumez le contrôleur. Si le LCD s’allume et que le contrôleur démarre, la mise à jour a réussi.
4. **Problèmes de connexion** : si le navigateur n’arrive plus à se connecter, appuyez sur **B1** pour vérifier l’IP actuelle. Il se peut qu’elle ait changé.
5. **OTA via Ethernet** : si le Wi‑Fi est instable, utilisez le module Ethernet optionnel.

### Après une mise à jour, tous les réglages ont disparu

- C’est normal lors d’une **mise à jour de version principale**.
- Si vous avez créé une sauvegarde auparavant : menu latéral → **Importer la configuration** → sélectionnez le fichier enregistré.

### Page vide après la mise à jour

Cause possible : une ancienne version du firmware (<2.2.0) ne pouvait pas traiter les nouveaux formats de données météo. Solution : mettre à jour le firmware vers la dernière version. Étapes détaillées dans [[fr/Troubleshooting]].

### Mauvais paquet de firmware chargé

Si un fichier de firmware incompatible a été chargé par erreur :

- Pour les **contrôleurs basés sur ESP8266** : utilisez un firmware pour ESP8266 (pas ESP32).
- Pour **OSPi** : utilisez un firmware pour OSPi/Linux (pas Arduino/ESP).
- En cas de doute : effectuez une réinitialisation d’usine puis rechargez le bon firmware.

---

## CHANGELOG

Vous trouverez l’historique complet des versions dans [[fr/CHANGELOG]].

**Résumé des dernières modifications** (firmware 2.2.1) :

- Prise en charge d’OpenSprinkler v3.4 alimenté en DC avec USB-C et USB PD (Power Delivery).
- Fonctionnement préemptif pour les actions manuelles : options « Ajouter », « Insérer en tête », « Remplacer ».
- Backend GPIO OSPi : passage de `libgpio` à `lgpio` (compatible avec Raspbian Trixie).
- Mesure de courant plus stable via moyenne mobile exponentielle (EMA).
- URL du service météo plus flexible : prise en charge de http/https et de ports personnalisés.
- Pages statiques optimisées : pages d’accueil AP et de mise à jour du firmware compressées.

---

## Suite

- [[fr/CHANGELOG]] – Historique complet des versions
- [[fr/Troubleshooting]] – Résoudre les problèmes de mise à jour
- [[fr/FAQ]] – Questions fréquentes sur la mise à jour du firmware
