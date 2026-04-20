# Comment ça fonctionne – Arroser automatiquement avec OpenSprinkler

> Oubliez l’arrosage quotidien ! OpenSprinkler gère l’irrigation de façon entièrement automatique – pilotée par la météo, contrôlable de partout et parfaitement adaptée à votre jardin.

---

## En un coup d’œil

| | |
|---|---|
| 🌦️ **Piloté par la météo** | Moins d’arrosage quand il pleut, plus quand il fait chaud – entièrement automatique |
| 📱 **Contrôle via l’application** | Pilotez à tout moment et de n’importe où depuis votre smartphone |
| 💧 **Économie d’eau** | Jusqu’à 50 % de consommation d’eau en moins grâce à un dosage précis |
| 🔧 **Mise à niveau facile** | Fonctionne avec les vannes et conduites existantes |
| 🏖️ **Sérénité pendant les vacances** | Vos plantes sont parfaitement entretenues, même sans vous |

---

## Où peut-on utiliser OpenSprinkler ?

De la terrasse à l’agriculture, OpenSprinkler s’adapte à vos besoins.

### 🏡 Jardin & pelouse
Arroseurs de pelouse, lignes goutte-à-goutte et arrosage des massifs peuvent être pilotés indépendamment sur plusieurs zones. Idéal pour les grands jardins avec différents espaces de plantation.

### 🌱 Bac surélevé & potager
Les légumes ont besoin d’un arrosage régulier, surtout en été. OpenSprinkler alimente votre potager ou votre bac surélevé chaque jour au bon moment, même si vous n’êtes pas chez vous.

### 🌡️ Serre
Une serre a son propre microclimat. Avec OpenSprinkler et un [[FR-Modbus-Sensoren|capteur d’humidité du sol]], vous pouvez adapter l’irrigation précisément à vos plantes, indépendamment de la météo extérieure.

### 🪴 Plantes en pot & terrasse
Les plantes en pot se dessèchent vite. Avec un système goutte-à-goutte et OpenSprinkler, les plantes de balcon et de terrasse sont alimentées de manière fiable, sans arrosage quotidien.

### 🌸 Massifs ornementaux & vivaces
Roses, vivaces et plantes méditerranéennes n’ont pas les mêmes besoins en eau. Chaque zone peut être réglée individuellement, y compris avec des durées d’arrosage différentes.

### 🏖️ Vacances & absence
Faites simplement vos valises et partez. OpenSprinkler continue d’arroser de manière fiable, et vous pouvez vérifier à tout moment dans l’application que tout fonctionne.

---

## De quoi ai-je besoin ?

Ces 4 éléments sont nécessaires pour qu’OpenSprinkler fonctionne :

1. **Des conduites d’irrigation dans le jardin**  
   Goutte-à-goutte, arrosage de pelouse, micro-drip ou buses de pulvérisation – tous les systèmes fonctionnent. Les conduites doivent desservir les différentes zones que vous souhaitez arroser.

2. **Des électrovannes 24 V**  
   Chaque zone d’irrigation nécessite une électrovanne (24 V AC ou DC). Elles sont installées dans le jardin ou dans une boîte à vannes et contrôlent le débit d’eau.

3. **Électricité & Wi‑Fi**  
   OpenSprinkler a besoin d’une prise 230 V et se connecte à Internet via le Wi‑Fi. Cela permet de récupérer les données météo et d’utiliser l’application.

4. **Un câble de commande vers les vannes**  
   Un câble multiconducteur standard relie OpenSprinkler aux vannes. Jusqu’à 8 zones nécessitent un câble à 10 conducteurs. Des longueurs allant jusqu’à 200 m ne posent aucun problème.

> 💡 **Conseil :** Vous n’avez pas encore de système d’irrigation ? Aucun problème ! OpenSprinkler peut aussi être prévu dès le départ lors d’une nouvelle installation – parlez-en à votre installateur ou paysagiste.

---

## Configuration pas à pas

### 1. Raccorder les vannes
Reliez les câbles de commande de vos électrovannes à OpenSprinkler. Chaque zone occupe une borne. Le câble commun (COM) va sur la borne COM. Vous trouverez plus de détails dans la [[FR-FAQ]].

### 2. Se connecter au Wi‑Fi
Au premier démarrage, OpenSprinkler crée son propre réseau Wi‑Fi (par ex. *OS_xxxxxxx*). Connectez-y votre smartphone puis ouvrez **192.168.4.1** dans le navigateur. Suivez ensuite les instructions pour intégrer OpenSprinkler à votre réseau domestique. Guide détaillé : [[FR-WLAN-Einrichtung]].

### 3. Installer l’application & régler la langue
Téléchargez l’application gratuite **OpenSprinkler App** (iOS / Android) ou ouvrez l’interface web. Réglez la langue sur le français et définissez un nouveau mot de passe. Mot de passe par défaut : *opendoor*.

### 4. Nommer & configurer les zones
Donnez un nom à chaque zone (par ex. « Pelouse avant », « Bac surélevé », « Rosiers »). Vous garderez ainsi une vue d’ensemble dans le tableau de bord de l’application et pourrez piloter chaque zone précisément.

### 5. Activer la gestion météo
Dans les paramètres sous *Météo & capteurs*, indiquez votre emplacement et choisissez la méthode **Évapotranspiration** ou **Zimmerman**. OpenSprinkler récupère ensuite automatiquement les données météo chaque jour et adapte l’arrosage. Plus d’informations dans [[FR-Optionen]].

> 💡 **Conseil :** Lancez l’arrosage 5 minutes après le coucher du soleil – cela réduit l’évaporation et ménage davantage les plantes.

### 6. Créer un programme d’arrosage
Définissez quand et pendant combien de temps chaque zone doit être arrosée. Recommandations :
- **Pelouse :** 2 à 3× par semaine, 10 à 20 minutes
- **Bac surélevé & serre :** arrosage quotidien

> 💡 **Comment déterminer la bonne durée :** placez un verre sur la pelouse – lorsqu’il contient 2 cm d’eau, vous avez la bonne durée. Plus de détails dans [[FR-Programme]].

### 7. Effectuer un test
Activez chaque zone manuellement via l’application et vérifiez que tout est correctement arrosé. Ensuite, tout fonctionne automatiquement – y compris l’ajustement basé sur la météo.

---

## L’application – tout sous contrôle, partout

L’application OpenSprinkler vous relie à tout moment à votre irrigation – que vous soyez dans le jardin ou en vacances.

- ✅ Démarrer ou arrêter manuellement des zones individuelles
- ✅ Créer et modifier des programmes
- ✅ Consulter les données météo actuelles et l’historique d’arrosage
- ✅ Activer d’un clic un report d’arrosage en cas de pluie
- ✅ Notifications push en cas de problème
- ✅ Fonctionne sur smartphone, tablette et PC

📥 [Télécharger l’application & le manuel](https://opensprinklershop.de/handbuch-und-downloads/)

---

## Liens complémentaires

- [[FR-Schnellstart]] – Premiers pas après le déballage
- [[FR-Installation]] – Raccorder et configurer le matériel
- [[FR-WLAN-Einrichtung]] – Se connecter au réseau domestique
- [[FR-Programme]] – Créer des programmes d’arrosage
- [[FR-FAQ]] – Questions fréquentes
- [OpenSprinkler sur YouTube](https://www.youtube.com/results?search_query=opensprinkler)
- [Guide détaillé (externe)](https://www.bewaesserung-selbst-bauen.de/)
