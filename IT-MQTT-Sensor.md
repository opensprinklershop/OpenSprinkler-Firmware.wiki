# Sensore MQTT

Il sensore MQTT legge i valori misurati da un broker MQTT e li rende disponibili in OpenSprinkler come valori sensore.

---

## Requisiti

- Connessione MQTT attiva (**Opzioni → MQTT**)
- Broker MQTT nella rete (ad es. Mosquitto)

## Configurare MQTT

**Opzioni → MQTT:**

| Campo | Esempio |
|------|---------|
| IP broker | `192.168.0.100` |
| Porta | `1883` |
| Nome utente/password | opzionale |
| Prefisso topic | `opensprinkler` |

---

## Creare un sensore MQTT

**Configurazione sensore analogico → Aggiungi sensore:**

1. **Tipo:** MQTT subscription
2. **Nome:** a scelta
3. **MQTT Topic:** ad es. `garden/soil/moisture`
4. **MQTT Filter:** percorso JSON se il payload è JSON, ad es. `$.temperature`

---

## Formati payload

**Valore numerico diretto:**
```
Topic: garden/soil/moisture
Payload: 42.5
```

**JSON con filtro:**
```
Topic: garden/sensors
Payload: {"temperature": 22.3, "humidity": 65}
Filter: $.temperature
```

---

## Continua: [[IT-Analog-Sensor-API|API dei sensori analogici]] | [[IT-Remote-Sensor|Sensore remoto]] | [[IT-Optionen|Opzioni]]
