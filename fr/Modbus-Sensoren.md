# Capteurs Modbus RS485

OpenSprinkler prend en charge les capteurs de sol professionnels de **Truebner** via Modbus RS485.

---

## Capteurs pris en charge

| Capteur | Valeurs mesurées |
|---------|-----------------|
| **Truebner SMT100** | Humidité du sol, température du sol, permittivité |
| **Truebner Aquaflex** | Humidité du sol, température du sol |
| **Truebner TH100** | Humidité de l'air, température |

> ⚠️ Seules les **versions RS485 Modbus** sont prises en charge (pas RS485 ASCII).

---

## Connexion matérielle

### OpenSprinkler 3.x — Adaptateur RS485 Truebner

- Insérer le câble plat dans le connecteur de l'adaptateur RS485
- **4 ports maître** × 16 capteurs = max. **64 capteurs** au total
- L'alimentation est activée uniquement pendant la mesure (économie d'énergie)

### OSPi — Adaptateur USB RS485

```bash
# Déterminer le chemin du périphérique
ls /dev/ttyUSB*

# Entrer le chemin dans le fichier
echo "/dev/ttyUSB0" > ~/OpenSprinkler-Firmware/rs485

# Installer le paquet
sudo apt install libmodbus-dev
```

---

## Définir l'adresse Modbus

Configurer chaque capteur individuellement (déconnecter tous les autres) :

1. Connecter le capteur (seul)
2. Dans **Configuration capteur analogique**, créer un nouveau capteur
3. Entrer l'adresse souhaitée dans le champ **ID**
4. Cliquer sur **« Définir l'ID Modbus SMT100 »**
5. Étiqueter le capteur
6. Connecter le capteur suivant et répéter

---

## Valeurs mesurées disponibles

### SMT100 / Aquaflex

| Mode | Unité |
|------|-------|
| mode humidité | % VWC (contenu volumétrique en eau) |
| mode température | °C |
| mode permittivité | conductivité du sol/teneur en engrais |

### TH100

| Mode | Unité |
|------|-------|
| mode humidité | % humidité relative de l'air |
| mode température | °C |

---

## Plusieurs capteurs dans un groupe

1. Créer des capteurs individuels avec leur adresse Modbus respective
2. Pour chaque capteur : **Groupe** = entrer le numéro du capteur de groupe
3. Créer le capteur de groupe : Type `Sensor group with min/max/avg/sum value`

> ⚠️ Ne grouper que des capteurs avec **la même unité** !

---

## Suite : [[fr/Analog-Sensor-API]] | [[fr/FYTA-Sensoren]] | [[fr/MQTT-Sensor]]
