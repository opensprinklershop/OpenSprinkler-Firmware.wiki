# Guida rapida

> **Obiettivo:** collegare OpenSprinkler in 15–30 minuti, integrarlo nel Wi‑Fi e configurare il primo programma.  
> Informazioni dettagliate sono disponibili in [[Installation-IT|Installazione]] e [[Bedienoberfläche-IT|Interfaccia utente]].

---

## Panoramica hardware

### OpenSprinkler v3.4 (modello attuale)

![OpenSprinkler v3.4 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os34_hardware_interface.jpg)

### OpenSprinkler v3.0–3.3 (modelli precedenti)

![OpenSprinkler v3.0–3.3 Hardware-Schnittstelle](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/os33_hardware_interface.jpg)

---

## Passaggio 1: Cablaggio e hardware

### Collegare le valvole

![Zonen-Verkabelungsdiagramm](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/zone_wiring.jpg)

Ogni elettrovalvola ha **due fili**:

1. **Filo COM** (ritorno comune): collega **un filo di ogni valvola** a un cavo comune e portalo al morsetto **COM** del controller.
2. **Fili di zona**: il secondo filo di ogni valvola va al morsetto della rispettiva zona (zona 1, 2, 3 ...).

> ⚠️ **Modello AC**: usa un **trasformatore 24VAC** (adatto alla tensione di rete del tuo paese).  
> ⚠️ **Modello DC/Latch**: usa un alimentatore DC (6–24 VDC). Nel **v3.4 DC** l'alimentazione è tramite USB-C.  
> ⚠️ **Modello Latch**: conduttore positivo (rosso) → COM; conduttore negativo (nero) → uscita di zona.  
> ⚠️ OpenSprinkler **non è impermeabile**: per installazioni esterne usa un contenitore resistente alle intemperie.

Le morsettiere verdi sono estraibili, il che facilita il cablaggio.

### Collegare i sensori (opzionale)

- Collegare i fili del sensore a **SN1 + GND** (oppure **SN2 + GND** per un secondo sensore).
- **Attenzione**: non collegare il cavo del sensore a COM, ma solo a GND!

---

## Passaggio 2: Primo avvio – modalità Access Point

### Display LCD all'avvio

![LCD-Display](https://opensprinkler.github.io/OpenSprinkler-Firmware/2.2.1/images/lcd_display.png)

Al primo avvio (o dopo un reset Wi‑Fi), OpenSprinkler si avvia in **modalità Access Point (AP)**:

1. Sul display LCD compare un SSID come **`OS_xxxxxx`** (ad es. `OS_A1B2C3`).
2. Sul bordo superiore del display LCD lampeggia rapidamente un punto: indica la modalità AP.

---

## Passaggio 3: Configurare il Wi‑Fi

1. Collega il tuo smartphone o laptop alla rete Wi‑Fi **`OS_xxxxxx`** (non serve password).
   - **Android**: quando compare il messaggio “La rete Wi‑Fi non ha accesso a Internet”, tocca **Sì / Rimani connesso**.
2. Apri un browser e vai a **`http://192.168.4.1`**.
3. Si apre la **pagina di configurazione Wi‑Fi**:
   - **SSID**: seleziona la tua rete domestica dall'elenco oppure inseriscila manualmente.
   - **Password**: inserisci la **password Wi‑Fi del router** (non la password di OpenSprinkler!).
   - BSSID e canale vengono compilati automaticamente.
4. Fai clic su **Connetti**.
5. OpenSprinkler si riavvia e si collega al tuo Wi‑Fi.

> 💡 **Suggerimento**: durante la configurazione posiziona il dispositivo nel raggio d'azione del router Wi‑Fi.

---

## Passaggio 4: Determinare l'indirizzo IP

Dopo un accesso Wi‑Fi riuscito, puoi recuperare l'indirizzo IP assegnato in due modi:

1. **Premi il pulsante B1** sul controller → l'indirizzo IP appare sul display LCD (ad es. `192.168.1.122:80`).
2. **Controlla il router**: apri la tabella DHCP del router e cerca la voce “OpenSprinkler” oppure “esp\_xxxxxx”.

---

## Passaggio 5: Primo accesso

1. Apri nel browser `http://<indirizzo-IP>` (ad es. `http://192.168.1.122`).
2. **Password predefinita**: `opendoor`

> 🔒 **Avviso di sicurezza**: cambia la password dopo il primo accesso in **Modifica opzioni → Cambia password** nel menu laterale.

---

## Passaggio 6: Installare l'app

Installa l'app gratuita **OpenSprinkler**:

- **iOS**: [App Store](https://apps.apple.com/app/opensprinkler/id1499936106)
- **Android**: [Google Play](https://play.google.com/store/apps/details?id=com.albahra.sprinklers)
- **macOS**: [Mac App Store](https://apps.apple.com/app/opensprinkler/id1499936106)

Nell'app seleziona **Aggiungi dispositivo manualmente** e inserisci l'indirizzo IP.

### Accesso remoto (senza VPN)

Per l'accesso da fuori casa configura un **token OpenThings Cloud (OTC)** in **Opzioni → Integrazione → OTC**. Inserisci poi il token nell'app al posto dell'indirizzo IP.

---

## Passaggio 7: Reset del Wi‑Fi (se necessario)

Se è stata inserita la password Wi‑Fi sbagliata o il router è stato sostituito:

### Metodo 1: tramite pulsanti (consigliato)

1. Il controller è acceso e in funzione.
2. Tieni premuto **B3**, poi entro 1–2 secondi premi anche **B2** (simile a `Ctrl+C`).
3. Sul display LCD appare “**Ripristinare la modalità AP?**”.
4. Conferma con **B3**.
5. Esegui di nuovo il passaggio 3.

### Metodo 2: tramite Web UI

**Modifica opzioni → Reset → Reimposta Wi‑Fi**

### Metodo 3: Factory reset (ultima risorsa)

Se i metodi sopra non funzionano:

1. Spegni il controller e riaccendilo.
2. Non appena appare il **logo OpenSprinkler**, **tieni premuto B1** finché compare “**Factory Reset?**”.
3. Imposta la risposta su **Sì**, quindi **tieni premuto B3** finché il controller non si riavvia.

> ⚠️ **Attenzione**: un factory reset cancella tutti i programmi, le impostazioni e i dati di log!

---

## Riferimento rapido dei pulsanti

| Pulsante | Funzione |
|-------|---------|
| Pressione breve B1 | Mostra l'indirizzo IP |
| Pressione breve B2 | Mostra l'indirizzo MAC |
| Pressione breve B3 | Passa tra controller (MC) e gruppi di espansione |
| B1 tenuto premuto | Ferma subito tutte le zone |
| B2 tenuto premuto | Riavvia il controller |
| B3 tenuto premuto | Avvia manualmente un programma |
| B3 + B2 | Torna in modalità AP (reset Wi‑Fi) |
| B1 durante l'avvio | Avvia il factory reset |

---

## Prossimi passi

- [[Installation-IT|Installazione]] – Cablaggio dettagliato e schede di espansione
- [[Bedienoberfläche-IT|Interfaccia utente]] – Web UI e panoramica completa di tutte le funzioni
- [[Programme-IT|Programmi]] – Creare programmi di irrigazione
- [[FAQ-IT|FAQ]] – Domande frequenti e risposte
