# Configurazione Wi‑Fi

## Prima configurazione tramite Access Point

Al primo avvio (o dopo un factory reset) OpenSprinkler parte in **modalità AP**:

1. La rete Wi‑Fi **`OS_xxxxxxx`** compare nell'elenco delle reti
2. Collegati a questa rete
3. Apri il browser → `192.168.4.1`
4. Inserisci SSID e password della tua rete domestica
5. Fai clic su **“Connetti”**

Dopo una connessione riuscita:
- Il controller si riavvia in modalità stazione
- Visualizza l'indirizzo IP con il pulsante **B1**
- Accedi tramite `http://<indirizzo-ip>`

---

## Ethernet cablata

Disponibile come accessorio opzionale da OpenSprinkler v3.2:

1. Collegare il cavo flat del modulo Ethernet (polarizzato)
2. Collegare il cavo RJ45
3. Collegare il modulo **prima** dell'accensione
4. Il controller rileva automaticamente il modulo

---

## Reimpostare il Wi‑Fi

1. Premere contemporaneamente i pulsanti **B3 + B2**
2. Compare “Ripristinare la modalità AP?”
3. Confermare con **B3** → Configurare una nuova rete Wi‑Fi

---

## Impostare un IP statico

**Consigliato:** riservazione DHCP sul router (indirizzo MAC → IP fisso).

**In alternativa:** nelle opzioni di OpenSprinkler disattivare DHCP e inserire manualmente IP/Gateway/DNS.

---

## Note

| Argomento | Info |
|-------|------|
| Frequenza Wi‑Fi | Solo **2.4 GHz** (non 5 GHz) |
| WPA2/WPA3 | Supportato |
| SSID nascosto | Supportato |

---

## Prossimi passi: [[it/Bedienoberfläche|Interfaccia utente]] | [[it/Optionen|Opzioni]] | [[it/Firmware-Update|Aggiornamento firmware]]
