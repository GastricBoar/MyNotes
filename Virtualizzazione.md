---
date: 2024-11-25
tags:
  - informatica
  - pubblico

---
# Virtualizzazione
---
Tecnologia pensata per creare rappresentazioni virtuali di risorse informatiche, hardware o software che siano.

### Come funziona?
Crea risorse virtuali a partire da risorse fisiche, lo si fa utilizzando un particolare tipo di software, chiamato hypervisor.

Una macchina virtuale è una macchina che esiste attraverso la virtualizzazione di un sistema informatico fisico: vengono creati dispositivi virtuali che, insieme, costituiscono un computer.

### I vantaggi
Immagina due scenari:

- Un server Windows con servizio email, un server Linux con servizio webserver e un server Unix con database.
  
- Un unico server con sopra tre virtual machines diverse che gestiscono email, webserver e database utilizzando i tre sistemi operativi menzionati sopra.

I vantaggi del secondo scenario sono molti:

- **Costi di gestione ridotti:** meno hardware da acquistare, alimentare e mantenere.

- **Ottimizzazione dello spazio:** più server virtuali su una singola macchina fisica riduce lo spazio occupato nel datacenter.

- **Migliore utilizzo delle risorse:** CPU e RAM inutilizzate sono CPU e RAM sprecate, qui sfrutti la capacità computazionale di un server al massimo, distribuendola tra più macchine virtuali.

- **Flessibilità e portabilità:** le VM possono essere spostate su altri host compatibili, la migrazione ad hardware moderno è più facile.

- **Scalabilità:** è possibile modificare le risorse assegnate alle macchine virtuali in base alle tue necessità.

- **Backup e disaster recovery:** le VM possono essere sottoposte a backup e ripristinate su altri host, è più facile recuperare servizi in caso di guasto.

- **Isolamento:** ogni VM dispone di un ambiente indipendente, per cui problemi o modifiche a un sistema non coinvolgono necessariamente gli altri.

---
