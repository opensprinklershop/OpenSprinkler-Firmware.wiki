# Risoluzione dei problemi (Troubleshooting)

> Questa pagina contiene i passaggi di risoluzione dei problemi più comuni. Per ulteriore supporto tecnico visita il [portale di supporto](https://support.openthings.io) oppure il [forum della community](https://opensprinkler.com/forums/). Prima di aprire una richiesta di supporto, leggi la [[IT-FAQ|FAQ]] e i problemi frequenti elencati in questa pagina.

---

## Determinare la versione hardware e firmware

Prima di cercare assistenza, devi conoscere la versione hardware e firmware del tuo OpenSprinkler.

**Come trovare la versione hardware:**
- **App/Web UI**: apri il menu laterale (☰) → tocca **Informazioni**.
- **Durante il riavvio**: spegni e riaccendi brevemente il controller – la versione hardware viene mostrata per poco sul display LCD durante il boot.
- **Etichetta**: spesso sul retro del case è presente un adesivo con la versione.

**Come trovare la versione firmware:**
- **App/Web UI**: menu laterale (☰) → **Informazioni** → la versione firmware è indicata lì.
- **Durante il riavvio**: la versione firmware viene mostrata brevemente sul display LCD durante il boot.

**Capire le versioni:**

| Termine | Esempio | Descrizione |
|---------|---------|-------------|
| **Hardware** | `v3.3`, `OSPi` | Versione fisica; modificabile solo con un nuovo controller. |
| **Firmware** | `2.2.1(3)` | Software sul controller; composto da versione puntuale e numero build. |
| **App** | `2.4.90` | App mobile / Web UI; si aggiorna automaticamente. |

---

## Cablaggio ed elettrovalvole

### Misurare la resistenza della valvola (test della resistenza del solenoide)

Prima di accendere il sistema per la prima volta, esegui un **test di resistenza**. Hai bisogno di un **multimetro** impostato sulla misura della resistenza (Ω).

1. Spegni il sistema. **Non** misurare mai la resistenza con il sistema acceso!
2. Misura la resistenza tra **conduttore COM** e **ogni conduttore di zona**, uno alla volta.
3. Valuta i risultati:

| Valore misurato | Significato |
|----------|-----------|
| **20–60 Ω** | Normale – valvola standard 24VAC |
| **~0 Ω** | Cortocircuito – valvola difettosa o problema di cablaggio |
| **>1000 Ω** | Valvola bruciata o cavo interrotto |
| **4–10 Ω** | Probabilmente una valvola latch – verifica la dicitura “Latch/Latching” sulla valvola |

---

### Tensione AC tra COM e zona anche se la zona è spenta

Se non è collegato alcun carico (elettrovalvola), è normale misurare una **tensione parassita**, anche se nessuna zona è attiva. **Non è un difetto del controller**. La tensione parassita scompare non appena vengono collegate le valvole.

---

### Più zone si attivano subito all'accensione

Probabilmente è stato usato un **alimentatore DC** su un **modello AC**. I modelli AC richiedono un **alimentatore in corrente alternata** (24VAC). Controlla l'etichetta dell'alimentatore: la tensione in uscita deve essere indicata come **24V AC**. In caso di dubbio misura con un multimetro.

---

### Le zone si attivano ma non si spengono (solo togliendo alimentazione)

Stessa causa: è stato usato un **alimentatore DC** su un **modello AC**. Sostituisci l'alimentatore.

---

### Nessuna zona si attiva / assorbimento molto basso (<100 mA)

- Verifica che il controller sia acceso (display LCD attivo?). In caso contrario: controlla l'alimentatore con un multimetro.
- Controlla il **conduttore COM**: un filo COM allentato o difettoso impedisce l'attivazione di tutte le zone.
- **Controlla il fusibile**: scollega l'alimentazione, apri il case e controlla il fusibile (in basso a sinistra sulla scheda). Un fusibile bruciato indica un cortocircuito.
- Consigliato eseguire subito un test di resistenza!

---

### Alcune zone funzionano, altre no

Per prima cosa esegui il test della resistenza del solenoide. Se i valori sono normali: apri il case e fotografa la scheda cercando danni visibili (segni di bruciatura, scolorimenti, componenti gonfi). Apri un ticket di supporto allegando la foto.

---

## Alimentazione ed espansioni

### Il controller non si avvia

1. **Scollega tutto**: stacca l'alimentazione e rimuovi tutte le periferiche (espansioni, modulo Ethernet, sensori).
2. **Controlla l'alimentatore**: verifica con un multimetro. Un alimentatore 24VAC dovrebbe fornire ~24–30 VAC; un alimentatore 7,5VDC dovrebbe fornire 7,5 VDC. Se misura 0 o un valore molto basso: sostituiscilo.
3. **Ispezione visiva**: apri il case e controlla fusibile e danni visibili.
4. **Contatta il supporto**: se l'alimentatore è a posto e non ci sono danni visibili, collega l'alimentazione (senza periferiche), descrivi il problema e allega una foto nitida della scheda.

---

### Dopo aver collegato la scheda di espansione il controller non si avvia più

Questo succede quando la scheda di espansione viene inserita per errore nel **connettore del modulo Ethernet** invece che nel **connettore Expander**.

**Togli subito l'alimentazione**, rimuovi la scheda di espansione e collegala alla porta corretta (etichettata “Expander”).

![Expander vs. Ethernet-Anschluss](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

---

### La scheda di espansione non viene rilevata dal controller

![Erweiterungserkennung im Web-UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

1. **Controlla il collegamento**: la scheda è inserita nella porta corretta (vedi sopra)?
2. **Riavvia il controller**: permette un nuovo rilevamento.
3. **Controlla nella UI**: **Modifica opzioni → Gestione zone → Numero di zone**:
   - Più di 8 zone disponibili = l'espansione è stata rilevata. Scegli il numero desiderato dal menu a discesa.
   - Sempre 8 = cavo o scheda di espansione difettosi → apri un ticket di supporto chiedendo la sostituzione.

---

### La scheda di espansione viene rilevata, ma le zone non funzionano

1. **Conferma il rilevamento** (vedi sopra).
2. **Controlla il conduttore COM**: tutte le zone (anche sulle espansioni) richiedono un conduttore COM comune collegato al **morsetto COM del controller principale**.
3. Esegui il **test di resistenza del solenoide**.
4. **Testa le zone del controller principale**: se le prime 8 zone mostrano lo stesso problema, probabilmente il problema è il fusibile o il conduttore COM. Altrimenti è un problema specifico dell'espansione.

---

### Collegare più espansioni

1. **Spegni il controller** (sempre prima di modificare le espansioni).
2. **Collega le espansioni in cascata**: usa il cavo flat in dotazione.
3. **Imposta un indice DIP univoco**: ogni scheda **deve** avere un indice unico (1–4). Con un indice doppio il controller non riesce a distinguere le schede.
4. **Accendi e controlla**: tutte le espansioni dovrebbero essere rilevate.

---

## Reset e configurazione

### Password predefinita del dispositivo

Dopo un factory reset la password predefinita è `opendoor`. **Non esiste un nome utente**. È la password della homepage di OpenSprinkler, non il tuo login opensprinkler.com né la password del Wi‑Fi.

> 🔒 Per motivi di sicurezza imposta subito una nuova password dopo il primo accesso!

---

### Password dimenticata – ripristinare l'accesso al controller

1. Riavvia il controller.
2. Non appena compare il **logo OpenSprinkler**, **tieni premuto B3** finché appare “**Opzioni di setup**”.
3. Premi ripetutamente **B3** finché compare “**Ignora password**”. Premi **B1** o **B2** per scegliere **Sì**.
4. **Tieni premuto B3** finché il controller non si riavvia.
5. Ora puoi accedere con qualsiasi password (o anche vuota).
6. Nota di sicurezza: imposta subito una nuova password e rimetti “Ignora password” su **No**.

---

### Reimpostare il Wi‑Fi dopo cambio router / SSID / password

**Tornare alla modalità AP**: tieni premuto **B3**, poi entro 1–2 secondi premi **B2** (come `Ctrl+C`). Conferma. Il controller si avvia in modalità AP. Poi segui [[IT-WLAN-Einrichtung|Configurazione Wi‑Fi]] nella guida rapida.

Se non funziona: esegui un factory reset (vedi sotto).

---

### Eseguire un factory reset

> ⚠️ Un factory reset cancella tutti i programmi, le impostazioni, i log e i dati. Se hai ancora accesso, esporta prima la **configurazione** (menu laterale).

**OpenSprinkler v3.x:**
1. Riavvia il controller; non appena compare il **logo OpenSprinkler**, **tieni premuto B1** finché compare “**Factory Reset?**”.
2. Conferma la risposta su **Sì**.
3. **Tieni premuto B3** finché il controller non si riavvia.
4. Dopo il reset: password predefinita `opendoor`, Wi‑Fi in modalità AP.

**OSPi:**
1. Apri il terminale: `cd ~/OpenSprinkler-Firmware`
2. `sudo rm -f done.dat`
3. Riavvia il Pi.

---

### Salvare la configurazione

Esportazioni regolari facilitano il ripristino dopo aggiornamenti o reset.

**Accesso normale:**  
Menu laterale (☰) → **Esporta configurazione** → salva il file.

**Nessun accesso normale (problema pagina vuota):**  
Accedi a `/ja`: apri `http://<IP>/ja` nel browser e salva il contenuto JSON.

---

## Wi‑Fi e rete

### Problemi di connessione Wi‑Fi

Se il tuo OpenSprinkler v3.x non riesce a collegarsi al Wi‑Fi, controlla:

1. **Verifica la modalità**: il controller è ancora in **modalità AP**? (LCD mostra 4 righe, punto che lampeggia rapidamente). Se sì: segui la configurazione Wi‑Fi dalla guida rapida.
2. **Router/SSID/password cambiati?** Esegui [[IT-Schnellstart#passaggio-7-reset-del-wi-fi-se-necessario|il reset del Wi‑Fi]].
3. **Checklist di compatibilità del router** (ESP8266/ESP32 richiede):

| Impostazione | Consiglio |
|-------------|-----------|
| **Banda di frequenza** | Solo **2,4 GHz** (non 5 GHz!). Usa SSID diversi per 2,4 e 5 GHz. |
| **Sicurezza** | **WPA2-PSK (AES)** oppure WPA2/WPA misto. **Evita WPA3-only ed Enterprise**. |
| **Modalità radio** | Imposta il 2,4 GHz su modalità Wi‑Fi **b/g/n (non ax)**. |
| **Larghezza canale** | **20 MHz**; preferibilmente canale **1, 6 o 11**. |
| **Band steering** | **Disattiva** (Smart Connect / Band Steering off). |
| **PMF/802.11w** | Imposta su **Opzionale** (non “Obbligatorio”). |
| **AP isolation** | **Disattiva** (Client isolation, filtro MAC e captive portal off). |
| **Legacy mode** | **Attiva** la modalità legacy 2,4 GHz, **disattiva** WMM e Airtime Fairness. |

4. **Ulteriore troubleshooting**: se i problemi continuano:
   - Prova con un'altra rete Wi‑Fi (ad es. hotspot dello smartphone, 2,4 GHz).
   - Cerca su Google il modello del router + “ESP8266” per problemi noti di compatibilità.
5. **Usa il modulo LAN**: il [modulo Ethernet](https://opensprinkler.com/product/wired_ethernet/) opzionale aggira completamente il Wi‑Fi.

---

### Problemi di connessione LAN (Ethernet cablata)

1. **Controlla i LED**: sul connettore RJ-45 una spia dovrebbe restare accesa (link), l'altra lampeggiare (traffico). In caso contrario prova un altro cavo e un'altra porta del router/switch.
2. **Disattiva PoE**: OpenSprinkler **non è compatibile PoE**. Disattiva PoE sulla porta interessata del router.
3. **Impostazione DHCP**: lascia DHCP attivo; usa una **riservazione DHCP** (IP-MAC) nel router per un IP fisso. Se usi IP statico: imposta correttamente gateway, DNS e subnet mask.
4. **Usa un router dedicato**: in una rete molto carica può aiutare un router dedicato per OpenSprinkler.
5. **Programma di auto-riavvio**: se il controller si collega inizialmente ma poi perde la connessione, può aiutare un programma di riavvio giornaliero (`:>reboot`).

---

### L'accesso locale funziona, ma non quello remoto

L'accesso remoto richiede un **token OpenThings Cloud (OTC)**.

Controlla: menu laterale → **Diagnostica di sistema** → lo stato OTC deve essere **Connesso**.

Nell'app OpenSprinkler usa il token OTC al posto dell'indirizzo IP.

---

## UI, app, ora e LCD

### Pagina vuota all'apertura del controller

1. **Firmware troppo vecchio**: la versione firmware è precedente a `2.2.0`? Aggiorna all'ultima versione.
2. **Controlla gli errori**: apri un browser desktop → attiva la **console sviluppatore** (ad es. Chrome: F12 → Console). Apri la homepage del controller e annota gli errori.
3. **Ripristina la sorgente UI**: se stai usando una UI personalizzata, apri `http://<ip>/su` e rimetti **UI Source** sul valore predefinito.
4. **Test API**: apri `http://<ip>/ja` nel browser. Se compare **INVALID JSON**, i dati salvati sono danneggiati.
5. **Ripara il danno**: controlla i dati JSON (usa un validatore JSON), correggi il campo difettoso e importa il file `.json` corretto come configurazione.
6. **Factory reset**: se i dati non sono riparabili, esegui un factory reset.

---

### Le modifiche ai programmi non vengono salvate

Tipicamente è un problema delle versioni firmware più vecchie. Aggiorna il firmware all'ultima versione.

---

### L'ora è sbagliata

OpenSprinkler ottiene automaticamente l'ora da **dati di posizione** (fuso orario) e **NTP** (ora di rete).

1. **Controlla posizione e Internet**:
   - **Modifica opzioni → Posizione** è impostata correttamente?
   - Se usi IP statico: gateway, DNS e subnet mask sono corretti?
   - Il controller ha accesso a Internet (nessun blocco firewall)?
2. **Imposta manualmente il fuso orario** (se necessario):
   - Svuota il campo posizione (icona X) → il menu a discesa del fuso orario diventa modificabile.
3. **Controlla le impostazioni NTP**:
   - **Modifica opzioni → Avanzate → Sync NTP** è attivo?
   - Server NTP `0.0.0.0` = automatico (consigliato).
4. **Nessuna Internet? Imposta l'ora manualmente**:
   - **Disattiva Sync NTP** → **Ora dispositivo** diventa modificabile. Impostala manualmente.

---

### Una zona funziona anche se il ritardo pioggia o il sensore pioggia sono attivi

Probabilmente la zona ha attivato l'attributo **“Ignora pioggia”** oppure **“Ignora sensore”**. Tocca l'icona ⚙️ accanto al nome della zona → si apre la finestra degli attributi.

---

### Il programma non parte come previsto

- Il programma è **attivato**?
- **L'ora del dispositivo è corretta**?
- C'è un **ritardo pioggia** attivo oppure un **sensore pioggia** attivo?
- È attiva l'opzione **“Usa correzione meteo”** e il **livello di irrigazione è 0%**?
- Attiva le notifiche (e-mail, MQTT o IFTTT) → evento **Avvio programma**: verrai avvisato se un programma viene saltato a causa del livello di irrigazione 0% o di una restrizione meteo attiva.

---

### Il display LCD non funziona / sostituzione

**In garanzia** (acquisto entro un anno): apri un ticket di supporto e richiedi una sostituzione gratuita.

**Fuori garanzia**: cerca un ricambio su [Amazon](https://www.amazon.com) oppure [AliExpress](https://www.aliexpress.com). Per OpenSprinkler v3.x e OSPi v2.x cerca `"I2C OLED 0.96"` (codice componente `SSD1315` oppure `SSD1306`). **L'ordine dei pin deve essere `GND, VCC, SCL, SDA`** (tipo più comune). Non usare `VCC, GND, SCL, SDA`!

Sostituzione: spegni il controller, apri il case, rimuovi con cautela il display esistente, inserisci il nuovo display, accendi e prova.

---

## Problemi specifici OSPi

### Errori di compilazione

Il firmware OpenSprinkler si compila su Raspberry Pi OS moderno (Debian Bullseye/Bookworm/Trixie). La maggior parte degli errori deriva da OS/toolchain obsoleti. **Aggiornare Raspberry Pi OS** dovrebbe risolvere il problema. Se i problemi continuano: cerca il messaggio di errore su Google.

---

### Errori GPIO

Se il firmware gira ma compaiono errori GPIO:

- **Problema di permessi**: esegui come root (`sudo ...`) oppure concedi all'utente l'accesso ai dispositivi GPIO.
- In Docker: aggiungi il parametro `--privileged` oppure mappa i dispositivi GPIO.

---

### Problemi di alimentazione con OSPi

1. **Spegni OSPi**, rimuovi le periferiche e scollega il Raspberry Pi dall'OSPi.
2. **Alimenta il Raspberry Pi direttamente via USB**: se si avvia normalmente e il Wi‑Fi è stabile, il problema è nell'OSPi.
3. **Controlla l'alimentatore**: multimetro sull'alimentatore 24VAC → dovrebbe fornire ~24–30 VAC.
4. **Controlla i cortocircuiti**: misura la resistenza tra **+5V/VIN** e **GND** (puntale rosso su +5V, nero su GND). Dovrebbe stabilizzarsi sopra 4,5 kΩ. Se è <4 kΩ, c'è un cortocircuito.
5. **Ispezione visiva**: controlla il fusibile e i danni visibili.
6. **Controlla la linea +5V**: alimentatore ok, nessun cortocircuito, nessun danno visibile? Lascia il RPi scollegato, collega l'alimentazione → il LED su OSPi dovrebbe accendersi, la tensione DC tra +5V e GND dovrebbe essere ~5,0 V.
7. **Assorbimento del RPi**: se tutti i test sono passati, ricollega il RPi e accendi. Se il problema persiste: il RPi assorbe troppa corrente. Alimenta il RPi anche via USB. Soprattutto RPi 4 e 5 richiedono alimentazione aggiuntiva.

---

### Factory reset su OSPi

```bash
cd ~/OpenSprinkler-Firmware
sudo rm -f done.dat
sudo reboot
```

In alternativa: elimina l'intera cartella e reinstalla il firmware.

---

### Attivare i messaggi di debug

```bash
cd ~/OpenSprinkler-Firmware
sudo systemctl stop OpenSprinkler.service
# In defines.h: decommentare #define ENABLE_DEBUG
sudo ./build.sh ospi
sudo ./OpenSprinkler  # Eseguire in foreground → compaiono i messaggi di debug
# Dopo il debug: ripristinare defines.h, ricompilare, riavviare il servizio
sudo systemctl start OpenSprinkler.service
```

---

## Prossimi passi

- [[IT-FAQ|FAQ]] – Domande e risposte frequenti
- [[IT-Installation|Installazione]] – Hardware e cablaggio
- [[IT-Firmware-Update|Aggiornamento firmware]] – Guida OTA
- [Portale di supporto](https://support.openthings.io) – Supporto ufficiale
