---
date: 2026-12-20-23-18
tags:
  - informatica
  - linux
  - pubblico
---
# Autorizzare utenti o gruppi all'uso di sudo
---
Ti può capitare di dover autorizzare utenti o gruppi all'uso di `sudo` in Linux.

### Il contesto
Le autorizzazioni all'uso del comando `sudo` vengono definite nel file `etc/sudoers`.

Questo può succedere in due modi:

- **Specifichi un singolo utente,** con una voce del genere:
  
```
  daniele ALL=(ALL:ALL) ALL
```
  
- **Specifichi un gruppo** e i membri di quel gruppo ne ereditano il permesso, con una voce del genere:

```
%wheel ALL=(ALL:ALL) ALL
```

Il simbolo `%` indica che `wheel` è un gruppo e non un nome utente.

Quando esegui un comando con `sudo`, il sistema controlla il file `/etc/sudoers` per verificare se quell'utente è autorizzato o meno.

### Come funziona?
Dovresti autorizzare utenti e gruppi all'uso di sudo tramite il comando `visudo`, non modificando il file `sudoers` manualmente. Nel pratico fai questo:

1. **Aggiungi l'utente al gruppo `wheel`:** è il gruppo di sistema tradizionalmente utilizzato per identificare utenti con privilegi amministrativi.

   ```bash
   usermod -aG wheel mario
   ```

2. Lancia il comando `visudo`; se non hai specificato un editor di testo predefinito, imposta Vim aggiungendo questa riga al file `~/.bashrc` del tuo utente:
   
```
   export EDITOR=/usr/bin/vim
```

3. Ricarica la configurazione di Bash con 
   
```
   source ~/.bashrc
```
   
4. Decommenta la riga che leggi sotto:

   ```text
   %wheel ALL=(ALL:ALL) ALL
   ```

5. Esci e rientra nella sessione dell'utente con `exit`, affinché venga aggiornata l'appartenenza ai gruppi.

---