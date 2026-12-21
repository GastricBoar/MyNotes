---
date: 2026-12-22-21-23
tags:
  - informatica
  - pubblico
---
# Defense in depth
---
La sicurezza di un sistema dovrebbe essere organizzata su più livelli indipendenti; se un livello viene compromesso, un altro dovrebbe essere in grado di bloccare o limitare l'attacco.

L'obiettivo è evitare che il fallimento di una singola misura di sicurezza comprometta l'intero sistema.

### Come funziona?
Per fare un esempio:

- Vuoi proteggere un server SSH.
- Limiti le connessioni in ingresso tramite il firewall.
- Utilizzi le chiavi SSH al posto delle password.
- Impedisci l'accesso diretto all'utente `root`.
- Limiti i privilegi degli utenti e dei processi.
- Monitori i log per individuare eventuali attività sospette.

Ogni livello aggiunge una protezione indipendente. Se un attaccante riesce a superarne uno, deve comunque affrontare gli altri.

---