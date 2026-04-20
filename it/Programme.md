# Programmi di irrigazione

> OpenSprinkler supporta fino a **40 programmi**. Ogni programma può essere configurato individualmente con pianificazioni, tempi di esecuzione per zona, correzioni meteo e ripetizioni.

---

## Gestire i programmi

Accesso tramite **Menu del piè di pagina → Modificare programmi** (`Alt+P`).

Da qui puoi:
- **Aggiungere** programmi (➕ in alto a destra)
- **Modificare** (toccando il programma)
- **Copiare** (icona copia)
- **Eliminare** (icona cestino)
- **Avviare manualmente** (icona play)
- **Riordinare** (icona freccia ⬆️)

---

## Impostazioni del programma

### Impostazioni di base

| Impostazione | Descrizione |
|-------------|-------------|
| **Nome programma** | Fino a 32 caratteri. Supporta annotazioni (vedi sotto). |
| **Attivato** | Attivare/disattivare il programma senza eliminarlo. |
| **Usa correzione meteo** | Applicare adattamenti basati sul meteo: livello di irrigazione attuale (%), restrizioni meteo e media multi-giorno (solo per programmi a intervallo). |
| **Attivare intervallo di date** | Limitare l'esecuzione del programma a un intervallo di date. Esempi: `05/15–09/15` (15 maggio–15 settembre); `11/10–02/20` (10 novembre–20 febbraio dell'anno successivo). |
| **Ora di inizio** | Prima ora di avvio (ad es. `8:15`). Supporta anche **alba/tramonto** con offset opzionale. |

---

### Tipi di programma

| Tipo | Descrizione |
|-----|-------------|
| **Settimanale** | Esecuzione nei **giorni della settimana** selezionati. |
| **Intervallo** | Esecuzione **ogni N giorni** (1–128). Con “Inizia tra”: offset relativo a oggi (0 = oggi, 1 = domani ecc.). La media multi-giorno della correzione meteo si applica a questo tipo. |
| **Singolo** | Programma monouso che si **cancella automaticamente** al termine. |
| **Mensile** | Esecuzione in un giorno specifico di **ogni mese** (1 = primo giorno, 0 = ultimo giorno). |
| **Giorni dispari** | Esecuzione solo nei giorni dispari (salta il 31 e il 29 febbraio). |
| **Giorni pari** | Esecuzione solo nei giorni pari. |

---

### Tempi di esecuzione delle zone

Durata per zona da **1 secondo a 64.800 secondi (18 ore)**.

Supporta anche l'uso di **dall'alba al tramonto** o **dal tramonto all'alba** come durata.

---

### Orari di avvio aggiuntivi

| Opzione | Descrizione |
|--------|-------------|
| **Fissi** | Fino a 3 cicli aggiuntivi in orari qualsiasi della giornata. |
| **Ripetuti** | Ripetizione a intervalli regolari (ad es. ogni 45 minuti per altri 8 cicli). Utile per il metodo “cycle and soak” con tempi di irrigazione lunghi. Può proseguire oltre la mezzanotte. |

---

## Anteprima programma

Con **Menu del piè di pagina → Anteprima programmi** (`Alt+V`) puoi visualizzare tutti i programmi.

- **Pianificazione odierna** mostrata per impostazione predefinita; usa ⬅️/➡️ per sfogliare gli altri giorni.
- **Ora attuale** come linea verticale rosa. È possibile fare zoom e spostarsi.
- **Barre colorate** mostrano tempi di esecuzione e nomi dei programmi; toccando una barra si apre l'editor del programma.

**Precisione della simulazione**: l'anteprima usa la stessa logica di pianificazione del firmware e tiene conto di zone master, ritardo tra zone, regolazioni on/off del master e gruppi sequenziali.

**Meteo ed eventi dinamici**:
- Ritardo pioggia e sensori vengono ignorati (dipendono da condizioni in tempo reale).
- I programmi con “Usa correzione meteo” attivo vengono scalati in base al livello di irrigazione attuale:
  - **Manuale**: la stessa % vale per tutti i giorni dell'anteprima.
  - **Zimmerman/ETo**: la % attuale vale solo per oggi; tutti gli altri giorni assumono 100%.
  - Restrizioni meteo e medie multi-giorno valgono solo per la pianificazione di oggi.

---

## Annotazioni nel nome del programma

### Annotazioni sull'ordine

Per impostazione predefinita un programma esegue le zone in ordine crescente di indice. Aggiungi al nome del programma `>` seguito da una lettera per cambiare l'ordine:

| Codice | Ordine |
|--------|------------|
| `>I` | Decrescente per indice zona |
| `>n` | Crescente per nome zona |
| `>N` | Decrescente per nome zona |
| `>r` | Ordine casuale |
| `>a` | Alternanza crescente/decrescente per indice |
| `>A` | Alternanza decrescente/crescente per indice |
| `>t` | Alternanza crescente/decrescente per nome |
| `>T` | Alternanza decrescente/crescente per nome |

