---
name: OneNote Discord RPC
tagline: La pagina OneNote in cui stai scrivendo, dentro Discord
description: Script macOS che mostra in Discord la pagina OneNote aperta e il suo percorso, ricostruito leggendo i cache dell'app, ResourceInfoCache e il database SQLite dell'indice.
highlight: Reverse engineering dei cache OneNote
stack:
  - Python
  - SQLite
  - Discord RPC
  - macOS
languages: [Python]
types: [tool]
priority: 4
status: finished
---

## Contesto

OneNote su macOS non espone da nessuna parte la pagina che stai guardando. Volevo che Discord mostrasse cosa stavo scrivendo, senza doverlo dire a mano, e senza API ufficiali da usare: il progetto è nato come esercizio di reverse engineering sui file locali dell'app.

## Come funziona

- **Titolo dai cache**: il nome della pagina viene estratto dai file in `OneNote/15.0/cache`, cercando una sequenza di byte nota e leggendo la stringa che segue.
- **Notebook e percorso**: `ResourceInfoCache/data.json` dice quale notebook è stato aggiornato per ultimo; il percorso completo arriva dal database SQLite dell'indice (`FullTextSearchIndex`), risalendo i parent nella tabella `Entities`.
- **Presence**: `pypresence` aggiorna lo stato di Discord ogni 30 secondi; quando OneNote viene chiuso, la connessione RPC viene chiusa.

## Scelte tecniche

- **Nessuna API**: OneNote non ne offre una per la pagina corrente; tutto viene letto dai file locali.
- **Euristica sul titolo**: il formato dei cache è opaco, quindi la sequenza di byte e i controlli di lunghezza sono stati ricavati per tentativi.
- **Solo macOS**: i percorsi sono quelli del container di OneNote per macOS; Windows e Linux richiederebbero un parser diverso.
- **Processo e RPC separati**: `ps` controlla se OneNote è aperto, `pypresence` gestisce la presence e un thread chiude la connessione quando il processo principale termina.

## Stato e limiti

Funziona su macOS con OneNote aperto. Il titolo può essere una versione precedente a quella visibile, e il percorso può riferirsi all'ultima pagina cambiata invece di quella corrente. Il progetto è concluso: l'autore, dopo questa esperienza, consiglia di passare a Obsidian.
