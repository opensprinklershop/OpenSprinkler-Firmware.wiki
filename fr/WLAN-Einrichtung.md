# Configuration Wi‑Fi

## Configuration initiale via point d’accès

Au premier démarrage (ou après une réinitialisation d’usine), OpenSprinkler démarre en **mode AP** :

1. Le réseau Wi‑Fi **`OS_xxxxxxx`** apparaît dans la liste des réseaux
2. Connectez-vous à ce réseau
3. Ouvrez le navigateur → `192.168.4.1`
4. Saisissez la SSID et le mot de passe de votre réseau domestique
5. Cliquez sur **« Connecter »**

Après une connexion réussie :
- Le contrôleur redémarre en mode station
- Affichez l’adresse IP avec la touche **B1**
- Accédez-y via `http://<adresse-ip>`

---

## Ethernet filaire

Disponible en accessoire optionnel à partir d’OpenSprinkler v3.2 :

1. Connectez le câble ruban du module Ethernet (détrompé)
2. Branchez le câble RJ45
3. Raccordez le module **avant** la mise sous tension
4. Le contrôleur détecte automatiquement le module

---

## Réinitialiser le Wi‑Fi

1. Appuyez simultanément sur **B3 + B2**
2. « Réinitialiser en mode AP ? » s’affiche
3. Confirmez avec **B3** → configurez un nouveau Wi‑Fi

---

## Configurer une IP statique

**Recommandé :** utilisez une réservation DHCP sur le routeur (adresse MAC → IP fixe).

**Alternative :** dans les options OpenSprinkler, désactivez DHCP et saisissez manuellement l’IP/la passerelle/le DNS.

---

## Remarques

| Sujet | Info |
|-------|------|
| Fréquence Wi‑Fi | Uniquement **2,4 GHz** (pas de 5 GHz) |
| WPA2/WPA3 | Pris en charge |
| SSID masquée | Prise en charge |

---

## Suite : [[fr/Bedienoberfläche]] | [[fr/Optionen]] | [[fr/Firmware-Update]]
