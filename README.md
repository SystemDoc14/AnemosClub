# anemos.club

Sito statico di **Anemos.Club**, “il coro che non c’era”: coro di Pordenone diretto da Luciano Lucchese.

## Scopo

Il sito presenta il coro: l’idea, la direzione, i coristi, gli appuntamenti, le notizie, la playlist, i contatti e il modulo di iscrizione.

È fatto solo di pagine HTML e di un foglio di stile, senza PHP, database o JavaScript. Ha sostituito il vecchio sito WordPress, che era stato violato. I testi sono stati recuperati dalle pagine in cache del sito 2015–2016. L’iscrizione passa da un Google Form incorporato nella pagina `modulo-iscrizione/`.

## Struttura

- `index.html`: home.
- Una cartella per pagina, ognuna con il suo `index.html`. Le cartelle hanno gli stessi nomi degli indirizzi del vecchio sito (per esempio `chi-siamo/`, `playlist/`, `mebutto-ops-debutto/`), così i link già in circolazione continuano a funzionare.
- `assets/css/style.css`: unico foglio di stile.
- `assets/img/` e `assets/doc/`: immagini e PDF usati dalle pagine.
- `404.html`: pagina di errore.
- `.htaccess`: configurazione Apache per l’hosting Aruba. Imposta la pagina 404 e porta alla home gli indirizzi del vecchio WordPress.

Le pagine sono indipendenti: menu e piè di pagina sono ripetuti in ciascuna. Se cambi una voce del menu, aggiornala in tutti i file `index.html` e in `404.html`.

## Strumenti da installare

| Strumento | Versione usata | A cosa serve |
|---|---|---|
| [Python](https://www.python.org/downloads/) | 3.15.3 | Solo per vedere il sito in locale con un piccolo server web |
| [Git](https://git-scm.com/downloads) | qualsiasi recente | Versionare e pubblicare il codice |

## Avvio in locale

Gli indirizzi delle pagine partono dalla radice del sito (`/chi-siamo/`, `/assets/...`). Per questo il sito va visto tramite un server web e non aprendo i file con doppio clic.

1. Apri un terminale nella cartella del progetto.
2. Avvia il server:

   ```powershell
   python -m http.server 8080
   ```

3. Apri <http://localhost:8080> nel browser.

## Pubblicazione

Carica il contenuto della cartella (tranne `.git`, `.claude`, `README.md` e `CLAUDE.md`) nella radice del dominio sull’hosting Aruba, via FTP o dal pannello di gestione.