**Esempio**: un programma chiamato `Giardino estivo >t` viene eseguito la prima volta in ordine crescente per nome, la volta successiva in ordine decrescente e poi continua alternando.

### Annotazioni di riavvio

Nomi di programma speciali attivano riavvii automatici:

| Nome | Azione |
|------|--------|
| `:>reboot` | Riavvio quando il controller è inattivo (nessuna zona attiva). |
| `:>reboot_now` | Riavvio immediato, indipendentemente dalle zone attive. |

Entrambe le azioni vengono **ritardate di un minuto rispetto all'orario pianificato**. Nel programma deve essere presente almeno una zona con tempo di esecuzione diverso da zero (ma non verrà realmente eseguita).

**Esempio**: un programma chiamato `:>reboot` con avvio giornaliero alle `2:00` → il controller si riavvia ogni giorno alle 2.

---

## Correzione meteo

### Metodi di regolazione

| Metodo | Descrizione |
|---------|-------------|
| **Manuale** (predefinito) | Imposta manualmente il livello di irrigazione (%). |
| **Zimmerman** | Calcolo automatico basato su temperatura, umidità e precipitazioni. |
| **ETo (evapotraspirazione)** | Calcolo basato sulla misura dell'evaporazione. |
| **Personalizzato** | Script meteo personalizzato. |

### Restrizioni meteo

Disponibili per tutti i metodi di regolazione (compreso Manuale):

| Restrizione | Descrizione |
|-------------|-------------|
| **Pioggia** | Salta l'irrigazione se la previsione totale di pioggia supera il valore impostato in N giorni (ad es. 12,7 mm nei prossimi 3 giorni). Valore 0 = regola disattivata. |
| **Temperatura** | Salta l'irrigazione se la temperatura attuale è inferiore al valore impostato (ad es. 10 °C). Valore -40 = regola disattivata. |
| **Regola California** | Legacy: salta l'irrigazione se nelle ultime 48 ore sono caduti >2,54 mm di pioggia. |

### Provider dati meteo

| Provider | Caratteristica |
|----------|-------------|
| **Apple** (predefinito) | Mondiale, previsione a 10 giorni |
| **OpenMeteo** | Open source, mondiale |
| **AccuWeather** | Richiede API key |
| **Weather Underground (WU)** | Richiede API key + località PWS |
| **DWD** | Solo per la Germania |

---

## Gruppi sequenziali e funzionamento parallelo

OpenSprinkler supporta sia il funzionamento **sequenziale** sia quello **parallelo** delle zone:

| Gruppo | Comportamento |
|--------|-----------|
| **Gruppo A** (predefinito) | Tutte le zone del gruppo A vengono eseguite in sequenza |
| **Gruppi A–D** | Le zone in gruppi diversi vengono eseguite contemporaneamente |
| **Parallelo (P)** | La zona funziona indipendentemente da tutte le altre |

**Esempio**: zone 1–3 nel gruppo A, zone 4–6 nel gruppo B → i gruppi A e B possono irrigare contemporaneamente.

> 💡 **Nota sui firmware più vecchi**: le versioni precedenti avevano un semplice flag “Sequenziale”. È stato sostituito dal sistema multi-gruppo, che offre maggiore flessibilità.

---

## Programma singolo (Run-Once)

**Menu del piè di pagina → Programma singolo** (`Alt+R`):

- Caricare i tempi da un programma esistente oppure inserirli manualmente.
- Vengono applicati tutti gli attributi rilevanti delle zone (master, gruppo sequenziale ecc.).
- Opzione: applicare il livello di irrigazione attuale (%).
- Se il programma è impostato come **Ripetuto**, il sistema crea automaticamente un programma singolo.
- **Opzioni di pianificazione** se sono già in esecuzione altre zone:
  - **Accoda**: esegue dopo le zone già presenti.
  - **Inserisci all'inizio**: esegue ora e mette in pausa le altre.
  - **Sostituisci**: esegue ora e interrompe le altre.

### Avviare un programma tramite pulsanti

I programmi possono essere avviati anche senza Wi‑Fi usando i pulsanti del controller:

1. **Tieni premuto B3** finché compare “**Avvia programma**”.
2. Premi ripetutamente **B3** per scorrere i programmi disponibili.
3. **Tieni premuto B3** per avviare il programma selezionato.

### Creare un programma manuale

Un programma che non parte mai automaticamente ma può essere avviato manualmente:

Crea un nuovo programma e impostalo su **Disattivato**. Rimarrà comunque disponibile per avvii manuali e programmi singoli.

---

## Prossimi passi

- [[it/Bedienoberfläche|Interfaccia utente]] – Web UI e controllo delle zone
- [[it/Optionen|Opzioni]] – Impostazioni meteo e tutte le opzioni
- [[it/FAQ|FAQ]] – Domande frequenti sui programmi
