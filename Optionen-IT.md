# Opzioni del controller

> Raggiungibile tramite: menu del piè di pagina → **Modificare opzioni** (`Alt+O`)

In questa pagina trovi una descrizione completa di tutte le impostazioni del controller OpenSprinkler.

---

## Impostazioni di sistema

- **Posizione:** tocca *Posizione* per aprire una mappa e cercare il tuo indirizzo; oppure fai clic sull'icona matita ✏️ per inserire manualmente le coordinate GPS.
  - **Posizione PWS:** se usi **WUnderground (WU)** come provider meteo, devi selezionare una località **Personal Weather Station (PWS)**.
    1. Inserisci prima una **WU API key** valida nella scheda [Meteo e sensori](#meteo--sensori) e inviala.
    2. Torna alle impostazioni della posizione: le località PWS disponibili appariranno come **punti blu** sulla mappa.
    3. Fai clic su uno dei punti blu per selezionarlo come località PWS.
- **Fuso orario:** fuso orario e ora legale vengono rilevati automaticamente in base alla posizione (tramite interrogazioni meteo; serve Internet), perciò il menu a discesa è disattivato per impostazione predefinita.
  - Per **sovrascrivere manualmente**, cancella il campo posizione (icona X ✖️): il fuso orario diventerà modificabile.
- **Abilitare registrazione log:** salva i dati di log nella memoria flash interna (attivo per impostazione predefinita).

---

## Impostazioni dell'app

Queste impostazioni vengono salvate localmente nell'app/interfaccia utente e non influenzano il controller.

| Impostazione | Descrizione |
|:------------|:-------------|
| **Usa sistema metrico / orario 24 ore** | Scegliere il sistema di unità preferito (imperiale o metrico) e il formato orario (12h o 24h). Il rilevamento automatico è quello predefinito. |
| **Ordinare le stazioni per gruppo / nome** | Ordinare le zone nella homepage in base ai gruppi sequenziali e/o ai nomi (anziché solo per indice). |
| **Mostrare disattivate** | Attivare/disattivare la visibilità di stazioni e programmi disattivati. |
| **Mostrare numero stazione** | Visualizzare l'indice numerico accanto al nome della zona. |

---

## Configurare il master

Il firmware supporta fino a **due stazioni master indipendenti** con impostazioni personalizzabili:

| Impostazione | Descrizione |
|:------------|:-------------|
| **Stazione master** | Scegli una zona come master (relè pompa). Può essere definita qualsiasi zona. Una zona master si attiva insieme alle altre zone. |
| **Impostazione accensione master** | Regola con precisione quando il master **si accende** (`−600` a `+600` secondi, passi di 5 secondi). Esempio: `+15` → il master si accende 15 secondi **dopo** l'avvio della zona associata. `−60` → il master si accende 60 secondi **prima** dell'avvio della zona. |
| **Impostazione spegnimento master** | Come sopra, ma per il momento di **spegnimento** del master. |

---

## Gestione zone

| Impostazione | Descrizione |
|:------------|:-------------|
| **Numero di stazioni** | OpenSprinkler rileva automaticamente le zone disponibili (incluse le espansioni), ma il numero deve essere configurato manualmente. Può superare le zone fisiche per includere **zone virtuali** (Remote, HTTP, RF, GPIO). Predefinito: `8` zone. |
| **Ritardo stazioni** | Intervallo di tempo tra zone consecutive (`−600` a `+600` s, passi di 5 secondi). Predefinito: `0`. Esempio: `+60` → la zona successiva parte 1 minuto **dopo** la precedente. `−15` → la zona successiva parte 15 secondi **prima** della fine della precedente (sovrapposizione). |

---

## Meteo & sensori

### Metodo di regolazione

| Metodo | Descrizione |
|:--------|:-------------|
| **Manuale** (predefinito) | Impostare manualmente **% irrigazione**. |
| **Zimmerman** | Calcolo automatico basato su temperatura, umidità e precipitazioni. |
| **ETo (evapotraspirazione)** | Calcolo basato sulla misura dell'evaporazione. |
| **Personalizzato** | Script meteo personalizzato (URL personalizzato). |

Spiegazioni dettagliate sono disponibili su [OpenSprinkler Support](https://openthings.freshdesk.com/support/solutions/articles/5000823370).

### Adattare i programmi a intervallo in base alla media di più giorni

Disponibile per **Zimmerman** o **ETo**. Consente ai programmi a intervallo di usare il **valore medio di irrigazione** sull'intero intervallo del programma invece del solo valore del giorno precedente.

- **Esempio:** un programma con intervallo di 4 giorni usa la media degli ultimi 4 giorni.
- Si applica solo se l'adattamento meteo è attivato per il programma.
- Limitato dai dati storici disponibili del provider (ad es. Apple = 10 giorni).
- Le medie multi-giorno vengono mostrate nella **diagnostica di sistema**.

### Restrizioni meteo

Disponibili per tutti i metodi di regolazione (compreso Manuale):

| Restrizione | Descrizione |
|:-------------|:-------------|
| **Pioggia** | Salta l'irrigazione se la **previsione totale di pioggia** supera una quantità definita in un certo numero di giorni (ad es. 0,5 pollici nei prossimi 3 giorni). Valore `0` = regola disattivata. |
| **Temperatura** | Salta l'irrigazione se la **temperatura attuale** scende sotto un valore definito (ad es. 10 °C). Valore `−40` = regola disattivata. |
| **Regola California** | Regola legacy – salta l'irrigazione se nelle ultime 48 ore ci sono stati >0,1" di pioggia. |

Le restrizioni meteo attive vengono visualizzate nella homepage e nella diagnostica di sistema.

### Provider dati meteo

| Provider | Descrizione |
|:---------|:-------------|
| **Apple** (predefinito) | Mondiale, previsione a 10 giorni |
| **OpenMeteo** | Open source, mondiale |
| **AccuWeather** | Richiede API key |
| **Weather Underground (WU)** | Richiede API key + località PWS |
| **DWD** | Solo per la Germania |

### % irrigazione

Fattore di scala globale per i tempi di irrigazione. Predefinito: `100%`.

- Modificabile direttamente solo con il metodo di regolazione **Manuale**.
- Esempio: `75%` → tutti i tempi di irrigazione vengono moltiplicati per 0,75.
- Vale solo per i programmi con **adattamento meteo** attivato.

---

## Configurazione sensori

OpenSprinkler supporta **due sensori indipendenti** (`SN1`, `SN2`) con tipi configurabili:

| Tipo di sensore | Funzione | Collegamento |
|:----------|:---------|:----------|
| **Sensore pioggia** | Ferma l'irrigazione in caso di pioggia | SN1/SN2 + GND |
| **Sensore di umidità del terreno** | Ferma l'irrigazione quando il terreno è sufficientemente umido (segnale binario) | SN1/SN2 + GND |
| **Interruttore programma** | Avvia il programma 1 (SN1) o il programma 2 (SN2) con la pressione di un pulsante | SN1/SN2 + GND |
| **Sensore di flusso** | Misura portata e volume totale (solo SN1) | SN1 + GND (2 fili) oppure GND/+5V/SN1 (3 fili) |

> ⚠️ **Importante:** collega i cavi del sensore a **SN + GND**. **NON** collegare i fili del sensore a **COM**! OpenSprinkler usa **GND** (non COM) come collegamento comune per gli ingressi sensore.

### Sensore pioggia / suolo

- Seleziona **Normalmente aperto** oppure **Normalmente chiuso** (tipo più comune).
- Supporta solo sensori con **segnali binari ON/OFF** (interruttori a contatto pulito).
  - Per i **sensori analogici**: usa un [adattatore analogico-digitale](https://opensprinkler.com/product/a2dadapter/), che converte un segnale analogico in ON/OFF con soglia regolabile.
- **Ritardo di attivazione:** il sensore deve restare attivo per una durata minima prima dell'intervento (evita falsi allarmi).
- **Ritardo di disattivazione:** tempo di mantenimento dopo la disattivazione del sensore (prolunga lo stato attivo).

### Sensore di flusso

- Supporta tutti i **sensori di flusso a 2 fili con contatto pulito** (consigliato): collega entrambi i fili a **SN1 + GND**.
- Supporta anche **sensori a 3 fili** con +5V: `GND` (nero) → `GND`, `5V` (rosso) → `+5V` (VIN), `Dati` (giallo) → `SN1`.
- **Frequenza impulsi di flusso:** si trova nel datasheet del sensore (per convertire il numero di impulsi in volume d'acqua).
- La frequenza del segnale non deve **superare i 50 Hz**, altrimenti possono verificarsi imprecisioni.
- Per la **misurazione analogica dell'umidità del terreno** usa un [adattatore analogico-digitale](https://opensprinkler.com/product/a2dadapter/).

---

## Integrazioni

| Integrazione | Descrizione |
|:------------|:-------------|
| **OTC** | Token OpenThings Cloud per accesso remoto. Vedi [articolo di supporto OTC](https://openthings.freshdesk.com/support/solutions/articles/5000879535). |
| **MQTT** | Configurare broker MQTT (server, porta, utente, password, topic). Vedi [articolo di supporto MQTT](https://openthings.freshdesk.com/support/solutions/articles/5000859089). |
| **E-mail** | Server SMTP, mittente, destinatario per notifiche e-mail. Vedi [articolo di supporto e-mail](https://openthings.freshdesk.com/support/solutions/articles/5000889759). |
| **IFTTT** | Chiave Webhooks per applet IFTTT. Vedi [articolo di supporto IFTTT](https://openthings.freshdesk.com/support/solutions/articles/5000716372). |
| **Eventi di notifica** | Configura gli eventi che attivano le notifiche. Vedi [[Benachrichtigungs-Ereignisse-IT|Eventi di notifica]]. |

> ⚠️ **Nota d'uso:** attivare troppi eventi o troppi metodi di notifica può causare ritardi notevoli, mancate risposte o persino la perdita di brevi cicli di irrigazione.

- **Nome dispositivo:** un nome personalizzato per questo controller, mostrato nella homepage e nelle notifiche.

---

## Schermo LCD

| Impostazione | Descrizione |
|:------------|:-------------|
| **Luminosità in standby** | Regola la luminosità del display LCD quando il controller è inattivo. Ridurla prolunga la vita del display. Valore `0` spegne completamente il display in inattività. Premendo un pulsante qualunque il display si riattiva. |

---

## Impostazioni avanzate

| Impostazione | Descrizione |
|:------------|:-------------|
| **Porta HTTP** | Cambiare la porta HTTP del dispositivo. Predefinita: `80`. |
| **Soglia di sottocorrente** | Genera una notifica di sottocorrente se il consumo di corrente di una zona (`mA`) al termine dell'esecuzione scende sotto questo valore (ad es. filo rotto o elettrovalvola difettosa). Predefinito: `100 mA`. Valore `0` disattiva il rilevamento. |
| **Limite di sovracorrente** | Genera un allarme di sovracorrente se il consumo supera in qualsiasi momento questo valore in `mA`. Se rilevato all'avvio della zona: la zona interessata viene spenta subito. Se rilevato durante il funzionamento: tutte le zone attive vengono spente. Valore `0` = impostazione di sistema. Valore `2550` (max.) disattiva la funzione (⚠️ **sconsigliato**). |
| **Tempo boost** *(solo DC/Latch)* | Durata dell'aumento di tensione (`0–1000 ms`). Predefinito: `320 ms`. Aumenta questo valore se usi un alimentatore DC debole. |
| **Tensione PD desiderata** *(solo DC v3.4)* | Tensione USB-C PD (Power Delivery) desiderata. Valore `0` = impostazione di sistema. Valore ideale: corrente di mantenimento × resistenza della bobina (ad es. 0,25 A × 30 Ω = 7,5 V). Viene mostrata solo se l'alimentatore supporta PD/PPS/AVS. |
| **Tensione latch on/off** *(solo Latch)* | Tensioni boost per attivare/disattivare i solenoidi latch. Massimo: `24V`. |
| **Indirizzo IP NTP** | Server NTP personalizzato. `0.0.0.0` = impostazione di sistema. |
| **Ignora password** | Se attivato, viene accettata qualsiasi password del dispositivo. |
| **Aggiornamento automatico stazioni speciali** | Invia periodicamente comandi alle stazioni virtuali (RF/Remote/HTTP) per sincronizzarle con il controller principale. |
| **Sincronizzazione NTP** | Sincronizzazione automatica dell'ora. Per impostare manualmente l'ora del dispositivo: disattivarla. |
| **Usa DHCP** | Ottieni automaticamente l'indirizzo IP dal router. **Consiglio: lasciare attivo.** Per IP fisso: usa la riservazione DHCP sul router. Se disattivato, IP statico, gateway, subnet e DNS devono essere inseriti manualmente. |

---

## Reset

| Azione | Descrizione |
|:-------|:-------------|
| **Cancella dati di log** | Cancella tutti i log salvati. |
| **Reimposta tutte le opzioni** | Riporta tutte le opzioni alle impostazioni di fabbrica. |
| **Cancella tutti i programmi** | Elimina tutti i programmi. |
| **Reimposta attributi stazione** | Riporta tutte le impostazioni delle stazioni ai valori di fabbrica. |
| **Reimposta Wi‑Fi** *(solo v3)* | Torna alla modalità Wi‑Fi AP per una nuova configurazione. |

---

## Salvare la configurazione

- **Esporta:** menu laterale → Esporta configurazione → file JSON
- **Importa:** menu laterale → Importa configurazione → selezionare file JSON

> 💡 **Suggerimento:** salva la configurazione prima di ogni aggiornamento firmware!

---

## Prossimi passi

- [[Benachrichtigungs-Ereignisse-IT|Eventi di notifica]] – Tutti i 17 eventi di notifica configurabili
- [[Programme-IT|Programmi]] – Creare e gestire programmi di irrigazione
- [[Firmware-Update-IT|Aggiornamento firmware]] – Aggiornare il firmware
- [[Analog-Sensor-API-IT|API sensori analogici]] – Sensori analogici e Modbus RS485

📖 [opensprinklershop.de](https://opensprinklershop.de/)  |  💬 [Forum](https://opensprinkler.com/forums/)  |  🐛 [Issues](https://github.com/opensprinklershop/OpenSprinkler-Firmware/issues)  |  📦 [GitHub](https://github.com/opensprinklershop/OpenSprinkler-Firmware)
