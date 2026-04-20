# Sensore remoto

Con il sensore remoto, i dati di un sensore di un OpenSprinkler remoto possono essere utilizzati localmente.

---

## Requisito

- Entrambi i controller nella stessa rete
- **La stessa password** su entrambi i controller

---

## Creare un sensore remoto

**Configurazione sensore analogico → Aggiungi sensore:**

| Campo | Valore |
|------|------|
| **Tipo** | Remote OpenSprinkler |
| **IP** | IP del controller remoto |
| **Porta** | Porta (predefinita: `80`) |
| **ID** | Numero del sensore sul controller remoto |

---

## Caso d'uso

Il controller A (giardino principale) usa l'umidità del suolo del controller B (edificio secondario):

1. Controller B: creare il sensore come n. 1
2. Controller A: creare il sensore remoto con IP=Controller B, ID=1
3. Controller A: configurare un adattamento programma o un monitor

---

## Continua: [[it/Analog-Sensor-API|API dei sensori analogici]] | [[it/MQTT-Sensor|Sensore MQTT]] | [[it/Programme|Programmi]]
