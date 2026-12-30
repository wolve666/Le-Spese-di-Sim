# Le Spese di Sim

PWA in italiano per gestire incassi, spese, scadenze e anticipi divisi per fonte (case, affitti, negozi). Si usa soprattutto da Chrome su Android, anche offline. I dati restano solo sul telefono: non c'è un server.

**Versione attuale: 2.2.1**

## File principali

- `index.html`: tutta l'app (HTML, CSS e JavaScript), senza framework né build
- `sw.js`: service worker (cache offline e promemoria in background)
- `manifest.webmanifest`: nome, colori e icone dell'app installata
- `README.md`: funzioni, istruzioni e storico delle versioni

## Cambiare versione

A ogni rilascio aggiornare il numero in tutti questi punti:

1. `index.html`: `<span class="ver">vX.Y.Z</span>`, accanto al nome dell'app
2. `sw.js`: `const CACHE = "spese-sim-vX.Y.Z"` (mantenere il prefisso `spese-sim-`, serve a cancellare le cache vecchie)
3. `README.md`: badge in alto e nuova riga in cima allo storico delle versioni
4. `CLAUDE.md`: versione attuale qui sopra

Il campo `versione:2` nel backup JSON è il formato dei dati, non la versione dell'app.

## Pubblicare

GitHub Pages pubblica da solo la radice del ramo `main`: **ogni push su `main` va online**, di solito in un paio di minuti.

1. Aggiornare la versione e fare commit, con messaggio `vX.Y.Z: cosa cambia`
2. `git push origin main`
3. Aprire https://wolve666.github.io/Le-Spese-di-Sim/ e controllare la versione accanto al nome

## Attenzione

- Il repository è pubblico: mai inserire password, chiavi, token, backup o dati reali.
- I dati degli utenti sono in `localStorage`: non cambiare chiavi o struttura senza convertire quelli esistenti.
