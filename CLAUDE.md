# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Cos'è

Sito statico di anemos.club (coro di Pordenone), fatto solo di HTML e CSS: niente PHP, database, JavaScript o passaggi di build. Scopo, struttura, avvio in locale e pubblicazione sono descritti nel [README.md](README.md).

Il sito è stato ricavato a dicembre 2026 dal vecchio WordPress, che era stato violato. I testi vengono dalla cache delle pagine del sito 2015–2016. Del sito 2017–2019 non esiste il database, quindi non è stato possibile recuperarlo.

Fuori dal repository c'è la copia completa dell'installazione originale: `C:\Users\utente\Workspace\AnemosClub_originale_2026-12-18.zip`. Contiene `wp-config.php` con credenziali in chiaro e tutti i media non usati (mp3, PDF di spartiti, foto 2017–2019). Non va mai aggiunta al repository.

## Convenzioni

- Gli indirizzi sono quelli del vecchio WordPress (`/pagina-di-esempio/` è "L'idea", `/home/collaborazioni/` è "Gli amici del coro", `/331/` è un articolo). Non rinominare le cartelle: i link esterni puntano lì.
- Tutti i link e le risorse partono dalla radice (`/assets/...`). Per vedere il sito in locale serve un server: c'è la configurazione `anemos-statico` in `.claude/launch.json`, che avvia `python -m http.server 8080`.
- Menu e piè di pagina sono copiati in ogni `index.html` e in `404.html`. Quando li cambi, aggiornali in tutti i file.
- Aggiungendo una notizia, crea la cartella `/<slug>/index.html`, aggiungila in cima all'elenco di `notizie/index.html` e aggiorna le "Ultime notizie" della home (le 3 più recenti).
- Per scelta non sono stati ripresi i testi di canzoni, le citazioni di terzi, gli mp3 di brani commerciali e un'immagine stock. La playlist usa solo video YouTube incorporati con `youtube-nocookie.com`.
- `.gitignore` esclude qualsiasi `.php` e `.zip`: il sito non deve tornare a contenere PHP.
- `.htaccess` (Apache, hosting Aruba) imposta la pagina 404 e porta alla home gli indirizzi del vecchio WordPress.
