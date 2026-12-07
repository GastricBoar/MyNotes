---
date: 2026-12-08-12-13
tags:
  - informatica
  - pubblico
---
# LVM (Logical Volume Manager)
---
Sistema di gestione dei volumi logici in Linux,  permette di organizzare e allocare lo spazio di archiviazione in modo flessibile, indipendentemente dalla suddivisione fisica dei dischi e delle partizioni.

### Il contesto
Immagina questo scenario:

- Hai un SSD da 1 TB suddiviso in due partizioni: `/` con 300 GB destinati a OS e programmi, `/home` con 700 GB destinati ai dati personali.

- Dopo qualche mese ti ritrovi la partizione `/` quasi piena, ma `/home` ha ancora centinaia di GB disponibili. 

- Lo spazio libero di `/home` non può essere utilizzato direttamente da `/`, perché appartiene a una partizione distinta. Per risolvere il problema bisognerebbe ridimensionare le partizioni e i relativi filesystem.

A questo punto ti ingegni per ridistribuire lo spazio tra le due partizioni, e l'operazione non è semplice:

- Le partizioni occupano aree specifiche del disco, e nel tuo caso `/home` si trova subito a destra di `/`, in questo modo:
  
```
  Inizio disco                                      Fine disco
┌──────────────────────┬────────────────────────────────────┐
│       /              │              /home                 │
│      300 GB          │              700 GB                │
└──────────────────────┴────────────────────────────────────┘
```
  
- Vuoi recuperare 200 GB da `/`, ma non puoi semplicemente sottrarre spazio a `/home` e aggiungerlo a `/`; ti serve prima liberare spazio nella posizione corretta. 

- Riduci il filesystem presente in /home, fai in modo utilizzi 500 GB invece che 700. Qui attenzione: non tutti i filesystem supportano il ridimensionamento "online", quindi mentre sono montati e in uso; ext4, per esempio, può espandersi ma non ridursi online.

- Per ridurre questo filesystem online hai bisogno di un ambiente live, come una chiavetta con sopra Arch Linux, che usi per intervenire sul filesystem senza utilizzare il filesystem installato. È un'operazione rischiosa, perchè se interrotta bruscamente può portarti a perdere dati.

- Hai ridotto il filesystem, a questo punto puoi ridurre la partizione stessa, e liberi 200 GB a disco.

- Quei 200 GB sono liberi, ma si trovano dopo `/home`, mentre `/` termina molto prima:
  
```
  Inizio disco                                      Fine disco
┌──────────────────────┬──────────────────────────┬─────────┐
│         /            │          /home           │ Spazio  │
│       300 GB         │          500 GB          │ 200 GB  │
└──────────────────────┴──────────────────────────┴─────────┘
```
   
- Per rendere disponibile quello spazio a `/`, ti tocca spostare fisicamente la partizione `/home` verso destra, lasciando i 200 GB liberi immediatamente dopo `/` così:
  
```
  Inizio disco                                      Fine disco
┌──────────────────────┬─────────┬──────────────────────────┐
│         /            │ Spazio  │          /home           │
│       300 GB         │ 200 GB  │          500 GB          │
└──────────────────────┴─────────┴──────────────────────────┘
```

- Quest'operazione sposta i dati di `/home` verso una nuova posizione sul disco; richiede una certa quantità di tempo, e ti mette a rischio perdita dati nel caso in cui venga interrotta bruscamente.

- Hai esteso la partizione `/`, ma devi anche estendere il filesystem al suo interno, in modo che possa riconoscere quei 200 GB appena liberati.

- A differenza di quando abbiamo ridotto il filesystem, ora possiamo espandere ext4 online; non abbiamo bisogno di usare un'ambiente live esterno.

- Estendi anche il filesystem, e hai finalmente 500 GB assegnati a `/`.

Come vedi, è un'operazione dispendiosa in tempo, e che comporta del rischio in perdita dati.

### Come funziona?
Visto l'esempio di prima? LVM nasce per superare quelle limitazioni, e lo fa introducendo un livello di astrazione tra le partizioni fisiche e il filesystem.

Partiamo da tre concetti tipici di LVM:

- **Physical Volume (PV):** è un dispositivo di archiviazione fisico, oppure una partizione.

- **Volume Group (VG):** è un gruppo che raccoglie uno o più Physical Volume.

- **Logical Volume (LV):** una porzione di spazio archiviazione, quindi un volume logico, creato all'interno di un Volume Group; è quello che poi viene esposto al sistema operativo come un dispositivo a blocchi sul quale creare filesystem.

Il funzionamento segue questa gerarchia qui:

- Inizializzi uno o più dispositivi fisici o partizioni come Physical Volume.
- Raggruppi i Physical Volume in un Volume Group.
- Crei uno o più Logical Volume all'interno di quel Volume Group.
- Crei un filesystem sul singolo Logical Volume, e lo monti sulla directory desiderata.

Per tornare all'esempio dell'SSD da 1 TB:

- Invece di creare direttamente due partizioni fisiche su disco, inizializzi una partizione da 1 TB come Physical Volume; dico "da 1 TB" per comodità, ma devi calcolare che una piccola partizione di quello spazio è comunque da dedicare a UEFI.

- Crei un Volume Group da 1 TB, a partire da quel Physical Volume.

- All'interno di quel Volume Group realizzi due Logical Volume: lv_root da 300 GB destinato a `/` e lv_home da 700 GB destinato a `home`.

Dopo qualche mesi ti ritrovi in quella situazione in cui hai `/` quasi piena e `/home` con molto spazio a disposizione. A questo punto:

- Riduci lv_home da 700 a 500 GB.
- Quei 200 GB tornano disponibili all'interno del Volume Group.
- Li assegni a lv_root, portandolo da 300 a 500 GB.
- Estendi il filesystem ext4 che hai in lv_root, in modo che usi tutto lo spazio aggiuntivo.

Fatto! hai ridistribuito lo spazio tra due volumi logici senza dover spostare fisicamente i dati sul disco. Una nota di attenzione qui: come vedi, anche con LVM serve ridurre il filesystem di lv_home, e per farlo serve comunque smontarlo, se il filesystem non supporta la riduzione online. LVM ti risparmia tempo, insidie e semplifica la gestione dello spazio, ma non può intervenire sui vincoli strutturali di un filesystem. 

### I vantaggi
Elencando e ricapitolando i vantaggi di LVM:

- Crei e modifichi volumi logici senza intervenire sulla disposizione delle partizioni fisiche.
- Combini lo spazio di più dispositivi fisici in un unico Volume Group.
- Supporta la creazione di snapshot dei volumi logici, molto utili per fotografare lo stato del volume in uno specifico momento.

È molto utile in ambiente server e infrastrutture dove lo spazio di archiviazione deve essere gestito in maniera flessibile: aggiungi dischi, li rimpiazzi e ridistribuisci lo spazio senza rifare l'intero partizionamento da capo.

---