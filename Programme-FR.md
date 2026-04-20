# Programmes d’arrosage

> OpenSprinkler prend en charge jusqu’à **40 programmes**. Chaque programme peut être configuré individuellement avec des planifications, des durées par zone, des corrections météo et des répétitions.

---

## Gérer les programmes

Accès via **Menu de pied de page → Modifier les programmes** (`Alt+P`).

Depuis cet écran, vous pouvez :
- **Ajouter** (➕ en haut à droite)
- **Modifier** (appuyer sur le programme)
- **Copier** (icône de copie)
- **Supprimer** (icône de suppression)
- **Démarrer manuellement** (icône lecture)
- **Réorganiser** (icône flèche ⬆️)

---

## Paramètres du programme

### Réglages de base

| Paramètre | Description |
|-----------|-------------|
| **Nom du programme** | Jusqu’à 32 caractères. Les annotations sont prises en charge (voir ci-dessous). |
| **Activé** | Activer / désactiver le programme sans le supprimer. |
| **Utiliser la correction météo** | Appliquer les ajustements basés sur la météo : niveau d’arrosage actuel (%), restrictions météo et moyenne sur plusieurs jours (uniquement pour les programmes à intervalle). |
| **Activer la plage de dates** | Limiter le fonctionnement du programme à une plage de dates. Exemples : `05/15–09/15` (15 mai au 15 sept.) ; `11/10–02/20` (10 nov. au 20 fév. de l’année suivante). |
| **Heure de démarrage** | Première heure de démarrage (par ex. `8:15`). Prend également en charge le **lever / coucher du soleil** avec décalage optionnel. |

---

### Types de programme

| Type | Description |
|------|-------------|
| **Hebdomadaire** | S’exécute les **jours de semaine** sélectionnés. |
| **Intervalle** | S’exécute **tous les N jours** (1–128). Avec « Commence dans » : décalage par rapport à aujourd’hui (0 = aujourd’hui, 1 = demain, etc.). La moyenne sur plusieurs jours de la correction météo s’applique à ce type. |
| **Unique** | Programme ponctuel qui se **supprime automatiquement** après exécution. |
| **Mensuel** | S’exécute un jour déterminé **chaque mois** (1 = 1er jour, 0 = dernier jour). |
| **Jours impairs** | S’exécute uniquement les jours impairs (ignore le 31 et le 29 février). |
| **Jours pairs** | S’exécute uniquement les jours pairs. |

---

### Durées des zones

Durée par zone, de **1 seconde à 64 800 secondes (18 heures)**.

Prend aussi en charge l’utilisation de **lever du soleil à coucher du soleil** ou **coucher du soleil à lever du soleil** comme durée.

---

### Heures de démarrage supplémentaires

| Option | Description |
|--------|-------------|
| **Fixe** | Jusqu’à 3 cycles supplémentaires à des heures quelconques de la journée. |
| **Répétitif** | Répétition à intervalles réguliers (par ex. toutes les 45 minutes pour 8 cycles supplémentaires). Utile pour la stratégie « cycle and soak » lors d’arrosages longs. Peut se prolonger après minuit. |

---

## Aperçu des programmes

Via **Menu de pied de page → Prévisualiser les programmes** (`Alt+V`), tous les programmes peuvent être visualisés.

- **Planning du jour** affiché par défaut ; utilisez ⬅️/➡️ pour parcourir d’autres jours.
- **Heure actuelle** représentée par une ligne verticale rose. Zoom et déplacement possibles.
- **Barres colorées** indiquant les durées et le nom du programme ; appuyer sur une barre ouvre l’éditeur du programme.

**Précision de la simulation** : l’aperçu utilise la même logique de planification que le firmware et tient compte des zones maître, du délai entre zones, des ajustements marche/arrêt maître et des groupes séquentiels.

**Météo et événements dynamiques** :
- Le report pluie et les capteurs sont ignorés (car dépendants de conditions en temps réel).
- Les programmes avec « Utiliser la correction météo » sont mis à l’échelle selon le niveau d’arrosage actuel :
  - **Manuel** : le même % s’applique à tous les jours de l’aperçu.
  - **Zimmerman/ETo** : le % actuel ne s’applique qu’à aujourd’hui ; tous les autres jours sont supposés à 100 %.
  - Les restrictions météo et moyennes sur plusieurs jours ne s’appliquent qu’au planning du jour.

---

## Annotations dans les noms de programme

### Annotations d’ordre

Par défaut, un programme exécute les zones par index croissant. Ajoutez `>` suivi d’une lettre au nom du programme pour modifier cet ordre :

| Abréviation | Ordre |
|-------------|-------|
| `>I` | Décroissant par index de zone |
| `>n` | Croissant par nom de zone |
| `>N` | Décroissant par nom de zone |
| `>r` | Ordre aléatoire |
| `>a` | Alternance croissant/décroissant par index |
| `>A` | Alternance décroissant/croissant par index |
| `>t` | Alternance croissant/décroissant par nom |
| `>T` | Alternance décroissant/croissant par nom |

