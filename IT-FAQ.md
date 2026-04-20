# Domande frequenti (FAQ)

> Qui trovi le risposte alle domande più frequenti su OpenSprinkler. Per il supporto tecnico visita il [portale di supporto](https://support.openthings.io) oppure il [forum della community](https://opensprinkler.com/forums/).

---

## Prima dell'acquisto

**Che cos'è OpenSprinkler?**

OpenSprinkler è un controller di irrigazione open source basato sul web, un sostituto completo dei tradizionali programmatori per irrigazione. Vantaggi:

- **Interfaccia utente intuitiva**: utilizzo tramite browser e app gratuite invece di pulsanti e interruttori.
- **Accesso remoto**: accesso da ovunque – a casa, in ufficio o in viaggio.
- **Controllo intelligente**: usa dati meteo in tempo reale per adattare automaticamente l'irrigazione (si ferma con la pioggia, si adatta a temperatura e umidità).
- **Opzioni di connettività**: Wi‑Fi ed Ethernet cablata. Funziona in locale senza cloud oppure con accesso remoto cloud opzionale.
- **Espandibile**: controller principale con 8 zone, espandibile fino a 72 (OS v3.x) oppure 200 (OSPi).
- **Funzioni avanzate**: MQTT, zone remote, zone HTTP(S), notifiche e-mail, stazioni RF, sensore di flusso, due zone master, orari di avvio ripetuti, supporto multilingua.

---

**Per chi è adatto OpenSprinkler?**

Per clienti privati e professionali: giardinieri, agricoltori, campi da golf, tecnici del settore e appassionati di elettronica. Il sistema scala da poche zone a grandi impianti multi-zona / multi-controller.

---

**Quali varianti hardware esistono?**

| Modello | Descrizione |
|--------|-------------|
| **OpenSprinkler 3.x AC** | Trasformatore 24VAC (arancione/rosso), elettrovalvole standard e relè pompa |
| **OpenSprinkler 3.x DC** | Alimentatore DC (6–24 VDC; v3.4: USB-C), valvole standard 24VAC + valvole DC non latch |
| **OpenSprinkler 3.x Latch** | Alimentatore DC, solo per solenoidi latch |
| **OpenSprinkler Pi (OSPi)** | Basato su Raspberry Pi, fino a 200 zone, maggiore libertà di configurazione |

---

**Come scelgo tra modello AC/DC/Latch?**

- **Hai un relè pompa?** → modello AC (supporta tutti i relè pompa 24VAC). Anche DC con relè a stato solido (SSR) è possibile.
- **Hai valvole latch?** → solo il modello Latch supporta i solenoidi latch.
- **Altrimenti**: scegli AC o DC. Entrambi funzionano con valvole standard 24VAC. Il DC è più flessibile (indipendente dalla rete, adatto al solare); l'AC è la sostituzione più semplice con cablaggio 24VAC esistente.

---

**Quante zone sono supportate?**

Il controller principale supporta **8 zone**; ogni espansione aggiunge **16 zone**. Massimo: **72 zone** su OS 3.x e **200 zone** su OSPi.

---

**Ho 12 zone. Di cosa ho bisogno?**

Un controller principale (8 zone) e un'espansione (altre 16) = 24 zone. Nota: OpenSprinkler usa zone master definite via software, quindi una zona master conta come zona propria (ad es. 12 zone + master = 13 zone).

---

**Quanti programmi e orari di avvio sono supportati?**

Fino a **40 programmi**. Ogni programma supporta:
- Tempi di esecuzione per stazione (0–18 h, **precisione al secondo**)
- Pianificazioni settimanali, mensili, singole o a intervallo
- Fino a 4 orari fissi di avvio, oppure orari ripetuti con numero arbitrario di ripetizioni

---

**La funzione meteo funziona anche fuori dal Nord America?**

Sì. Puoi scegliere tra diversi provider meteo (Apple, OpenMeteo, AccuWeather, Weather Underground, DWD ecc.), la maggior parte disponibili in tutto il mondo.

---

**Serve una connessione cloud?**

No. Per impostazione predefinita si collega solo al Wi‑Fi locale e **non dipende da Internet**. La connessione cloud è opzionale e serve solo per l'accesso remoto.

---

**Ci sono costi di abbonamento?**

No. OpenSprinkler è un acquisto una tantum. Tutte le funzioni sono **gratuite** senza costi ricorrenti.

---

**Quale Wi‑Fi è supportato?**

OS v3.x è compatibile con reti **Wi‑Fi a 2,4 GHz**. **Il 5 GHz al momento non è supportato**. Assicurati che il router trasmetta a 2,4 GHz (la maggior parte dei router dual-band supporta entrambe le frequenze).

---

**Cosa distingue OpenSprinkler dalla concorrenza?**

- Interfaccia web integrata per controllo locale – nessun obbligo di cloud.
- Funzioni avanzate: precisione al secondo, funzionamento parallelo delle zone, più sensori e zone master, pausa, sensore di flusso, notifiche e-mail, tipi di zona speciali (Remote, RF, HTTP(S)).
- Wi‑Fi ed Ethernet cablata.
- Espansione economica fino a 72 zone (o 200 con OSPi).
- Accesso cloud opzionale – il controller funziona anche senza Internet.
- **Hardware e software open source**: file di progetto accessibili pubblicamente.

---

## Hardware e modelli

**Quali sono le differenze tra le versioni?**

| Caratteristica | OS v3.x AC/DC/Latch | OSPi |
|-------------|---------------------|------|
| Compatibilità valvole | AC/DC: 24VAC. DC: anche DC non latch. Latch: solo valvole latch | 24VAC |
| Alimentazione | AC: 24VAC; DC/Latch: DC 6–24V | 24VAC |
| Numero di stazioni | 8 (espandibile a 72) | 8 (espandibile a 200) |
| Processore | ESP8266 / ESP32-C5 | Raspberry Pi |
| Connettività | Wi‑Fi 2,4 GHz + LAN opzionale | Connettività del Raspberry Pi |
| Assemblaggio | Completamente assemblato | Raspberry Pi da fornire a cura dell'utente |

---

**Quali valvole sono supportate?**

- **Modello AC (incl. OSPi)**: elettrovalvole standard 24VAC, valvole a sfera motorizzate (24VAC), relè di avvio pompa, sensori radio con 24VAC.
- **Modello DC**: elettrovalvole standard 24VAC, valvole DC non latch, valvole a sfera motorizzate (DC), relè a stato solido DC.
- **Modello Latch**: esclusivamente solenoidi latch (due fili di colore diverso, ad es. nero e rosso).

---

**Sono supportate le valvole a sfera motorizzate?**

Sì. I tipi “2 fili Auto-Return” e “2 fili 9–24V AC/DC” sono compatibili direttamente. Anche il tipo “3 fili 9–24V AC/DC” è compatibile, ma richiede 2 zone (per apertura e chiusura).

---

**Esistono stazioni master / pompa?**

Sì: **due indipendenti**, definite via software come zone master/pompa. Qualsiasi zona può essere definita come master.

---

**Posso inserire due fili in una singola uscita di zona?**

Sì, ma in questo caso quelle due zone si attiveranno sempre insieme.

---

**Quali sensori sono supportati?**

OpenSprinkler ha due porte sensore, ciascuna configurabile in modo indipendente come:
- **Sensore pioggia** (normalmente aperto o chiuso)
- **Sensore di flusso** (contatto pulito a 2 fili; alcuni tipi a 3 fili)
- **Sensore digitale di umidità del terreno** (segnale binario)
- **Interruttore di avvio programma**

---

**Sono supportati i sensori analogici di umidità del terreno?**

Non direttamente. OpenSprinkler accetta solo sensori con segnale digitale (High/Low). Per i sensori analogici usa l'[adattatore analogico-digitale](https://opensprinkler.com/product/a2dadapter/).

---

**Qual è la lunghezza massima del cavo tra controller e valvole?**

| Sezione del cavo | Lunghezza massima |
|-----------------|---------------|
| 0,5 mm² (20 AWG) | ca. 200 m (700 ft) |
| 0,75 mm² (18 AWG) | ca. 300 m (1000 ft) |
| 1,0 mm² (16 AWG) | ca. 450 m (1500 ft) |

---

**Qual è la lunghezza massima del cavo tra controller principale e scheda di espansione?**

Dipende dalla sezione del cavo. Il cavo in dotazione è 24 AWG, lungo circa 38 cm. Connessioni più lunghe sono possibili con un cablaggio adeguato (ad es. cavo Ethernet).

---

## Installazione e cablaggio

**Sono nuovo ai sistemi di irrigazione. Come si installa?**

OpenSprinkler sostituisce un controller esistente. L'installazione fai-da-te è semplice:
1. Etichetta e rimuovi con cura i fili dal vecchio controller.
2. Monta OpenSprinkler e ricollega i fili.
3. Collega il dispositivo al router (Wi‑Fi o LAN).
4. Guarda i video tutorial sulla [pagina di supporto](https://opensprinkler.com/support/).

In caso di nuova installazione senza cablaggio esistente: ogni valvola ha due fili – uno a COM, uno a un'uscita di zona.

---

**Il controller è impermeabile?**

No. Per installazioni esterne usa un contenitore resistente alle intemperie.

---

**A cosa servono LCD e pulsanti?**

Il display LCD mostra ora, stato di zone/controller/sensori. Con i pulsanti puoi visualizzare l'IP, eseguire un factory reset e avviare manualmente i programmi.

---

**Come visualizzo l'indirizzo IP?**

Premi il pulsante **B1** → l'indirizzo IP viene mostrato sul display LCD.

---

**Come avvio un programma tramite i pulsanti?**

**Tieni premuto B3** finché compare “Avvia programma”, poi segui le istruzioni sul display LCD.

---

**Cosa succede in caso di interruzione di corrente?**

Programmi e impostazioni sono salvati nella memoria non volatile (flash) e restano disponibili anche in caso di blackout.

---

**Possono funzionare più zone contemporaneamente?**

Sì. Le zone del gruppo **Parallelo (P)** possono funzionare contemporaneamente ad altre zone. Numero testato internamente: fino a 8. Consiglio: massimo 4 contemporaneamente (a seconda della potenza dell'alimentatore e dell'assorbimento delle valvole).

---

**OpenSprinkler può controllare altri dispositivi?**

Sì. Il firmware supporta stazioni GPIO/HTTP(S)/RF: può commutare un pin GPIO, inviare un comando HTTP(S) oppure controllare prese radio RF. In questo modo si possono gestire luci, riscaldamenti, pompe e ventilatori. Sono utilizzabili anche relè 24VAC.

---

**Esistono protezioni da sovra/sottocorrente?**

Sì. Il firmware attuale supporta un limite di sovracorrente configurabile (ferma le zone se superato) e un avviso di sottocorrente. Entrambi aiutano nella diagnosi di valvole e cablaggi difettosi.

---

## Wi‑Fi e rete

**Ho il Wi‑Fi integrato? E per Ethernet cablata?**

Sì, OpenSprinkler v3.x include il Wi‑Fi (ESP8266). È disponibile un modulo Ethernet opzionale. Le opzioni di rete di OSPi dipendono dal Raspberry Pi utilizzato.

---

**Ho bisogno di un router Wi‑Fi?**

Di solito colleghi il controller a un router (Wi‑Fi o LAN). Senza router, OS v3.x può funzionare in **modalità AP** (hotspot proprio). Le funzioni che dipendono da Internet (come il meteo) non funzionano in pura modalità AP.

---

**Come accedo a OpenSprinkler?**

OpenSprinkler ha un'interfaccia web integrata che funziona in qualsiasi browser moderno. Inserisci l'indirizzo IP nel browser. Oppure usa l'app gratuita OpenSprinkler (iOS, Android, macOS).

Per l'accesso remoto: attiva un token **OTC (OpenThings Cloud)** nelle impostazioni.

---

**OpenSprinkler può funzionare offline senza Internet?**

Sì. Dopo la configurazione, OpenSprinkler esegue tutti i programmi offline. Il controller ha un orologio in tempo reale con batteria integrata. I programmi possono essere avviati manualmente anche tramite i pulsanti.

---

**Sono supportate le notifiche push?**

Sì. Il firmware attuale supporta notifiche tramite **e-mail**, **MQTT** e **IFTTT**.

---

**Più OpenSprinkler possono comunicare tra loro?**

Sì. Il firmware supporta le “Remote Stations”: un OpenSprinkler agisce come master e invia comandi agli altri controller.

---

## Programmi e irrigazione

**Come imposto un IP statico?**

Consigliato: **riservazione DHCP** sul router (associazione IP-MAC). In alternativa: disattiva DHCP sul controller e inserisci manualmente IP statico + IP gateway.

---

**Le zone funzionano insieme o in sequenza?**

Per impostazione predefinita in sequenza (tutte le zone nel gruppo A). Puoi assegnare le zone a gruppi diversi (A–D) oppure al gruppo Parallelo (P) per permettere l'esecuzione simultanea.

---

**Cosa significa “% irrigazione”?**

È un fattore di scala globale per tutti i tempi di esecuzione. Con il 75%: tutti i tempi vengono moltiplicati per 0,75. Vale solo per i programmi in cui è attivata l'opzione “Usa correzione meteo”.

---

**Come creo un programma singolo?**

**Menu del piè di pagina → Programma singolo** (`Alt+R`). Inserisci i tempi di esecuzione e avvia. Il programma non viene salvato in modo permanente.

---

**Cosa succede se un programma e un avvio manuale sono attivi contemporaneamente?**

Puoi scegliere: **Accoda** (dopo le zone esistenti), **Inserisci all'inizio** (subito, mettendo in pausa le altre) oppure **Sostituisci** (subito, interrompendo le altre).

---

## Sensori

**Quali combinazioni di sensori sono possibili?**

Due porte sensore indipendenti (SN1, SN2). Ciascuna può essere configurata come: sensore pioggia, sensore di umidità del terreno, interruttore programma o sensore di flusso.

---

**Come uso un sensore di flusso?**

Collega un sensore di flusso a contatto pulito a 2 fili a **SN1 + GND**. Inserisci nelle opzioni **impulsi/volume** dal datasheet del sensore. Il firmware registrerà automaticamente la portata dopo ogni esecuzione di zona.

---

**Posso usare sensori analogici?**

Non direttamente. Usa l'[adattatore analogico-digitale](https://opensprinkler.com/product/a2dadapter/) per convertire un segnale analogico in un segnale digitale ON/OFF con soglia regolabile.

Per il supporto avanzato ai sensori analogici: [[IT-Analog-Sensor-API|API sensori analogici]].

---

## Cloud e accesso remoto

**Come configuro l'accesso remoto?**

Configura un token OTC (OpenThings Cloud) nelle opzioni (Opzioni → Integrazione → OTC). Inserisci il token nell'app OpenSprinkler al posto dell'indirizzo IP. Non serve il port forwarding.

---

**Come integro OpenSprinkler nel mio sistema smart home?**

- **MQTT**: gli eventi di irrigazione vengono pubblicati via MQTT (Opzioni → Integrazione → MQTT).
- **Home Assistant**: tramite MQTT oppure tramite l'integrazione ufficiale HA.
- **OpenHAB**: tramite il binding OpenSprinkler (vedi [[IT-OpenHAB|OpenHAB]]).
- **Node-RED**: tramite API HTTP o MQTT.
- **Alexa/Google Home**: tramite ESP RainMaker (vedi [[IT-RainMaker|RainMaker]]).
- **IFTTT**: inserisci la chiave Webhooks nelle opzioni di integrazione.

Panoramica completa in [[IT-Heimautomatisierung|Domotica]].

---

## Aspetti tecnici

**Come eseguo un aggiornamento firmware?**

- **OS v3.x**: aggiornamento Over-the-Air (OTA) tramite Wi‑Fi o LAN.
- **OSPi**: aggiornamenti via rete o tramite script.

Guida dettagliata in [[IT-Firmware-Update|Aggiornamento firmware]].

---

**Un aggiornamento firmware cancella le impostazioni?**

- **Aggiornamenti di versione puntuale** (ad es. `2.2.0` → `2.2.1`): attivano automaticamente un **factory reset**.
- **Aggiornamenti del numero build** (ad es. `2.2.1(2)` → `2.2.1(4)`): le impostazioni restano intatte.

> ⚠️ Esegui sempre un backup della configurazione prima di ogni aggiornamento!

---

**Come eseguo un factory reset?**

- **OS v3.x**: riavvia il controller; quando compare il logo OpenSprinkler, **tieni premuto B1** finché compare “Factory Reset?”; conferma con Sì; **tieni premuto B3** fino al riavvio.
- **OSPi**: elimina `done.dat` nella cartella del firmware e riavvia il Pi.

---

**Posso creare la mia app / integrazione Home Assistant?**

Sì. È disponibile la [documentazione completa della OpenSprinkler API](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/221_4_api/). Nel wiki trovi anche una [[IT-API-Referenz|Riferimento API]].

---

**Come posso aiutare con la traduzione?**

La localizzazione linguistica di OpenSprinkler è guidata dalla community. Apri la pagina **Informazioni** nella Web UI → trova il link alla localizzazione.

---

**Dove trovo documentazione e codice sorgente?**

| Risorsa | Link |
|-----------|------|
| Manuale utente | [[IT-Installation|Installazione]], [[IT-Bedienoberfläche|Interfaccia utente]], [[IT-Programme|Programmi]] |
| Riferimento API | [[IT-API-Referenz|Riferimento API]] |
| Repository GitHub | [github.com/opensprinklershop/OpenSprinkler-Firmware](https://github.com/opensprinklershop/OpenSprinkler-Firmware) |
| Video tutorial | [Pagina di supporto](https://openthings.freshdesk.com/support/solutions/articles/5000860920) |
| Forum della community | [opensprinkler.com/forums](https://opensprinkler.com/forums/) |

---

## Prossimi passi

- [[IT-Schnellstart|Avvio rapido]] – Messa in funzione rapida
- [[IT-Troubleshooting|Troubleshooting]] – Risoluzione dei problemi
- [[IT-Installation|Installazione]] – Guida di installazione dettagliata
