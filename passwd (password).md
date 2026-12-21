---
date: 2026-06-27
tags:
  - informatica
  - pubblico

---
# passwd (password)
---
Comando [[Linux]] utilizzato per modificare e gestire password degli utenti.

### Cambiare la propria password
Lanci il comando con la sintassi `passwd` e basta.

### Cambiare la propria password di un altro utente
Lanci il comando con la sintassi `passwd [utente]`

es. `passwd mario`

### passwd -S (status)
Visualizza lo stato della password di un utente.

```bash
passwd -S mario
```

### passwd -Sa (status all)
Visualizza lo stato delle password di tutti gli utenti.

```bash
sudo passwd -Sa
```

### passwd -l (lock)
Blocca la password di un utente, impedendo l'autenticazione tramite quella password.

```bash
sudo passwd -l mario
```

### passwd -u (unlock)
Sblocca la password di un utente precedentemente bloccata.

```bash
sudo passwd -u mario
```

### passwd -d (delete)
Elimina la password di un utente.

```bash
sudo passwd -d mario
```

### passwd -dl (delete lock)
Elimina la password di un utente e la blocca.

```bash
sudo passwd -dl mario
```

---
[[sudo]]