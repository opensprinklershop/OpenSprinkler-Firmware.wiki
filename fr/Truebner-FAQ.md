# Capteurs Truebner – FAQ & Dépannage

> Les capteurs Truebner se distinguent par une qualité exceptionnelle et sont généralement très fiables. Si un capteur ne fonctionne néanmoins pas comme prévu, ce n'est pas forcément un défaut.

---

## Causes fréquentes de dysfonctionnement

Dans presque tous les cas précédents, les causes suivantes étaient responsables :

- **Câble endommagé** – le câble a été endommagé lors de l'installation ou lors de travaux de jardinage, ou il y a de la corrosion aux contacts.  
  👉 Conseil pour la réparation/prolongation du câble : [Guide Truebner prolongation de câble](https://www.truebner.de/de/anleitung_kabelverlaengerung.php) *(Veuillez enfiler la gaine thermorétractable avant de souder !)*
- **Mauvaise variante d'interface** – les capteurs analogiques ne peuvent pas être lus numériquement et vice versa.
- **Mauvais logiciel** – le logiciel de lecture traite incorrectement les données de mesure.
- **Mauvais paramètres lors de la transmission de données** – pour les capteurs RS485, l'adresse de l'appareil et les paramètres de transmission doivent être correctement définis.
- **Mauvaise connexion** – le câblage ne correspond pas aux spécifications.
- **Mauvaise tension** – les capteurs analogiques nécessitent au moins 2 V de plus que la tension du signal (pour 0–10 V donc min. 12 V). Les capteurs RS485 nécessitent min. 5 V. Uniquement DC, pas AC !

---

## 1. Vérifier les problèmes de tension et de câble

### a) Extrémités de câble (tous types)

**Corrosion :** Vérifiez les extrémités de câble pour détecter des dommages ou de la corrosion. Si les extrémités ont été dans l'eau, le cuivre commence à se corroder (le cuivre devient noir), ce qui entraîne une résistance accrue. Coupez successivement les extrémités de câble jusqu'à ce que du cuivre intact soit à nouveau visible. Posez le câble dans une gaine de protection ou un conduit. Utilisez des [connecteurs de câble étanches](https://opensprinklershop.de/product/scotchlok-3m-314-wasserdichter-kabelverbinder/).

### b) Vérifier la variante d'interface

Tenez la surface de mesure verte du capteur contre la lumière. Vous verrez alors le marquage **SMT100 XYZ**, où XYZ correspond à la variante d'interface. *Modbus* et *ASCII/Text* sont tous deux RS485.

### c) Capteurs analogiques (SMT50 ainsi que toutes les versions analogiques de SMT100, Aquaflex et HT100)

1. Vérifiez le câblage et l'alimentation – une **source de tension DC** doit être utilisée.
2. Mesurez avec un **multimètre** la tension entre Marron (+V) et Blanc (GND) – la tension doit correspondre à la **tension d'alimentation**.
3. Mesurez ensuite Vert–Blanc (température) et Jaune–Blanc (humidité du sol). Ici, une tension inférieure à la tension d'alimentation doit être mesurable. Insérez éventuellement le capteur dans un verre d'eau pour que l'humidité du sol soit mesurable.
4. Si aucune tension n'est mesurable, le câble est probablement endommagé.
5. Dans tous les autres cas : continuez avec la section 2.

### d) Capteurs numériques (SMT100 RS485 Modbus / TBus / ASCII, LV, TTL, SDI)

1. Vérifiez le câblage et l'alimentation – une **source de tension DC** doit être utilisée.
2. Mesurez avec un **multimètre** la tension entre Marron (+V) et Blanc (GND) – celle-ci doit correspondre à la **tension d'alimentation**.
3. **RS-485 :** Si un adaptateur USB-RS-485 est disponible, téléchargez le [logiciel Modbus Truebner](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip) et essayez de lire les données avec. Si cela fonctionne parfaitement, le capteur est en ordre.
4. Sinon : Notez les **valeurs brutes** via votre logiciel existant.
5. Les valeurs de mesure brutes doivent être converties. Lisez sur la [page de support Truebner](https://www.truebner.de/de/smt100.php) comment effectuer le **calcul**. Aquaflex et HT100 se calculent de manière analogue au SMT100.
6. Si les valeurs de mesure ne correspondent pas ou si le capteur ne réagit plus du tout, continuez avec la section 2.

---

## 2. Préparation pour le support Truebner

Avant d'envoyer le capteur, certaines **données de contrôle** sont nécessaires :

1. Avez-vous pris en compte les **instructions** ci-dessus ?
2. Créez des **photos** de votre installation et de la connexion de l'appareil.
3. Utilisez-vous des **distributeurs** ? Si oui, lesquels et comment sont-ils connectés ?
4. Notez pour les **adaptateurs/contrôleurs** (les appareils auxquels les capteurs sont connectés) le nom et le type.
5. Notez les **valeurs de tension** mesurées.
6. Cela a-t-il déjà fonctionné, ou s'agit-il d'une nouvelle **configuration** ?
7. En cas de valeurs incorrectes : Expliquez quelle valeur n'est pas correcte et ce que vous attendriez.

📧 Envoyez ces informations à : **support@opensprinklershop.de**

---

## Liens complémentaires

- [Page produit & documentation Truebner SMT100](https://www.truebner.de/de/smt100.php)
- [Modbus Tool (Téléchargement)](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip)
- [Guide prolongation de câble](https://www.truebner.de/de/anleitung_kabelverlaengerung.php)
- [Capteurs Truebner dans la boutique](https://opensprinklershop.de)
- [[fr/Modbus-Sensoren|Configurer les capteurs Modbus dans OpenSprinkler]]
