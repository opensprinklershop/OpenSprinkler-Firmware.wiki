# Sensori Modbus RS485

OpenSprinkler supporta i sensori professionali per il suolo di **Truebner** tramite RS485 Modbus.

---

## Sensori supportati

| Sensore | Valori misurati |
|--------|----------|
| **Truebner SMT100** | Umidità del suolo, temperatura del suolo, permittività |
| **Truebner Aquaflex** | Umidità del suolo, temperatura del suolo |
| **Truebner TH100** | Umidità dell'aria, temperatura |

> ⚠️ Sono supportate solo le **versioni RS485 Modbus** (non RS485 ASCII).

---

## Collegamento hardware

### OpenSprinkler 3.x — adattatore RS485 Truebner

- Inserire il cavo piatto nel connettore dell'adattatore RS485
- **4 porte master** × 16 sensori = massimo **64 sensori** totali
- L'alimentazione viene attivata solo durante la misurazione (efficienza energetica)

### OSPi — adattatore USB RS485

```bash
# Determinare il percorso del dispositivo
ls /dev/ttyUSB*

# Salvare il percorso nel file
echo "/dev/ttyUSB0" > ~/OpenSprinkler-Firmware/rs485

# Installare il pacchetto
sudo apt install libmodbus-dev
```

---

## Impostare l'indirizzo Modbus

Configurare ogni sensore singolarmente (scollegando tutti gli altri):

1. Collegare il sensore (da solo)
2. In **Configurazione sensore analogico** creare un nuovo sensore
3. Inserire l'indirizzo desiderato nel campo **ID**
4. Fare clic su **“Imposta l'ID Modbus SMT100”**
5. Etichettare il sensore
6. Collegare il sensore successivo e ripetere

---

## Valori misurati disponibili

### SMT100 / Aquaflex

| Modalità | Unità |
|-------|---------|
| moisture mode | % VWC (contenuto volumetrico d'acqua) |
| temperature mode | °C |
| permittivity mode | Conducibilità del suolo / contenuto di fertilizzante |

### TH100

| Modalità | Unità |
|-------|---------|
| humidity mode | % umidità relativa |
| temperature mode | °C |

---

## Più sensori in un gruppo

1. Creare i singoli sensori con il rispettivo indirizzo Modbus
2. Per ogni sensore: inserire **Gruppo** = numero del sensore di gruppo
3. Creare il sensore di gruppo: tipo `Sensor group with min/max/avg/sum value`

> ⚠️ Raggruppare solo sensori con la **stessa unità**!

---

## Continua: [[it/Analog-Sensor-API|API dei sensori analogici]] | [[it/FYTA-Sensoren|Sensori FYTA]] | [[it/MQTT-Sensor|Sensore MQTT]]
