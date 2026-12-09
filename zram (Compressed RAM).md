---
date: 2026-12-10-22-02
tags:
  - informatica
  - pubblico
---
# zram (Compressed RAM)
---
Funzionalità del kernel Linux che crea dispositivi a blocchi compressi direttamente nella RAM.

Quella "z" nel nome sta per "compressed", perchè su sistemi Unix/Linux il prefisso "z" richiama storicamente dati compressi. 

### Come funziona?
Comunemente, si usa per creare spazi di swap direttamente in RAM: invece che spostare le pagine di memoria su disco, le comprime e le conserva in RAM stessa.

È vantaggioso perchè:
- È più performante rispetto allo swap su disco.
- Non richiede partizioni, swap file o spazio su disco in generale.
- Risparmia operazioni di lettura e scrittura su disco.

Puoi scegliere un algoritmo di compressione, qui degli esempi:

- **LZ4:** velocissimo in compressione e decompressione, basso utilizzo CPU, ma un rapporto di compressione generalmente inferiore rispetto a ZSTD.

- **ZSTD (Zstandard):** buon equilibrio tra velocità e rapporto di compressione. Comprime meglio di LZ4, ma richiede generalmente più risorse CPU.

- **LZO:** basso overhead su CPU, ma offre generalmente un rapporto di compressione inferiore rispetto a ZSTD.

---