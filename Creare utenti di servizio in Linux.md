---
date: 2026-12-22-21-11
tags:
  - informatica
  - linux
  - pubblico
---
# Creare utenti di servizio senza shell in Linux
---
Ti può capitare di dover creare un utente Linux dedicato esclusivamente all'esecuzione di un servizio. 

### Il contesto
In Linux, ogni utente ha una shell di login definita nel file `/etc/passwd`; normalmente viene utilizzata una shell interattiva, come `/bin/bash`.

Per gli account di servizio, è saggio impedir loro di utilizzare una shell, che gli permetterebbe accesso interattivo.  

### Come funziona?
Crea un utente di servizio così:

```bash
sudo useradd -r -s /usr/bin/nologin nginx
```

- `-r`: crea un account di sistema, pensato per servizi e demoni.
- `-s`: specifica la shell di login.
- `/usr/bin/nologin`: un programma che rifiuta le richieste di accesso interattivo.

---