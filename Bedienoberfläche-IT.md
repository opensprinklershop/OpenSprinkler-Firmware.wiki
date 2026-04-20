# Interfaccia utente

> OpenSprinkler offre un'interfaccia utente web completa, che funziona su smartphone, tablet e computer desktop in qualsiasi browser moderno. Inoltre puoi utilizzare l'app gratuita **OpenSprinkler** (iOS, Android, macOS).

---

## Display LCD e comandi tramite pulsanti

![LCD-Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

Il display OLED 128×64 mostra ora, stato delle zone, stato del sistema e informazioni sui sensori.

### Simboli mostrati sul display LCD

- **Master 1** (se attivato) viene mostrato con la lettera `M`; **Master 2** con `N`.
- Per impostazione predefinita il display LCD mostra lo stato delle prime 8 zone del controller principale (`MC`). Ogni zona attiva viene rappresentata con un'animazione a tre caratteri: `. o O`
- Premi **B3** per passare tra i gruppi: `MC` (controller principale), `E1`, `E2`, `E3` ... (gruppi di espansione).
- Se il sistema è inattivo, in alto compare `(System Idle)`.
- In **modalità Remote Extension** viene mostrato un simbolo radar 📡.
- Se sono attivi **Pause Queue** o **ritardo pioggia**, compare un simbolo orologio 🕒.
- Se **Sensore 1** è configurato, compare una lettera che indica il tipo:
  - `r`: sensore pioggia
  - `s`: sensore di umidità del terreno
  - `p`: interruttore programma
  - `f`: sensore di flusso
  - Sensore pioggia attivato: 🌧️, sensore di umidità attivo: 💧
- **Sensore 2** segue lo stesso schema.

---

### Assegnazione dei pulsanti (riferimento completo)

| Pulsante / combinazione | Funzione |
|---------------------|---------|
| **Pressione breve B1** | Mostra indirizzo IP, porta e stato OTC |
| **Pressione breve B2** | Mostra indirizzo MAC |
| **Pressione breve B3** | Passa tra controller principale (`MC`) e gruppi expander (`E1`, `E2` ...) |
| **B1 tenuto premuto** | Ferma immediatamente tutte le zone |
| **B2 tenuto premuto** | Riavvia il controller |
| **B3 tenuto premuto** | Avvia manualmente un programma |
| **B1 + B2** | Tieni premuto B1, poi premi B2 (come `Ctrl+C`) → mostra l'IP del gateway (router) |
| **B2 + B1** | Mostra l'IP esterno (WAN) |
| **B2 + B3** | Mostra il timestamp dell'ultima risposta del servizio meteo |
| **B3 + B2** | Ripristina la modalità AP (riconfigurazione Wi‑Fi) |
| **B1 + B3** | *(Solo interno)* avvia un programma di test rapido (2 s per zona) |
| **B3 + B1** | Mostra il timestamp dell'ultimo riavvio e la causa del riavvio |

**Durante il boot – finché è visibile il logo OpenSprinkler:**

| Pulsante all'avvio | Funzione |
|-----------------|---------|
| **B1** | Avvia il factory reset |
| **B2** | Avvia la modalità di test interna |
| **B3** | Apre le opzioni di setup |

---

## Interfaccia web – panoramica

### Accesso locale

1. Premi il pulsante **B1** per visualizzare l'IP del dispositivo e la porta HTTP (ad es. `192.168.1.122:80`).
2. Apri il browser e inserisci `http://<indirizzo-IP>`.
3. Password predefinita: **`opendoor`** (modificala subito dopo il primo accesso).
4. Nell'app OpenSprinkler: **Aggiungi dispositivo manualmente** → inserisci l'indirizzo IP.

### Accesso remoto (tramite OTC)

1. Configura un **token OpenThings Cloud (OTC)** nelle opzioni.
2. Nell'app inserisci il **token OTC** al posto dell'IP.
3. Tramite browser visita `https://cloud.openthings.io/forward/v1/<token>`.
4. Non è necessario il port forwarding sul router.

---

## Pagina iniziale (homepage)

La pagina iniziale offre una panoramica di tutte le zone, dello stato attuale del sistema e delle condizioni meteo:

- **Icona meteo** e **temperatura / informazioni sulle precipitazioni**
- **Ora del dispositivo**
- **Livello di irrigazione (% Watering)** – scalatura globale dei tempi di esecuzione
- **Schede delle zone** – stato di ogni zona
- **Stato del dispositivo** – nella parte inferiore

L'**icona campanella 🔔** (in alto a destra) compare quando sono disponibili notifiche.
L'**icona menu ☰** (in alto a sinistra) apre il menu laterale.

### Piè di pagina dello stato del dispositivo

Il piè di pagina mostra, in questo ordine di priorità:

1. Stato di attivazione/disattivazione del sistema
2. Zone attualmente in esecuzione
3. Stato attivo di pausa coda / ritardo pioggia
4. In caso di inattività: ultima zona eseguita oppure “System Idle”

Inoltre, quando le funzioni sono attive:
- **Portata attuale** (se il sensore di flusso è attivato)
- **Assorbimento di corrente totale** (quando le zone sono attive)
- **Avviso di sovracorrente** (in caso di sovracorrente rilevata)

---

## Menu laterale

Puoi aprire il menu laterale in qualsiasi momento **scorrendo da sinistra a destra** oppure toccando l'icona **☰** in alto a sinistra.

| Voce di menu | Funzione |
|-----------|---------|
| **Gestisci siti** | Gestire più controller (solo nell'app mobile) |
| **Esporta/importa configurazione** | Salvare o ripristinare impostazioni e programmi |
| **Informazioni** | Mostrare versione app, firmware e hardware |
| **Localizzazione** | Cambiare la lingua dell'interfaccia |
| **Login OpenSprinkler.com** | Sincronizzazione cloud per foto delle zone e sync configurazione |
| **Disattiva funzionamento** | Disattivare il funzionamento delle zone (ad es. per una pausa prolungata) |
| **Cambia password** | Modificare la password del dispositivo |
| **Riavvia OpenSprinkler** | Eseguire un riavvio software |
| **Diagnostica di sistema** | Dati diagnostici dettagliati: ultimo riavvio, ultimo recupero meteo, stato OTC |

### Funzioni sincronizzate con il cloud

Effettuando l'accesso a **OpenSprinkler.com** (menu laterale → Login OpenSprinkler.com) vengono abilitate le seguenti funzioni:

- **Foto delle zone:** puoi assegnare una foto a ciascuna zona, visualizzata nell'app come sfondo della scheda di zona. Le foto vengono sincronizzate tramite cloud su tutti i dispositivi.
- **Sincronizzazione configurazione:** impostazioni del dispositivo e programmi possono essere salvati automaticamente nel cloud e ripristinati su un nuovo dispositivo (ad es. dopo la sostituzione del controller).

> 💡 La sincronizzazione cloud è facoltativa e funziona solo se hai effettuato l'accesso. Il controller può essere usato completamente anche senza login cloud.

---

## Schede delle zone

Ogni zona (station) viene mostrata come scheda. L'icona **⚙️** accanto al nome della zona apre la **finestra degli attributi**.

### Impostazioni di base

- **Nome zona**: fino a 32 caratteri. Se le ultime 5 posizioni del nome contengono un valore numerico, quando il flusso lo supera viene generato un **avviso di flusso** (ad es. `Giardino fronte 1.357`).
- **Usa master**: se attivato, la zona master associata viene attivata contemporaneamente a questa zona.
- **Ignora pioggia/Sensore1/Sensore2**: la zona ignora il ritardo pioggia manuale o i sensori.
- **Disattiva**: disattiva e nasconde la zona.

### Impostazioni avanzate

- **Gruppo sequenziale**: assegna la zona a un **gruppo sequenziale** (`A–D`) oppure al **gruppo parallelo** (`P`).
  - Le zone nello stesso gruppo vengono eseguite **una dopo l'altra**.
  - Le zone in gruppi diversi possono essere eseguite **contemporaneamente**.
  - **Parallelo (P)**: funziona indipendentemente da tutte le altre zone.

### Tipi di zona (zone virtuali)

| Tipo | Descrizione |
|-----|-------------|
| **Standard** | Uscita di irrigazione normale (predefinita) |
| **RF** | Controlla prese radio RF tramite trasmettitore esterno (433/315 MHz) |
| **Remote Station (IP)** | Controlla una zona su un altro OpenSprinkler (IP + porta + indice zona) |
| **Remote Station (OTC)** | Come la remote via IP, ma tramite token OpenThings Cloud (tra dispositivi) |
| **GPIO** | Comanda direttamente un pin GPIO (High/Low configurabile) |
| **HTTP** | Invia una richiesta HTTP GET all'attivazione/disattivazione della zona |
| **HTTPS** | Come HTTP, ma cifrato |

---

## Menu del piè di pagina

Il **menu del piè di pagina** (icona griglia #️⃣, in basso a destra) offre accesso rapido alle azioni più usate:

| Azione | Scorciatoia |
|--------|-------------|
| Anteprima programmi | `Alt+V` |
| Visualizzare log | `Alt+L` |
| Modificare il ritardo pioggia | `Alt+D` |
| Mettere in pausa il funzionamento delle zone | `Alt+U` |
| Avviare programma singolo | `Alt+R` |
| Modificare programmi | `Alt+P` |
| Modificare opzioni | `Alt+O` |
| Fermare tutte le zone | — |
| Mostrare/nascondere zone disattivate | — |

> 💡 Su laptop/desktop puoi aprire il menu anche con il tasto `M`.

---

## Avviare / fermare manualmente una zona

**Avvio**: tocca la scheda della zona → inserisci la durata → conferma.
Se un'altra zona dello **stesso gruppo sequenziale** è già in esecuzione, compare una casella di controllo **“Avvia subito”**.

Se ci sono già zone in esecuzione, compare un'**opzione di pianificazione**:

| Opzione | Comportamento |
|--------|-----------|
| **Accoda** | La zona viene inserita **dopo** le zone già in coda. |
| **Metti all'inizio** | La zona parte **subito**, tutte le altre vengono **messe in pausa** (e riprese al termine). |
| **Sostituisci** | La zona parte **subito**, tutte le altre zone attive vengono **interrotte**. |

**Arresto**: tocca la scheda della zona in esecuzione → conferma.
Se ci sono altre zone nella coda dello stesso gruppo, compare **“Anticipa le zone rimanenti”**.

---

## Ritardo pioggia

Tramite **Menu del piè di pagina → Modifica ritardo pioggia** puoi impostare un ritardo personalizzato (in ore).
Le zone interessate si fermano immediatamente. Per annullarlo: fai clic sulla barra di stato in basso oppure imposta il ritardo su `0`.

---

## Mettere in pausa il funzionamento delle zone

Mette in pausa tutte le zone attive e in attesa:

- Le zone in esecuzione si fermano subito e riprendono allo scadere del timer.
- I programmi il cui orario di avvio cade nella finestra di pausa vengono posticipati.
- Il piè di pagina mostra lo **stato di pausa**.

Per modificare o annullare la pausa: fai clic sulla barra di stato oppure **Menu del piè di pagina → Modifica pausa**.

---

## Log

OpenSprinkler registra: **attività delle zone**, **ritardi pioggia**, **eventi sensori**, **volume di flusso** e **modifiche del livello di irrigazione**.

Accesso: **Menu del piè di pagina → Visualizzare log** (`Alt+L`)

- **Scheda Opzioni**: scegliere data di inizio e fine (predefinito: ultimi 7 giorni).
- **Scheda Tabella**: vista tabellare.

---

## Modificare le opzioni

Tramite **Menu del piè di pagina → Modificare opzioni** (`Alt+O`) puoi configurare tutte le impostazioni del controller. La descrizione dettagliata di tutte le opzioni è disponibile in [[Optionen-IT|Opzioni]].

---

## Programma singolo (Run-Once)

**Menu del piè di pagina → Programma singolo** (`Alt+R`) avvia un programma **una sola volta** senza salvarlo in modo permanente. Qui puoi:

- **Caricare tempi di irrigazione predefiniti** da un programma esistente
- Avviare un **programma di test rapido**
- Regolare manualmente il tempo di irrigazione per ogni stazione
- Scegliere se applicare l'attuale **% di irrigazione**

Vengono applicati tutti gli attributi rilevanti delle zone (usa master, gruppo sequenziale, ritardo stazione, impostazione master on/off).

Se ci sono già zone in esecuzione, compare un'**opzione di pianificazione**:

| Opzione | Comportamento |
|--------|-----------|
| **Accoda** | Il programma viene eseguito **dopo** le zone già presenti. |
| **Metti all'inizio** | Il programma parte **subito**, le altre zone vengono **messe in pausa**. |
| **Sostituisci** | Il programma parte **subito**, le altre zone in esecuzione vengono **interrotte**. |

> 💡 **Suggerimento – avviare un programma dai pulsanti del controller:** tieni premuto **B3** finché compare **“Run a Program”**, usa **B3** per scorrere i programmi disponibili e tieni premuto **B3** per avviarlo.

> 💡 **Suggerimento – creare un programma manuale:** se vuoi un programma che non parta mai automaticamente ma resti disponibile per l'avvio manuale, crealo e impostalo come **Disattivato**.

---

## Prossimi passi

- [[Programme-IT|Programmi]] – Creare e gestire programmi di irrigazione
- [[Optionen-IT|Opzioni]] – Tutte le impostazioni nel dettaglio
- [[Benachrichtigungs-Ereignisse-IT|Eventi di notifica]] – Eventi di notifica configurabili
- [[Installation-IT|Installazione]] – Hardware e cablaggio
- [[Troubleshooting-IT|Troubleshooting]] – Risolvere i problemi

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
