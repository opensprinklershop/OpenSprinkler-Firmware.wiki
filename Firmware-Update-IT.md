# Aggiornamento firmware

> Mantieni sempre aggiornato il firmware per beneficiare di nuove funzioni, correzioni di bug e miglioramenti della sicurezza. OpenSprinkler v3.x supporta gli aggiornamenti **Over-the-Air (OTA)** direttamente dal browser.

---

## Note importanti prima dell'aggiornamento

> ⚠️ **Backup prima dell'aggiornamento**: esporta sempre la configurazione attuale prima di eseguire un aggiornamento. Apri il menu laterale (☰) e seleziona **Esporta configurazione**.

### Tipi di versione

| Tipo di aggiornamento | Esempio | Effetto |
|-----------|---------|-----------|
| **Aggiornamento di versione** (versione puntuale) | `2.2.0` → `2.2.1` | Attiva un **factory reset**: tutte le impostazioni e i programmi vengono cancellati! |
| **Aggiornamento del numero di build** | `2.2.1(2)` → `2.2.1(4)` | Le impostazioni vengono mantenute – aggiornamento sicuro. |

> ⚠️ **Importante**: un **aggiornamento di versione puntuale** (ad es. da 2.1.x a 2.2.x) cancella tutte le impostazioni, i programmi e i log. Esegui prima un backup!

---

## Determinare versione firmware e versione hardware

**Tramite app/Web UI:**

1. Apri il menu laterale (☰ in alto a sinistra o scorri verso destra).
2. Tocca **Informazioni**.
3. Qui trovi: **Versione hardware** (ad es. `v3.3`), **Versione firmware** (ad es. `2.2.1(3)`).

**Durante il riavvio:**

- Spegni e riaccendi il controller → versione hardware e firmware vengono mostrate brevemente sul display LCD.

**Capire le versioni:**

| Versione | Significato |
|---------|-----------|
| **Hardware** | Versione fisica (ad es. `v3.4`, `OSPi`). Modificabile solo acquistando nuovo hardware. |
| **Firmware** | Software sul controller (ad es. `2.2.1(3)`). Composto da versione puntuale e numero build. |
| **App** | App mobile / Web UI (ad es. `2.4.90`). Si aggiorna automaticamente. |

---

## Aggiornamento OTA per OpenSprinkler v3.x

### Metodo 1: aggiornamento tramite Web UI (consigliato)

1. Apri il menu laterale (☰) → **Informazioni**.
2. Se è disponibile un firmware più recente, compare un **pulsante di aggiornamento**.
3. Fai clic su **Aggiorna** e segui le istruzioni.
4. Il controller scarica il nuovo firmware e si riavvia.
5. Dopo il riavvio controlla il numero di versione (di nuovo in **Informazioni**).

### Metodo 2: caricamento manuale del file firmware

Se non è disponibile un aggiornamento automatico oppure il controller non ha accesso a Internet:

1. Scarica il file firmware attuale da [GitHub Releases](https://github.com/opensprinklershop/OpenSprinkler-Firmware/releases) oppure dalla [pagina di upgrade](https://opensprinklershop.de/upgrade/).
2. Apri la Web UI → menu laterale → **Informazioni** → **Carica firmware**.
3. Seleziona e carica il file `.bin` scaricato.
4. Dopo il caricamento riuscito il controller si riavvia automaticamente.

---

## Aggiornamento firmware per OpenSprinkler Pi (OSPi)

OSPi usa **aggiornamenti basati su script** tramite riga di comando:

```bash
# Passare alla cartella del firmware
cd ~/OpenSprinkler-Firmware

# Arrestare il servizio in background
sudo systemctl stop OpenSprinkler.service

# Salvare lo stato attuale (opzionale)
cd ~ && tar -czf opensprinkler_backup_$(date +%Y%m%d).tar.gz OpenSprinkler-Firmware/

# Aggiornare il firmware
cd ~/OpenSprinkler-Firmware
git pull
sudo ./build.sh ospi

# Riavviare il servizio
sudo systemctl start OpenSprinkler.service
```

---

## Risoluzione dei problemi durante l'aggiornamento

### L'aggiornamento fallisce / il controller non risponde più

1. **Attendere**: a volte il processo di aggiornamento richiede fino a 5 minuti. Aspetta con pazienza, senza interrompere.
2. **Controllare l'alimentazione**: assicurati che il controller riceva un'alimentazione stabile.
3. **Provare a riavviare**: spegni e riaccendi il controller. Se compare il display LCD e il controller si avvia, l'aggiornamento è riuscito.
4. **Problemi di connessione**: se il browser non riesce a collegarsi, premi **B1** per controllare l'IP attuale. L'indirizzo IP potrebbe essere cambiato.
5. **OTA via Ethernet**: se il Wi‑Fi è instabile, usa il modulo Ethernet opzionale.

### Dopo un aggiornamento tutte le impostazioni sono scomparse

- Questo è normale in caso di **aggiornamento di versione** (versione puntuale).
- Se hai creato un backup in precedenza: menu laterale → **Importa configurazione** → seleziona il file salvato.

### Pagina vuota dopo l'aggiornamento

Possibile causa: una versione firmware precedente (<2.2.0) non riusciva a elaborare i formati meteo più recenti. Soluzione: aggiorna il firmware all'ultima versione. Passaggi dettagliati in [[Troubleshooting-IT|Troubleshooting]].

### È stato caricato il pacchetto firmware sbagliato

Se è stato caricato per errore un file firmware incompatibile:

- Per **controller basati su ESP8266**: usa il firmware per ESP8266 (non ESP32).
- Per **OSPi**: usa il firmware per OSPi/Linux (non Arduino/ESP).
- In caso di dubbio: esegui un factory reset e carica di nuovo il firmware corretto.

---

## CHANGELOG

La cronologia completa delle versioni è disponibile in [[CHANGELOG-IT|CHANGELOG]].

**Riepilogo delle ultime modifiche** (firmware 2.2.1):

- Supporto per OpenSprinkler v3.4 alimentato in DC con USB-C e USB PD (Power Delivery).
- Funzionamento preemptive per azioni manuali: opzioni “Accoda”, “Inserisci all'inizio”, “Sostituisci”.
- Backend GPIO OSPi: passaggio da `libgpio` a `lgpio` (compatibile con Raspbian Trixie).
- Misurazione della corrente più stabile tramite media mobile esponenziale (EMA).
- URL del servizio meteo più flessibile: supporta http/https e porte personalizzate.
- Pagine statiche ottimizzate: homepage AP e pagine di aggiornamento firmware compresse.

---

## Prossimi passi

- [[CHANGELOG-IT|CHANGELOG]] – Cronologia completa delle versioni
- [[Troubleshooting-IT|Troubleshooting]] – Risolvere i problemi di aggiornamento
- [[FAQ-IT|FAQ]] – Domande frequenti sugli aggiornamenti firmware
