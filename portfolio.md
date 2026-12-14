---
name: OneNote Discord RPC
tagline: Leggere un formato proprietario senza API
description: Script Python che ricostruisce la pagina OneNote aperta leggendo i cache locali e i database SQLite dell'app, e la mostra su Discord. Nessuna API disponibile, il formato è stato ricavato per tentativi.
highlight: Reverse engineering · SQLite · nessuna API
stack:
  linguaggi: [Python]
types: [tool, reverse-engineering]
priority: 5
status: finished
start_date: 2025-03
end_date: 2025-04
---

Discord che mostra la pagina OneNote su cui stai lavorando, ricostruita dai file locali dell'app perché un'API non esiste.

## Contesto

Discord mostra da sempre cosa stai facendo con i videogiochi; volevo la stessa cosa per OneNote, l'app di note di Microsoft. Il problema è che OneNote su macOS non espone da nessuna parte la pagina che stai guardando, e non esiste un'API per chiederglielo. Sono andato a leggere i file che l'app tiene sul disco e ho ricostruito l'informazione da lì, senza doverla scrivere a mano.

## Il mio ruolo

Progetto personale, interamente mio: l'analisi del formato dei cache, il parser, la ricostruzione del percorso e l'integrazione con Discord. È il progetto in cui ho lavorato su un formato completamente sconosciuto, senza documentazione: osservare, fare ipotesi, verificarle, e tenere solo quelle che reggevano.

Trovare la sequenza di byte che identifica il titolo mi è costato giorni di tentativi, ed è la parte di cui vado più fiero. L'ho usato mentre studiavo, quindi è rimasto acceso per mesi: è così che ho visto i suoi limiti veri, non leggendo il codice.

## Cosa fa

- **Titolo della pagina**: il nome viene estratto dai file in `OneNote/15.0/cache`, cercando una sequenza di byte nota e leggendo la stringa che la segue.
- **Percorso completo**: `ResourceInfoCache/data.json` dice quale notebook è stato aggiornato per ultimo; il percorso arriva dal database SQLite dell'indice, risalendo i parent nella tabella `Entities`.
- **Presence su Discord**: `pypresence` aggiorna lo stato ogni 30 secondi, e quando OneNote viene chiuso la connessione viene chiusa.

## Scelte tecniche

- **Nessuna API**: OneNote non ne offre una per la pagina corrente, quindi tutto viene letto dai file locali.
- **Euristica sul titolo**: il formato dei cache è opaco, quindi la sequenza di byte e i controlli di lunghezza sono stati ricavati per tentativi. Il file viene letto a blocchi, non caricato intero.
- **Fallback quando il match non c'è**: se il file non viene trovato nell'indice, il percorso usa l'entità modificata più di recente invece di fallire. Meglio un dato approssimativo che nessun dato.
- **Solo macOS**: i percorsi sono quelli del container di OneNote per macOS; Windows e Linux richiederebbero un parser diverso.
- **Processo e RPC separati**: `ps` controlla se OneNote è aperto, `pypresence` gestisce la presence e un thread chiude la connessione quando il processo principale termina.

## Stato e limiti

Funziona su macOS con OneNote aperto. Il titolo può essere una versione precedente a quella visibile, e il percorso può riferirsi all'ultima pagina cambiata invece di quella corrente: sono i due compromessi dell'euristica.

Il progetto è concluso: il formato dei cache non è documentato e un aggiornamento dell'app lo romperebbe.
