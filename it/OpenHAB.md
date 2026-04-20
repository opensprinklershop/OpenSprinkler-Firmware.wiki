# Integrazione OpenHAB

> OpenSprinkler può essere integrato in OpenHAB 1.3.0 e versioni successive tramite il **binding OpenHAB OpenSprinkler**. Questo binding supporta due modalità operative: **modalità GPIO** (accesso diretto ai GPIO del Raspberry Pi) e **modalità HTTP** (REST API tramite rete).

---

## Panoramica

| Proprietà | Dettagli |
|-------------|---------|
| Nome binding | OpenSprinkler Binding |
| Versioni supportate | OpenHAB 1.3.0 e successive |
| Modalità OpenSprinkler | GPIO (diretta via RPi) e HTTP (tramite REST API) |
| OpenHAB 2.x/3.x/4.x | Binding separato disponibile (consigliato per versioni più recenti) |

---

## Requisiti

- OpenHAB 1.3.0+ (per il binding legacy) oppure OpenHAB 2.x+ (per il binding più recente)
- Controller OpenSprinkler raggiungibile nella stessa rete
- Indirizzo IP del dispositivo e hash MD5 della password del dispositivo

### Calcolare l'hash MD5 della password

La REST API di OpenSprinkler richiede l'**hash MD5** della password del dispositivo (predefinita: `opendoor`):

```bash
# Terminale Linux / macOS
echo -n "opendoor" | md5sum | awk '{print $1}'
# Risultato: de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Oppure con md5:
echo -n "LaTuaPassword" | md5
```

---

## Binding OpenHAB 1.x – configurazione

### 1. Installare il binding

Copia il file JAR del binding nella cartella `addons` della tua installazione OpenHAB:

```
/opt/openhab/addons/org.openhab.binding.opensprinkler-*.jar
```

### 2. Configurare openhab.cfg

Aggiungi le seguenti righe al file `openhab.cfg`:

```properties
# Configurazione del binding OpenSprinkler
# Modalità: http per accesso via rete (consigliato), gpio per accesso GPIO diretto (solo OSPi)
opensprinkler:mode=http

# Indirizzo IP del controller OpenSprinkler
opensprinkler:httpUrl=http://192.168.1.122

# Hash MD5 della password del dispositivo (password predefinita: opendoor)
opensprinkler:password=de7dbb4d5cec70b8bfb86e8fd64e7c9e

# Intervallo di aggiornamento in millisecondi (predefinito: 60000 = 1 minuto)
opensprinkler:refreshInterval=60000
```

> **Nota**: in modalità GPIO (`opensprinkler:mode=gpio`), il server OpenHAB è installato direttamente sul Raspberry Pi che esegue OpenSprinkler Pi (OSPi). In tal caso i parametri `httpUrl` e `password` vengono omessi.

### 3. Configurazione Items

Crea un file `.items` (ad es. `irrigation.items`) nella cartella `items`:

```
// Zona di irrigazione 1 (l'indice zona parte da 0)
Switch Station_0  "Zona 1 – Giardino anteriore" { opensprinkler="station:0" }
Switch Station_1  "Zona 2 – Giardino posteriore" { opensprinkler="station:1" }
Switch Station_2  "Zona 3 – Prato"               { opensprinkler="station:2" }
Switch Station_3  "Zona 4 – Fiori"               { opensprinkler="station:3" }

// Sensore pioggia (l'indice sensore parte da 0)
Contact Rain_Sensor "Sensore pioggia" { opensprinkler="sensor:0" }
```

**Spiegazione**:
- `station:N` – controlla la zona N (indice base 0; la zona 1 nella UI = indice 0).
- `sensor:N` – stato del sensore N (indice base 0; 0 = Sensore 1 nella UI).

### 4. Configurare la sitemap

Aggiungi gli item alla tua sitemap:

```
sitemap irrigation label="Irrigazione" {
    Frame label="Zone" {
        Switch item=Station_0 label="Zona 1 – Giardino anteriore"
        Switch item=Station_1 label="Zona 2 – Giardino posteriore"
        Switch item=Station_2 label="Zona 3 – Prato"
        Switch item=Station_3 label="Zona 4 – Fiori"
    }
    Frame label="Sensori" {
        Text item=Rain_Sensor label="Sensore pioggia [MAP(rain.map):%s]"
    }
}
```

### 5. File map per il sensore pioggia

Crea il file `transform/rain.map` per una visualizzazione leggibile:

```
OPEN=Nessuna pioggia
CLOSED=Pioggia rilevata
-=Sconosciuto
NULL=Sconosciuto
```

---

## OpenHAB 2.x / 3.x / 4.x (consigliato per installazioni più recenti)

Per OpenHAB 2.x e versioni successive esiste un **binding OpenSprinkler aggiornato**, completamente integrato nella UI di OpenHAB:

1. **Installare il binding**: aprire la UI di OpenHAB → Impostazioni → Bindings → cercare “OpenSprinkler” → Installa.
2. **Configurare il thing**: aggiungere un nuovo thing di tipo “OpenSprinkler Bridge” e inserire indirizzo IP e password.
3. **Canali**: ogni zona compare automaticamente come canale; gli item possono essere collegati direttamente.

Documentazione dettagliata: [OpenHAB Community Forum](https://community.openhab.org) oppure [Documentazione OpenHAB Add-ons](https://www.openhab.org/addons/).

---

## Esempio: regola di irrigazione in OpenHAB

```
// Irrigazione ogni giorno alle 6 del mattino per 10 minuti
rule "Irrigazione mattutina"
when
    Time cron "0 0 6 * * ?"
then
    Station_0.sendCommand(ON)   // Accendere la zona 1
    Thread::sleep(600000)       // Attendere 10 minuti
    Station_0.sendCommand(OFF)  // Spegnere la zona 1
end

// Saltare l'irrigazione quando il sensore pioggia è attivo
rule "Blocco sensore pioggia"
when
    Item Rain_Sensor changed to CLOSED
then
    if (Station_0.state == ON) {
        Station_0.sendCommand(OFF)
        logInfo("Irrigazione", "Irrigazione arrestata a causa della pioggia")
    }
end
```

---

## Suggerimenti e note

- **Indice zona**: nella API OpenSprinkler l'indice è **base 0** – la zona 1 nella UI corrisponde all'indice 0 del binding.
- **Hash password**: assicurati di usare l'hash MD5 della password, non la password in chiaro.
- **Zone simultanee**: tieni conto delle impostazioni dei gruppi sequenziali in OpenSprinkler: alcune zone sono sequenziali per impostazione predefinita e non possono funzionare contemporaneamente.
- **MQTT come alternativa**: per un'integrazione più semplice puoi usare anche [[it/Heimautomatisierung#integrazione-mqtt|MQTT]], supportato nativamente da OpenSprinkler.

---

## Continua

- [[it/Heimautomatisierung|Automazione domestica]] – Panoramica di tutte le opzioni di integrazione
- [[it/API-Referenz|Riferimento API]] – Documentazione completa REST API
- [[it/MQTT-Sensor|Sensore MQTT]] – Configurare l'integrazione MQTT
- [OpenHAB Community Forum](https://community.openhab.org) – Aiuto e discussioni
