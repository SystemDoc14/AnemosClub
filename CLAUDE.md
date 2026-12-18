# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Cos'è questa cartella

Copia dei file del sito WordPress **anemos.club** (associazione/coro "Anemos Club"), scaricata dall'hosting. Non è un progetto di sviluppo: niente git, niente build, lint, test o gestori di pacchetti (nessun `composer.json`/`package.json`). Non c'è nemmeno un dump del database, quindi contenuti, tema attivo e plugin attivi non sono ricavabili dai file (stanno nella tabella `wp_options`).

Il percorso originale sul server (`/web/htdocs/www.anemos.club/home/wordpress/`, da `WPCACHEHOME`) è quello tipico dell'hosting condiviso Aruba.

## Struttura

- **Radice**: WordPress **5.1** (`wp-admin/`, `wp-includes/`, `wp-content/`). Mancano `index.php`, `wp-config.php` e `.htaccess` in radice; c'è solo `index.html`, una pagina statica "Sito in costruzione".
- **`wp-admin/wp-config.php`**: il `wp-config.php` del sito, finito per errore dentro `wp-admin/`. Contiene credenziali DB e chiavi/salt in chiaro: non riportarne i valori (vedi regole del workspace). Imposta anche `WP_CACHE`, `DISABLE_WP_CRON`, `FS_CHMOD_*` a 0755 e `table_prefix = 'wp_'`.
- **`wp-content/`**: solo temi e plugin di terze parti, nessun codice scritto su misura. Temi: `suffice` (ThemeGrill), `medical-heed`, `fundraiser-lite`, `twenty*`. Plugin: `siteorigin-panels`, `everest-forms`, `bookable-events`, `suffice-toolkit`, `themegrill-demo-importer`, `minimal-coming-soon-maintenance-mode`, ecc.
- **`vecchio/`**: installazione precedente, WordPress **4.5.3** con tema `twentythirteen`. `vecchio/wp-content/cache/supercache/www.anemos.club/` contiene le pagine HTML statiche del vecchio sito (chi siamo, coristi, appuntamenti, contatti, playlist…), utili per recuperare i contenuti testuali senza database.
- **`davide/wp-content/`**: vuota.

## Il sito era compromesso

Il 18/12/2026 sono stati eliminati da questa copia i file malevoli trovati:

- la cartella `ZZZ_EXTRA WP/`, con circa 64.000 pagine spam SEO codificate in base64 (6 GB);
- il falso tema `wp-content/themes/bjwhzjjbuo/`;
- la cartella `wp-content/plugins/apikey/`;
- le backdoor `wp-content/uploads/2019/1*/zgepd_oddsd*.php`;
- 27 archivi `wp-content/uploads/2019/*/apikey*.zip`, cioè il plugin malevolo caricato più volte.

Il `.gitignore` continua a escludere questi percorsi, oltre a `wp-config.php`, alle cache e ai log: tenerli fuori dal repository quando si modifica quel file.

I file `.php` dentro `uploads/` vanno considerati sospetti per definizione; l'unico rimasto, `tg-demo-pack/tg-demo-config.php`, è del plugin ThemeGrill demo importer. Anche il core in radice e `vecchio/` vanno verificati prima di riusarli: si possono confrontare con le versioni ufficiali di WordPress 5.1 e 4.5.3.

## Avvio in locale

Così com'è il sito non si avvia: servono PHP, MySQL/MariaDB, un dump del database (non presente) e un `wp-config.php` in radice con credenziali locali. Le credenziali vanno lette da Passbolt e non scritte nel file. Prima di qualunque avvio locale conviene verificare il core e i plugin, perché il sito è stato compromesso.
