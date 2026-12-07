---
date: 2024-10-09
tags:
  - informatica
  - pubblico

---
# UEFI (Unified Extensible Firmware Interface)
***
Specifica che definisce un'interfaccia standard tra il firmware della scheda madre, il sistema operativo e le applicazioni EFI. Il firmware UEFI è il software installato sulla scheda madre che implementa questa specifica e gestisce il processo di avvio del computer.

Da non confondere con il firmware UEFI:

- UEFI è la specifica che il firmware implementa; definisce servizi, interfacce e funzionalità.
- Il firmware UEFI è il software installato nella memoria flash SPI, un chip fisicamente presente sulla scheda madre, che implementa la specifica UEFI.

<img src="Utilities/Media/Pasted%20image%2020261208113506.png" alt="Pasted image 20261208113506.png" width="318">

Nel linguaggio comune si usa spesso il termine "UEFI" anche per riferirsi al firmware stesso.

### Il contesto
Al suo tempo, i computer utilizzavano il BIOS, il firmware responsabile dell'inizializzazione dell'hardware e dell'avvio del sistema operativo.

Con l'evoluzione dei computer, ha iniziato a mostrare diverse limitazioni:

- Utilizzava tradizionalmente MBR (Master Boot Record) come schema di partizionamento, il che consentiva al massimo quattro partizioni primarie.

- MBR supportava dischi fino a circa 2 TiB, utilizzando settori da 512 byte.

- Disponeva di un ambiente di esecuzione essenziale, con funzionalità limitate per interagire con l'hardware e avviare applicazioni prima del sistema operativo.

UEFI nasce per superare queste limitazioni, introducendo un'interfaccia moderna tra firmware e sistema operativo. Vediamo alcuni vantaggi.

##### Supporto a schemi di partizionamento GPT (GUID Partition Table)
Ti permette di utilizzare dischi di dimensioni superiori a 2 TiB e supporta un numero maggiore di partizioni rispetto a MBR: fino a 128 partizioni in configurazione predefinita, con possibilità di aumentarne il numero in alcuni modi.

##### Supporto alle applicazioni EFI
Le applicazioni EFI (Extensible Firmware Interface), con estensione .efi, sono programmi progettati per essere eseguiti direttamente dal firmware, prima ancora che il sistema operativo sia avviato.

Si trovano nella ESP (EFI System Partition), formattata in FAT32. Su un sistema Linux viene generalmente montata in `/boot`, `/efi` oppure `/boot/efi`, a seconda della configurazione.

Per fare alcuni esempi di applicazioni EFI: 

- **Bootloader:** come GRUB e systemd-boot, che caricano il kernel del sistema operativo.

- **UEFI Shell:** un ambiente a riga di comando che ti permette di eseguire comandi prima dell'avvio del sistema operativo.

- **Utility di aggiornamento e diagnostica:** aggiorni il firmware o effettui verifiche sull'hardware.

##### Ambiente di esecuzione avanzato
Un'ambiente di esecuzione è un'insieme di servizi e funzionalità che il firmware mette a disposizione dei programmi prima dell'avvio del sistema operativo.

Su BIOS questo ambiente si limitava a offrire servizi essenziali per inizializzazione hardware e avvio del sistema operativo. UEFI introduce un ambiente strutturato che:

- Può interagire con la memoria, es. allocandone o liberandola.
- Può individuare o interagire con le periferiche hardware.
- Gestisce le operazioni necessarie all'avvio del sistema operativo.

Tutte funzionalità che assistono le applicazioni EFI nel loro funzionamento.

#### Gestione dell'avvio più flessibile
Mantiene le voci di avvio nella memoria NVRAM (Non-Volatile Random Access Memory), una memoria non volatile fisicamente presente sulla scheda madre sotto forma di chip; conserva le informazioni anche quando il computer è spento, non va confusa con i classici banchi di RAM.

Queste voci di cui parliamo identificano i dispositivi di avvio e i relativi eseguibili EFI da caricare. Per esempio:

- Hai un computer con Windows e Linux in dual boot.
- La NVRAM può contenere una voce di avvio per Windows Boot Manager e una per systemd-boot.
- Ti permette di scegliere quale avviare, o definire un'ordine di avvio predefinito.

### Come funziona?
Il processo di avvio funziona così:

- Quando accendi il computer, il processore esegue il firmware UEFI.

- Il firmware inizializza l'hardware e individua i dispositivi di avvio disponibili.

- Individua la voce di avvio registrata in NVRAM, indica quale applicazione EFI eseguire.

- Cerca e carica il relativo eseguibile `.efi` dalla ESP.

- L'applicazione EFI scelta, ad esempio un bootloader, viene eseguita e carica il kernel Linux.

- Il kernel prende il controllo del sistema, inizializzando i componenti necessari al funzionamento del sistema operativo.

***
[[MBR (Master Boot Record)]]
[[GPT (GUID Partition Table)]]
