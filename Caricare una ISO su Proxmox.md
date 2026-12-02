---
date: 2026-12-03-21-23
tags:
  - informatica
  - pubblico
---
# Caricare un'immagine ISO su Proxmox
---
Ti può capitare di dover caricare un'immagine ISO su Proxmox, magari devi installare un nuovo sistema operativo su una macchina virtuale.

### Cosa fare?
Da interfaccia web fai questo:

1. Selezioni il nodo interessato dalla barra laterale.
2. Selezioni lo storage locale.
3. Apri la voce *ISO Images* e carichi la tua immagine.

Se preferisci farlo da CLI copiando l'immagine dal tuo PC al nodo:
   
```
   scp linux.iso utente@nodo-proxmox:/var/lib/vz/template/iso/
```

Se preferisci caricare un'immagine direttamente da URL:

```
cd /var/lib/vz/template/iso/
wget https://example.com/linux.iso
```

### Come funziona?
Proxmox archivia le immagini ISO dentro `/var/lib/vz/template/iso/` per impostazione predefinita, ma può cambiare a seconda della configurazione di quello storage.

---