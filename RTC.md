---
date: 2024-10-09
tags:
  - informatica
  - pubblico

---
# RTC (Real-Time Clock)
***
Real-Time Clock, è un componente hardware integrato nella scheda madre del computer, funziona da orologio interno.

### Come funziona?
Tiene traccia del tempo, registrando secondi, minuti, ore, giorni, mesi e anni, e continua a funzionare anche quando il computer è spento, grazie alla batteria CMOS.

L'RTC mantiene l'ora a partire da un valore iniziale, che può essere impostato manualmente oppure aggiornato tramite la sincronizzazione con un server NTP.

Se la batteria del CMOS si scarica, l'RTC potrebbe perdere le impostazioni relative a data e ora, tornando a valori predefiniti. Tradizionalmente, su molti sistemi, questo valore corrispondeva alla mezzanotte del 1° gennaio 1970 (Unix Epoch Time).

### Hardware clock e system clock
Linux utilizza due orologi distinti:

- **Hardware Clock:** l'orologio hardware presente sulla scheda madre, che continua a mantenere data e ora anche quando il computer è spento, grazie alla battteria. All'avvio, il sistema operativo può leggerlo per inizializzare il proprio orologio interno.

- **System Clock:** l'orologio gestito dal kernel Linux. Mantiene data e ora mentre il sistema è in esecuzione ed è quello utilizzato da applicazioni, servizi e log.

L'Hardware Clock può conservare l'ora in UTC oppure nell'ora locale. Su Linux è generalmente consigliato utilizzare UTC, ti eviti problemi legati ai cambi tra ora solare e ora legale.

***
[[Batteria del CMOS]]
[[Hardware]]
[[NTP]]
[[Unix Epoch Time]]
