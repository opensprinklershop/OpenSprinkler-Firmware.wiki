# Configurer les capteurs de plantes FYTA

Les capteurs FYTA permettent d'intégrer l'humidité du sol et la température directement depuis le service cloud FYTA dans OpenSprinkler. Les valeurs mesurées peuvent ensuite être utilisées pour des ajustements automatiques d'arrosage ou des moniteurs.

---

## Prérequis

- **Compte FYTA** avec au moins une plante enregistrée et un capteur FYTA associé
- OpenSprinkler ESP32 ou OSPi (ESP8266 est pris en charge, mais uniquement via HTTP)
- Connexion WiFi/réseau active du contrôleur

---

## Étape 1 : Enregistrer les identifiants FYTA

La connexion au cloud FYTA nécessite soit un **jeton API** (recommandé), soit vos identifiants de connexion FYTA (e-mail + mot de passe).

### Jeton API (recommandé)

1. Ouvrez [https://web.fyta.de/api-token](https://web.fyta.de/api-token) dans votre navigateur.
2. Connectez-vous avec votre compte FYTA.
3. Copiez le jeton affiché.

### Saisir dans OpenSprinkler

1. Ouvrez l'interface Web OpenSprinkler.
2. Accédez à **Paramètres → Paramètres des capteurs**.
3. Dépliez la section **« FYTA Setup »**.
4. Cliquez sur **« Setup FYTA credentials »**.

![FYTA Credentials Dialog](assets/fyta-credentials.png)

Dans la boîte de dialogue :

| Champ | Description |
|------|-------------|
| **API Token** | Collez ici votre jeton depuis web.fyta.de *(recommandé)* |
| **E-Mail** | Alternativement : votre e-mail de connexion FYTA |
| **Mot de passe** | Alternativement : votre mot de passe FYTA |

> **Remarque :** Si un jeton API est saisi, l'e-mail et le mot de passe sont ignorés. Laissez l'e-mail et le mot de passe vides si vous utilisez un jeton.

5. Cliquez sur **« Submit »** – les identifiants sont enregistrés.

---

## Étape 2 : Créer un capteur FYTA

1. Allez dans **Paramètres → Paramètres des capteurs → Nouveau capteur**.
2. Sélectionnez le type :
   - **« FYTA Moisture »** – pour l'humidité du sol (unité : %)
   - **« FYTA Temperature »** – pour la température du sol (unité : °C ou °F selon le paramètre de compte FYTA)
3. Cliquez sur le bouton **« Select FYTA plant and sensor »**.

OpenSprinkler se connecte maintenant au cloud FYTA et charge votre liste de plantes.

---

## Étape 3 : Sélectionner la plante

Après avoir cliqué sur « Select FYTA plant and sensor », une liste de toutes les plantes de votre compte FYTA apparaît avec l'image de prévisualisation, le surnom et le nom scientifique.

> Seules les plantes auxquelles un capteur FYTA est associé sont affichées.

1. Cliquez sur la plante souhaitée.
2. Le **nom** et l'**ID de plante** sont automatiquement saisis dans le formulaire du capteur.
3. Adaptez le nom du capteur si nécessaire.
4. Cliquez sur **Enregistrer**.

---

## Valeurs mesurées et intervalle de requête

| Paramètre | Valeur |
|-----------|------|
| Humidité du sol | 0–100 % |
| Température | °C ou °F (selon le paramètre de compte FYTA) |
| Source de requête | API Cloud FYTA (HTTPS) |
| Intervalle de requête | Configurable dans la boîte de dialogue du capteur (recommandation : 15–60 minutes) |

Les données ne sont **pas** récupérées directement depuis le capteur, mais depuis le cloud FYTA. L'intervalle ne doit donc pas être trop court pour ne pas dépasser la limite de l'API FYTA.

---

## Intégrer le capteur dans les programmes d'arrosage

Une fois qu'un capteur FYTA est créé, il peut être utilisé dans deux types d'automatisations :

### Ajustements de programmes (Adjustments)
Ajuste automatiquement la durée d'arrosage en fonction de la valeur mesurée actuelle.

→ **Paramètres → Paramètres des capteurs → Ajustements de programmes**

Exemple : Réduire l'arrosage en cas d'humidité élevée du sol.

### Moniteurs (Monitors)
Démarre ou arrête un programme lorsqu'un seuil est dépassé ou franchi.

→ **Paramètres → Paramètres des capteurs → Moniteurs**

Exemple : Démarrer l'arrosage lorsque l'humidité du sol tombe en dessous de 30 %.

---

## Plusieurs capteurs FYTA

Vous pouvez créer une entrée de capteur distincte pour chaque plante/type de capteur :

- Plante A → FYTA Moisture (ID: 12345)
- Plante A → FYTA Temperature (ID: 12345)
- Plante B → FYTA Moisture (ID: 67890)

Tous les capteurs partagent les mêmes identifiants (jeton/connexion) des paramètres FYTA.

---

## Résolution des problèmes

| Problème | Cause / Solution |
|---------|-----------------|
| Liste de plantes vide | Aucun identifiant FYTA enregistré ou jeton expiré → Répéter l'étape 1 |
| Aucune valeur mesurée | La plante n'a pas de capteur FYTA actif → Vérifier dans l'application FYTA |
| Capteur de température affiche mauvais °C/°F | Récupéré automatiquement depuis le paramètre de compte FYTA → Modifier dans l'application FYTA sous les paramètres du compte |
| Erreur de connexion | Vérifier la connexion réseau du contrôleur ; l'API FYTA est-elle accessible sous [web.fyta.de](https://web.fyta.de) ? |
| ESP8266 : Pas de connexion HTTPS | ESP8266 utilise HTTP au lieu de HTTPS – limitation de sécurité de la plateforme |

---

## Disponibilité de la plateforme

| Plateforme | Pris en charge | Protocole |
|-----------|-------------|-----------|
| ESP32 | ✅ | HTTPS |
| ESP8266 | ✅ | HTTP (pas de TLS) |
| OSPi (Linux) | ✅ | HTTPS |
