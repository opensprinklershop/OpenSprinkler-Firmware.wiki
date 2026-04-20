# Configurare i sensori per piante FYTA

I sensori FYTA consentono di integrare direttamente in OpenSprinkler l'umidità del suolo e la temperatura dal servizio cloud FYTA. I valori misurati possono quindi essere utilizzati per adattamenti automatici dell'irrigazione o per i monitor.

---

## Requisiti

- **Account FYTA** con almeno una pianta registrata e un sensore FYTA associato
- OpenSprinkler ESP32 oppure OSPi (ESP8266 è supportato, ma solo via HTTP)
- Connessione Wi-Fi/rete attiva del controller

---

## Passo 1: salvare le credenziali FYTA

La connessione al cloud FYTA richiede un **token API** (consigliato) oppure i tuoi dati di accesso FYTA (e-mail + password).

### Token API (consigliato)

1. Apri [https://web.fyta.de/api-token](https://web.fyta.de/api-token) nel browser.
2. Accedi con il tuo account FYTA.
3. Copia il token mostrato.

### Inserimento in OpenSprinkler

1. Apri l'interfaccia web di OpenSprinkler.
2. Vai a **Impostazioni → Impostazioni sensori**.
3. Espandi la sezione **“FYTA Setup”**.
4. Fai clic su **“Setup FYTA credentials”**.

![FYTA Credentials Dialog](assets/fyta-credentials.png)

Nel dialogo:

| Campo | Descrizione |
|------|-------------|
| **API Token** | Inserisci qui il token di web.fyta.de *(consigliato)* |
| **E-mail** | In alternativa: la tua e-mail di accesso FYTA |
| **Password** | In alternativa: la tua password FYTA |

> **Nota:** se è inserito un token API, e-mail e password vengono ignorate. Lascia vuoti i campi e-mail e password se usi un token.

5. Fai clic su **“Submit”**: le credenziali verranno salvate.

---

## Passo 2: creare un sensore FYTA

1. Vai su **Impostazioni → Impostazioni sensori → Nuovo sensore**.
2. Seleziona come tipo:
   - **“FYTA Moisture”** – per l'umidità del suolo (unità: %)
   - **“FYTA Temperature”** – per la temperatura del suolo (unità: °C o °F in base alle impostazioni dell'account FYTA)
3. Fai clic sul pulsante **“Select FYTA plant and sensor”**.

OpenSprinkler si collega ora al cloud FYTA e carica l'elenco delle tue piante.

---

## Passo 3: selezionare la pianta

Dopo aver fatto clic su “Select FYTA plant and sensor”, compare un elenco di tutte le piante del tuo account FYTA con immagine di anteprima, soprannome e nome scientifico.

> Vengono mostrate solo le piante a cui è associato un sensore FYTA.

1. Fai clic sulla pianta desiderata.
2. Il **nome** e l'**ID pianta** vengono inseriti automaticamente nel modulo del sensore.
3. Se necessario, modifica il nome del sensore.
4. Fai clic su **Salva**.

---

## Valori misurati e intervallo di interrogazione

| Parametro | Valore |
|-----------|------|
| Umidità del suolo | 0–100 % |
| Temperatura | °C o °F (secondo l'impostazione dell'account FYTA) |
| Fonte interrogazione | FYTA Cloud API (HTTPS) |
| Intervallo interrogazione | Configurabile nel dialogo del sensore (consigliato: 15–60 minuti) |

I dati **non** vengono letti direttamente dal sensore, ma dal cloud FYTA. L'intervallo quindi non dovrebbe essere troppo breve, per non superare il limite API di FYTA.

---

## Integrare il sensore nei programmi di irrigazione

Una volta creato un sensore FYTA, può essere usato in due tipi di automazioni:

### Adattamenti programma (Adjustments)
Adatta automaticamente la durata dell'irrigazione in base al valore misurato corrente.

→ **Impostazioni → Impostazioni sensori → Adattamenti programma**

Esempio: ridurre l'irrigazione quando l'umidità del suolo è elevata.

### Monitor (Monitors)
Avvia o arresta un programma quando viene superata o scende sotto una soglia.

→ **Impostazioni → Impostazioni sensori → Monitor**

Esempio: avviare l'irrigazione quando l'umidità del suolo scende sotto il 30%.

---

## Più sensori FYTA

Puoi creare una voce sensore separata per ogni pianta/ogni tipo di sensore:

- Pianta A → FYTA Moisture (ID: 12345)
- Pianta A → FYTA Temperature (ID: 12345)
- Pianta B → FYTA Moisture (ID: 67890)

Tutti i sensori condividono le stesse credenziali (token/accesso) nelle impostazioni FYTA.

---

## Risoluzione dei problemi

| Problema | Causa / soluzione |
|---------|-----------------|
| Elenco piante vuoto | Nessuna credenziale FYTA salvata oppure token scaduto → ripetere il passo 1 |
| Nessun valore misurato | La pianta non ha un sensore FYTA attivo → verificare nell'app FYTA |
| Il sensore temperatura mostra °C/°F errati | Viene preso automaticamente dalle impostazioni dell'account FYTA → modificarlo nell'app FYTA nelle impostazioni account |
| Errore di connessione | Verificare la connessione di rete del controller; l'API FYTA su [web.fyta.de](https://web.fyta.de) è raggiungibile? |
| ESP8266: nessuna connessione HTTPS | ESP8266 usa HTTP invece di HTTPS – limitazione della piattaforma per motivi di sicurezza |

---

## Disponibilità per piattaforma

| Piattaforma | Supportato | Protocollo |
|-----------|-------------|-----------|
| ESP32 | ✅ | HTTPS |
| ESP8266 | ✅ | HTTP (senza TLS) |
| OSPi (Linux) | ✅ | HTTPS |
