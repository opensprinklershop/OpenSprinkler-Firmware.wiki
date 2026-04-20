# Installazione e cablaggio

> Questa pagina descrive l'installazione hardware completa di OpenSprinkler: note di sicurezza, cablaggio, schede di espansione e modulo Ethernet opzionale.

---

## Note di sicurezza

> ⚠️ **Modello AC (utenti internazionali)**: usa esclusivamente un **trasformatore 24VAC** adatto alla **tensione di rete del tuo paese**. Un trasformatore inadatto può danneggiare il controller. Se non è disponibile un trasformatore 24VAC adatto, scegli invece il **modello DC** (6–24 VDC; il v3.4 usa USB-C). **Non collegare mai** la tensione di rete direttamente al controller.

> ⚠️ **OpenSprinkler non è impermeabile**: per installazioni esterne montalo assolutamente in un [contenitore resistente alle intemperie](https://www.amazon.com/Orbit-57095-Weather-Resistant-Outdoor-Mounted-Controller/dp/B000VYGMF2).

> 💡 **Video tutorial**: sulla [pagina di supporto OpenSprinkler](https://support.opensprinkler.com) sono disponibili video tutorial.

---

## Interfaccia hardware

### OpenSprinkler v3.4 (modello attuale)

![OpenSprinkler v3.4 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3

![OpenSprinkler v3.0–3.3 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

### OpenSprinkler Pi (OSPi)

![OpenSprinkler Pi Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/ospi20_hardware_interface.jpg)

---

## Schema di cablaggio delle zone

![Zonen-Verkabelungsdiagramm](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

### Fondamenti

- Ogni solenoide di valvola ha **due fili**. Raccogli **un filo di ogni valvola** (sul controller principale e su tutte le espansioni) e riuniscili in un **cavo COM (ritorno comune)**. Collegalo al morsetto **COM** del controller (non a GND).
- OpenSprinkler ha **due morsetti COM**: sono collegati internamente, quindi puoi usare uno qualsiasi dei due.
- Il secondo filo di ciascuna valvola va al relativo collegamento di zona (1, 2, 3 ...).

### Polarità

- Le **valvole AC** non hanno polarità: qualsiasi conduttore può essere COM o conduttore di zona.
- Le **valvole latch sono polarizzate**: collega il **conduttore positivo** (di solito rosso) a **COM** e il conduttore negativo (di solito nero) a un collegamento di zona.
- Alcune valvole DC non latch sono anch'esse polarizzate: positivo → COM, negativo → uscita di zona.

### Valvola master / relè pompa

Se hai una valvola master o un relè di avvio pompa, collegalo a qualsiasi uscita di zona: OpenSprinkler definisce le zone master/pompa via software.

---

## Passaggio 1: Preparazione

Etichetta e rimuovi con cura tutti i fili dal tuo attuale controller di irrigazione. Tipicamente troverai:

- **Fili di alimentazione** (se vuoi continuare a usare l'alimentazione esistente)
- Un **filo COM** (ritorno comune)
- Uno o più **fili di zona**
- (Opzionale) un filo per **zona master / relè di avvio pompa**
- (Opzionale) fili per **sensore pioggia / suolo / flusso**

---

## Passaggio 2: Cablare OpenSprinkler

Osserva le immagini dell'interfaccia hardware sopra e lo schema di cablaggio delle zone.

OpenSprinkler utilizza **morsetti estraibili** per semplificare il cablaggio. Per rimuovere un blocco, afferralo saldamente da un lato, muovilo leggermente e tiralo fuori. Inserisci completamente i fili e stringi bene le viti.

### Alimentazione

| Modello | Collegamento |
|--------|-----------|
| **v3.4 AC** | Trasformatore 24VAC collegato al barrel jack **rosso**. Se hai estremità cavo spelate, usa l'adattatore a morsetto fornito. |
| **v3.0–3.3 AC** | Fili 24VAC collegati al morsetto **arancione**. Nessuna polarità (AC). |
| **v3.4 DC** | Cavo USB-C collegato alla porta USB-C (PWR). |
| **v3.0–3.3 DC e Latch** | Alimentatore DC inserito nel barrel jack **nero**. Nota: il morsetto **COM** è **positivo (+)**. |

### Collegamenti dei sensori

- Collegare i fili del sensore a **SN1 + GND** (oppure **SN2 + GND** per un secondo sensore).
- OpenSprinkler usa **GND** (non COM) come collegamento comune per gli ingressi sensore. **NON collegare i cavi del sensore a COM**.
- Con il **modello AC**: se un sensore richiede alimentazione 24VAC (ad es. sensori radio), i fili di alimentazione possono essere collegati a COM e GND (fornisce 24VAC).
- I **modelli DC e Latch** **non forniscono 24VAC**: tali sensori non possono essere usati direttamente.

---

## Passaggio 3: Schede di espansione (opzionale)

> ⚠️ **Spegni sempre il controller prima di cablare le espansioni!**

> ⚠️ **Verifica il collegamento corretto**: **non** inserire le schede di espansione nel connettore “Ether” (è destinato al modulo Ethernet). Inseriscile solo nel connettore etichettato “Expander”.

![Expander vs. Ethernet-Anschluss](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_vs_ethernet.png)

### Cablaggio dell'espansione

1. Inserisci un'estremità del cavo di collegamento nella **porta di espansione zone** del controller OpenSprinkler (codificata; entra solo in una direzione).
2. L'altra estremità:
   - **OpenSprinkler v3**: a uno dei due lati della scheda di espansione (entrambi equivalenti). Per più espansioni: collega le schede in cascata con altri cavi.
   - **OpenSprinkler Pi (OSPi)**: alla porta **IN** della scheda di espansione. Per più schede: collegale in serie secondo il principio **OUT → IN**.

### Configurare gli interruttori DIP

![DIP-Schalter Konfiguration](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/dip_switch.png)

Per **OpenSprinkler v3** ogni scheda di espansione deve avere un **indice univoco (1–4)**. L'interruttore DIP si trova sul retro della scheda:

| Espansione | Indice | Posizione interruttore DIP |
|-------------|-------|----------------------|
| 1ª espansione | Indice 1 | GIÙ – GIÙ |
| 2ª espansione | Indice 2 | SU – GIÙ |
| 3ª espansione | Indice 3 | GIÙ – SU |
| 4ª espansione | Indice 4 | SU – SU |

> Per **OSPi** non esiste un interruttore DIP: l'indice deriva dall'ordine della catena.

### Assegnazione delle zone

| Dispositivo | Zone |
|-------|-------|
| Controller principale | Zone 1–8 |
| 1ª espansione | Zone 9–24 |
| 2ª espansione | Zone 25–40 |
| 3ª espansione | Zone 41–56 |
| 4ª espansione | Zone 57–72 |

### Impostare il numero di zone nel software

Il firmware rileva automaticamente l'indice di espansione più alto. Tuttavia, il **numero totale di zone deve essere impostato manualmente** nelle impostazioni software:

**Modifica opzioni → Gestione zone → Numero di zone**

Puoi anche attivare più zone di quelle fisicamente presenti: verranno usate come **zone virtuali** (Remote/HTTP(S)/RF). Vedi [[IT-Bedienoberfläche|Interfaccia utente]].

---

## Passaggio 4: Configurare Wi‑Fi / Ethernet

### Wi‑Fi (tutte le versioni OpenSprinkler v3)

1. Al primo avvio (o dopo un reset Wi‑Fi), OpenSprinkler entra in **modalità AP (Access Point)** e trasmette un SSID come `OS_xxxxxx`, mostrato sul display LCD.
2. Collega smartphone/computer a questo SSID aperto.
   - *Android*: se compare “La rete Wi‑Fi non ha accesso a Internet” → scegli **Accetta**.
3. Apri nel browser `192.168.4.1` per accedere alla **pagina di configurazione Wi‑Fi**.
4. Inserisci SSID e password della tua rete domestica. BSSID e canale vengono compilati automaticamente.
5. Fai clic su **Connetti**. Se la connessione riesce, il controller si riavvia in modalità stazione Wi‑Fi.
6. Premi il pulsante **B1** sul controller per visualizzare l'**IP del dispositivo** assegnato. Inserisci questo IP nel browser o nell'app OpenSprinkler.
   - La password predefinita del dispositivo è **opendoor**. Per motivi di sicurezza cambiala subito dopo la configurazione!

### LAN (Ethernet cablata) – da OpenSprinkler v3.2

![Kabelgebundenes Ethernet](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_wired_ether.png)

1. **Spegni il controller principale**.
2. **OpenSprinkler v3.4**: inserisci saldamente il cavo flat nel connettore etichettato **Ether** (sul lato destro del controller). **Non** inserirlo nel connettore di espansione!
3. **OpenSprinkler v3.2–3.3**: collega il cavo flat al modulo Ethernet (codificato; possibile solo in una direzione).
4. Collega un cavo di rete RJ45 dal router al modulo.
5. Accendi il controller. Rileva la rete e si collega automaticamente.

---

## Reimpostare il Wi‑Fi

Ecco come tornare alla modalità AP senza cancellare le altre impostazioni:

- Lascia il controller acceso; **tieni premuto B3**, poi entro 1–2 secondi **premi B2** (come `Ctrl+C`) finché compare “**Ripristinare la modalità AP?**”.
- Conferma con **B3**.
- In alternativa tramite app/Web UI: **Modifica opzioni → Reset → Reimposta Wi‑Fi**.
- Se nessuno dei due metodi funziona: esegui un factory reset (vedi sotto).

---

## Reimpostare la password

Se hai dimenticato la password del dispositivo:

1. Spegni e riaccendi il controller.
2. Non appena compare il **logo OpenSprinkler**, **tieni premuto B3** finché appare “**Opzioni di setup**”.
3. Premi ripetutamente **B3** finché compare “**Ignora password**”. Premi **B1** per scegliere **Sì**.
4. **Tieni premuto B3** finché il controller non si riavvia.
5. Ora puoi accedere con qualsiasi password (o anche vuota).
6. Per motivi di sicurezza imposta subito una nuova password e rimetti “Ignora password” su **No**.

---

## Factory reset

> ⚠️ Un factory reset cancella tutti i programmi, le impostazioni, i log e i dati. Se hai ancora accesso al controller, esporta prima la configurazione (**Menu laterale → Esporta configurazione**).

**OpenSprinkler v3.x:**
1. Spegni e riaccendi il controller.
2. Non appena compare il **logo OpenSprinkler**, **tieni premuto B1** finché compare “**Factory Reset?**”.
3. Imposta la risposta su **Sì**.
4. **Tieni premuto B3** finché il controller non si riavvia.

Dopo il reset: la password predefinita è `opendoor`, il Wi‑Fi è in modalità AP.

**OSPi:**
1. Apri il terminale e vai nella cartella del firmware: `cd ~/OpenSprinkler-Firmware`
2. Elimina `done.dat`: `sudo rm -f done.dat`
3. Riavvia Raspberry Pi.

---

## Configurazione dei sensori (panoramica)

OpenSprinkler supporta **due ingressi sensore indipendenti** (SN1, SN2):

| Tipo di sensore | Descrizione | Collegamento |
|-----------|-------------|-----------|
| **Sensore pioggia** | Ferma l'irrigazione in caso di pioggia | SN1/SN2 + GND |
| **Sensore di umidità del terreno** | Ferma l'irrigazione se il terreno è abbastanza umido (segnale binario) | SN1/SN2 + GND |
| **Interruttore programma** | Avvia il programma 1 (SN1) o il programma 2 (SN2) con la pressione di un pulsante | SN1/SN2 + GND |
| **Sensore di flusso** | Misura la portata in tempo reale (solo SN1) | SN1 + GND (2 fili) oppure GND/+5V/SN1 (3 fili) |

Per i **sensori analogici** (ad es. misurazione analogica dell'umidità del terreno) usa un [adattatore analogico-digitale](https://opensprinkler.com/product/a2dadapter/).

---

## Verificare il rilevamento degli expander

![Expander-Erkennung im Web-UI](https://opensprinkler.github.io/OpenSprinkler-Firmware/assets/images/expander_detect.png)

Dopo aver collegato una scheda di espansione:

1. Riavvia il controller per consentire il rilevamento delle espansioni.
2. Nella Web UI: controlla **Modifica opzioni → Gestione zone → Numero di zone**.
   - Se vengono mostrate più di 8 zone, l'espansione è stata rilevata.
   - Seleziona dal menu a discesa il numero di zone desiderato.

---

## Dati tecnici

| Caratteristica | OpenSprinkler v3.x | OSPi |
|------------|-------------------|----|
| Tensione di ingresso AC | 22–28 VAC | 22–28 VAC |
| Tensione di ingresso DC | 6–24 VDC | — |
| Consumo energetico | 0,5–0,9 W | 0,5 W + RPi |
| Numero di zone | 8 (espandibile a 72) | 8 (espandibile a 200) |
| Driver valvole AC | 1 A/zona (Triac) | 1 A/zona (Triac) |
| Driver valvole DC | 2 A/zona (MOSFET) | — |
| Driver valvole Latch | 6 A di picco/zona | — |
| Dimensioni v3.4 | 125×79×25 mm | 135×105×38 mm |

---

## Prossimi passi

- [[IT-Schnellstart|Avvio rapido]] – Guida breve per la prima messa in funzione
- [[IT-WLAN-Einrichtung|Configurazione Wi‑Fi]] – Configurazione di rete avanzata
- [[IT-Bedienoberfläche|Interfaccia utente]] – Panoramica della Web UI
- [[IT-Troubleshooting|Troubleshooting]] – Problemi comuni di installazione e soluzioni
