---
date: 2026-06-30
tags:
  - informatica
  - pubblico

---
# sudo (Super User Do)
---
Programma a riga di comando che permette a un utente di eseguire comandi con i privilegi di un altro utente, generalmente `root`.

È utilizzato per svolgere operazioni amministrative senza dover accedere direttamente all'account root.

### Come funziona?
Quando esegui un comando con `sudo`, il sistema verifica se il tuo utente è autorizzato a farlo. Nel pratico:

- Controlla il file /etc/sudoers per verificare se quell'utente

Per autorizzare un utente all'uso di `sudo`:

1. Aggiungilo al gruppo `wheel`**:**

```
usermod -aG wheel mario
```

2. Apri la configurazione di sudoers con visudo (ricorda di impostare un editor di testo predefinito nel file `.bashrc` del tuo utente):

```
visudo
```

3. Decommenta questa direttiva:

```
%wheel ALL=(ALL:ALL) ALL
```

Da questo momento gli utenti appartenenti a `wheel` possono utilizzare `sudo`. Devono uscire e rientrare nella sessione affinché il nuovo gruppo venga riconosciuto.

- attraverso la configurazione di sudoers (`/etc/sudoers`).

Se autorizzato, il comando viene eseguito con i privilegi dell'utente specificato, che per impostazione predefinita è `root`.

Generalmente viene richiesta la password del proprio utente, non quella di root.

### Sintassi

Lanci il comando con la sintassi `sudo [comando]`:

```bash
sudo pacman -Syu
```

Esegue un aggiornamento completo del sistema con privilegi amministrativi.

### Eseguire un comando come un altro utente

Puoi specificare l'utente con l'opzione `-u`:

```bash
sudo -u daniele whoami
```

Esegue `whoami` come utente `daniele`.

### Ottenere una shell root

Con l'opzione `-i` puoi avviare una shell di login come root:

```bash
sudo -i
```

Per uscire dalla shell root:

```bash
exit
```

### Configurazione

Le autorizzazioni di sudo sono definite nel file `/etc/sudoers`, che va modificato utilizzando `visudo`:

```bash
sudo visudo
```

Su Arch Linux è comune autorizzare gli utenti appartenenti al gruppo `wheel` abilitando questa direttiva:

```text
%wheel ALL=(ALL:ALL) ALL
```

---