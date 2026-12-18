---
date: 2026-12-14-22-27
tags:
  - informatica
  - pubblico
---
# Initramfs (Initial RAM Filesystem)
---
Un filesystem temporaneo caricato nella RAM durante la fase iniziale dell'avvio di Linux.

### Il contesto
Durante l'avvio di Linux, il kernel deve poter accedere al filesystem principale (la root) per avviare il sistema operativo.

Tuttavia, per raggiungere e montare la root potrebbe aver bisogno di strumenti e driver che ancora non sono disponibili nell'ambiente di avvio iniziale.

L'initramfs risolve questo problema fornendo un ambiente temporaneo in RAM che contiene tutto il necessario per preparare il sistema al montaggio della root.

### Come funziona?
La questione si struttura in un paio di passaggi:

- Il bootloader carica il kernel Linux e l'immagine initramfs.
- Il kernel avvia l'ambiente temporaneo contenuto nell'initramfs.
- Vengono caricati moduli e risorse necessarie per accedere alla root del filesystem principale.
-  Il kernel monta il filesystem root e prosegue con l'avvio del sistema operativo.

L'immagine initramfs viene generata da uno strumento apposito, si chiama `mkinitcpio`; il nome richiama "make initialization cpio", dove "cpio" è il formato di archivio utilizzato per costruire initramfs.

Normalmente non ti è richiesto di generarla manualmente, ci sono però dei casi in cui tocca rigenerarla per includere nuove configurazioni importanti per la fase di avvio. 

Per fare qualche esempio, può essere necessario in caso di LVM, cifratura del disco, RAID, o quando modifichi il keymap predefinito della console.

Per rigenerare le immagini initramfs utilizzi il comando `mkinitcpio -P`.

---