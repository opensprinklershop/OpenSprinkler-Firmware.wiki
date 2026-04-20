# Sensori Truebner – FAQ e risoluzione dei problemi

> I sensori Truebner si distinguono per l'eccellente qualità e sono generalmente molto affidabili. Se tuttavia un sensore non funziona come previsto, non significa necessariamente che sia guasto.

---

## Cause più comuni di malfunzionamento

In quasi tutti i casi osservati finora, le cause erano le seguenti:

- **Cavo danneggiato** – il cavo è stato danneggiato durante l'installazione o durante lavori in giardino, oppure è presente corrosione sui contatti.  
  👉 Suggerimento per riparazione/prolunga del cavo: [Istruzioni Truebner per la prolunga del cavo](https://www.truebner.de/de/anleitung_kabelverlaengerung.php) *(inserire il tubo termorestringente prima di saldare!)*
- **Variante di interfaccia errata** – i sensori analogici non possono essere letti in modo digitale e viceversa.
- **Software errato** – il software di lettura elabora in modo scorretto i dati misurati.
- **Parametri errati durante il trasferimento dati** – nei sensori RS485 occorre impostare correttamente indirizzo dispositivo e parametri di trasmissione.
- **Collegamento errato** – il cablaggio non rispetta le specifiche.
- **Tensione errata** – i sensori analogici richiedono almeno 2 V in più della tensione di segnale (per 0–10 V quindi almeno 12 V). I sensori RS485 richiedono almeno 5 V. Solo DC, niente AC!

---

## 1. Controllare problemi di tensione e cavo

### a) Estremità del cavo (tutti i tipi)

**Corrosione:** controllare le estremità del cavo per individuare danni o corrosione. Se le estremità sono rimaste in acqua, il rame inizia a corrodersi (diventa nero), aumentando la resistenza. Tagliare progressivamente le estremità del cavo finché non torna visibile rame pulito. Posare il cavo in un tubo o guaina protettiva. Utilizzare [connettori impermeabili](https://opensprinklershop.de/product/scotchlok-3m-314-wasserdichter-kabelverbinder/).

### b) Verificare la variante di interfaccia

Tenere la superficie verde di misura del sensore controluce. Si vedrà la dicitura **SMT100 XYZ**, dove XYZ corrisponde alla variante di interfaccia. *Modbus* e *ASCII/Text* sono entrambi RS485.

### c) Sensori analogici (SMT50 e tutte le versioni analogiche di SMT100, Aquaflex e HT100)

1. Controllare cablaggio e alimentazione: deve essere usata una **fonte di tensione DC**.
2. Misurare con un **multimetro** la tensione tra Marrone (+V) e Bianco (GND): deve corrispondere alla **tensione di alimentazione**.
3. Misurare poi Verde–Bianco (temperatura) e Giallo–Bianco (umidità del suolo). Qui deve essere rilevabile una tensione inferiore alla tensione di alimentazione. Se necessario, inserire il sensore in un bicchiere d'acqua per rendere misurabile l'umidità del suolo.
4. Se non si misura alcuna tensione, il cavo è probabilmente danneggiato.
5. In tutti gli altri casi: proseguire con la sezione 2.

### d) Sensori digitali (SMT100 RS485 Modbus / TBus / ASCII, LV, TTL, SDI)

1. Controllare cablaggio e alimentazione: deve essere usata una **fonte di tensione DC**.
2. Misurare con un **multimetro** la tensione tra Marrone (+V) e Bianco (GND): deve corrispondere alla **tensione di alimentazione**.
3. **RS-485:** se è disponibile un adattatore USB-RS-485, scaricare il [software Modbus Truebner](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip) e provare a leggere i dati con esso. Se funziona correttamente, il sensore è a posto.
4. In caso contrario: annotare i **valori grezzi** tramite il software attualmente in uso.
5. I valori grezzi devono essere convertiti. Leggere nella [pagina di supporto Truebner](https://www.truebner.de/de/smt100.php) come effettuare il **calcolo**. Aquaflex e HT100 si calcolano in modo analogo a SMT100.
6. Se i valori non corrispondono o il sensore non reagisce più, proseguire con la sezione 2.

---

## 2. Preparazione per il supporto Truebner

Prima di inviare il sensore, sono necessari alcuni **dati di controllo**:

1. Hai seguito le **indicazioni** sopra riportate?
2. Scatta **foto** dell'installazione e del collegamento del dispositivo.
3. Utilizzi **sdoppiatori/distributori**? In caso affermativo, quali e come sono collegati?
4. Per **adattatori/controller** (i dispositivi ai quali sono collegati i sensori) annota nome e tipo.
5. Annota i **valori di tensione** misurati.
6. Ha già funzionato in passato, oppure si tratta di una nuova **configurazione**?
7. In caso di valori errati: spiega quale valore non è corretto e quale risultato ti aspetteresti.

📧 Invia queste informazioni a: **support@opensprinklershop.de**

---

## Link utili

- [Pagina prodotto e documentazione Truebner SMT100](https://www.truebner.de/de/smt100.php)
- [Modbus Tool (download)](https://www.truebner.de/assets/download/ModbusTool_Installer_V3.zip)
- [Istruzioni per la prolunga del cavo](https://www.truebner.de/de/anleitung_kabelverlaengerung.php)
- [Sensori Truebner nel negozio](https://opensprinklershop.de)
- [[IT-Modbus-Sensoren|Configurare i sensori Modbus in OpenSprinkler]]
