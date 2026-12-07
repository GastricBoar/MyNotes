---
date: 2024-10-21
tags:
  - informatica
  - pubblico

---
# NVMe (Non-Volatile Memory Express)
---
Un protocollo di comunicazione progettato specificamente per gli SSD che utilizzano il bus PCIe.

### Il contesto
Interfacce e protocolli di comunicazione per lo storage, come SATA e AHCI, sono stati inizialmente progettati tenendo conto degli hard disk meccanici, al tempo il principale dispositivo di archiviazione; la loro architettura ne rifletteva limiti e caratteristiche.

Arrivano poi gli SSD: memoria flash, privi di componenti meccaniche in movimento, capaci di gestire operazioni di lettura/scrittura molto più rapidamente e in parallelo rispetto agli hardisk. 

I primi SSD utilizzavano l'interfaccia SATA e il protocollo AHCI come i vecchi hardisk, e ne ereditavano le limitazioni: SATA era un collo di bottiglia per velocità di trasferimento, mentre AHCI non era stato pensato per sfruttare appieno il parallelismo delle memorie flash.

Queste interfacce e protocolli rappresentavano sempre più un limite, e NVMe nasce proprio per superarlo: introduce un protocollo progettato per le caratteristiche degli SSD, che sfrutta la maggiore banda e il parallelismo offerti dal bus PCIe. 

Capisci da qui che un dispositivo NVMe non è semplicemente un SSD SATA con un connettore diverso: utilizza un'architettura di comunicazione differente, basta sul bus PCIe e sul protocollo NVMe anzichè su SATA e AHCI.

### Come funziona?
Quando il sistema operativo deve leggere o scrivere dati, comunica con il dispositivo NVMe attraverso il controller NVMe, utilizzando il protocollo NVMe.

Il controller è il componente che gestisce le operazioni dell'SSD e la comunicazione con la memoria NAND, dove vengono fisicamente conservati i dati.

Il processo avviene così:

1. Il sistema operativo invia una richiesta di lettura o scrittura al driver NVMe del kernel.
2. Il driver prepara un comando NVMe e lo inserisce in una coda di I/O.
3. Il controller NVMe esegue il comando, accedendo alla memoria NAND attraverso il proprio sistema di gestione interno.
4. Una volta completata l'operazione, il controller comunica il risultato al sistema operativo.

NVMe supporta un elevato numero di operazioni in parallelo: fino a 65.535 code di I/O, ciascuna contenente fino a 65.536 comandi.

Raggiunge velocità di trasferimento dati di oltre 20 GB/s, per confronto le interfacce SATA ne raggiungono solo 6 GB/s.

### Namespace
Un controller NVMe può esporre uno o più namespace: sono unità logiche di archiviazione che il sistema operativo rileva come dispositivi a blocchi indipendenti.

Assomiglia al concetto di partizione, ma ci sono delle differenze: 

- Il namespace è esposto dal controller NVMe, le partizioni sono create dal sistema operativo.
- Un namespace viene rilevato dal sistema operativo come un dispositivo a blocchi indipendente; può comunque contenere partizioni a sua volta.

Su un sistema Linux vedresti comparire un NVMe in questo modo:

```
/dev/nvme0n1  # controller 0, namespace 1
/dev/nvme0n2  # controller 0, namespace 2
/dev/nvme1n1  # controller 1, namespace 1
/dev/nvme0n1p2  # controller 1, namespace 1, partizione 2
```

***
[[SSD (Solid State Drive)]]
[[SATA (Serial ATA)]]
[[AHCI (Advanced Host Controller Interface)]]
[[HDD (Hardisk)]]