**Exemple** : un programme nommé `Jardin d’été >t` s’exécute la première fois par ordre alphabétique croissant, la fois suivante en ordre décroissant, puis alterne ainsi.

### Annotations de redémarrage

Des noms de programme spéciaux déclenchent des redémarrages automatiques :

| Nom | Action |
|-----|--------|
| `:>reboot` | Redémarrer lorsque le contrôleur est au repos (aucune zone active). |
| `:>reboot_now` | Redémarrage immédiat, indépendamment des zones en cours. |

Les deux actions sont retardées de **une minute après l’heure de démarrage planifiée**. Le programme doit contenir au moins une zone avec une durée non nulle (mais elle ne sera pas réellement exécutée).

**Exemple** : un programme nommé `:>reboot` lancé tous les jours à `2:00` → le contrôleur redémarre chaque jour à 2 h.

---

## Correction météo

### Méthodes d’ajustement

| Méthode | Description |
|---------|-------------|
| **Manuel** (par défaut) | Régler manuellement le niveau d’arrosage (%). |
| **Zimmerman** | Calcul automatique basé sur la température, l’humidité de l’air et les précipitations. |
| **ETo (évapotranspiration)** | Calcul basé sur la mesure de l’évaporation. |
| **Personnalisé** | Script météo personnalisé. |

### Restrictions météo

Disponibles pour toutes les méthodes d’ajustement (y compris Manuel) :

| Restriction | Description |
|-------------|-------------|
| **Pluie** | Ignorer l’arrosage si les précipitations totales prévues dépassent la valeur définie sur N jours (par ex. 12,7 mm dans les 3 prochains jours). La valeur 0 désactive cette règle. |
| **Température** | Ignorer l’arrosage si la température actuelle est inférieure à la valeur définie (par ex. 10 °C). La valeur -40 désactive cette règle. |
| **Règle Californie** | Ancienne règle : ignorer l’arrosage si >2,54 mm de pluie sont tombés au cours des 48 dernières heures. |

### Fournisseurs de données météo

| Fournisseur | Particularité |
|-------------|---------------|
| **Apple** (par défaut) | Mondial, prévisions sur 10 jours |
| **OpenMeteo** | Open source, mondial |
| **AccuWeather** | Clé API requise |
| **Weather Underground (WU)** | Clé API + emplacement PWS requis |
| **DWD** | Allemagne uniquement |

---

## Groupes séquentiels et fonctionnement parallèle

OpenSprinkler prend en charge à la fois le fonctionnement **séquentiel** et **parallèle** des zones :

| Groupe | Comportement |
|--------|--------------|
| **Groupe A** (par défaut) | Toutes les zones du groupe A s’exécutent les unes après les autres |
| **Groupes A–D** | Les zones de groupes différents fonctionnent en même temps |
| **Parallèle (P)** | La zone fonctionne indépendamment de toutes les autres zones |

**Exemple** : zones 1–3 dans le groupe A, zones 4–6 dans le groupe B → les groupes A et B peuvent arroser simultanément.

> 💡 **Remarque pour les anciens firmwares** : les versions précédentes utilisaient un simple indicateur « Séquentiel ». Celui-ci a été remplacé par le système multi-groupes, plus flexible.

---

## Programme unique (Run-Once)

**Menu de pied de page → Programme unique** (`Alt+R`) :

- Charger les durées depuis un programme existant ou les saisir manuellement.
- Tous les attributs pertinents des zones sont appliqués (Master, groupe séquentiel, etc.).
- Option : appliquer le niveau d’arrosage (%) actuel.
- Si le programme est configuré comme **Répété**, le système crée automatiquement un programme unique.
- **Options de planification** si des zones sont déjà en cours :
  - **Ajouter** : exécuter après les zones existantes.
  - **Insérer en tête** : exécuter maintenant et mettre les autres en pause.
  - **Remplacer** : exécuter maintenant et interrompre les autres.

### Démarrer un programme via les boutons

Les programmes peuvent aussi être lancés sans Wi‑Fi via les boutons du contrôleur :

1. **Maintenez B3** jusqu’à ce que « **Démarrer un programme** » apparaisse.
2. Appuyez plusieurs fois sur **B3** pour faire défiler les programmes disponibles.
3. **Maintenez B3** pour lancer le programme sélectionné.

### Créer un programme manuel

Pour créer un programme qui ne s’exécute jamais automatiquement mais peut être lancé manuellement :

Créez un nouveau programme et réglez-le sur **Désactivé**. Il restera disponible pour les lancements manuels et les programmes uniques.

---

## Suite

- [[Bedienoberfläche-FR]] – Interface web et commande des zones
- [[Optionen-FR]] – Réglages météo et toutes les options
- [[FAQ-FR]] – Questions fréquentes sur les programmes
