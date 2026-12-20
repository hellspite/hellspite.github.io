# Hellspite — memoria del progetto

Sito ufficiale di **Hellspite** (progetto musicale: "scrivo e suono canzoni tristi per essere meno triste").
Questo file serve da memoria tra una sessione e l'altra: cosa c'è, come funziona, cosa è stato fatto e cosa resta da fare.
**Aggiornalo alla fine di ogni lavoro significativo** (sezioni "Storico" e "Da fare").

## Stack e struttura

- **Hugo** (extended, v0.147.0 in CI), nessun tema esterno: tutto in `layouts/` + `static/css/style.css`.
- Hosting: **GitHub Pages**, dominio custom `hellspite.com` (`static/CNAME`), `baseURL` fisso in `hugo.toml` con https.
- Bilingue **IT (default, senza prefisso) / EN (`/en/`)**: contenuti in `content/it` e `content/en`, etichette UI in `i18n/it.toml` e `i18n/en.toml`.
- Sito one-page: `layouts/index.html` contiene tutte le sezioni nell'ordine **News → Live → Musica → Video → Foto → Contatti**. Se non ci sono date in programma, Live scende tra Foto e Contatti (anche nel menu): la regola è in `partials/live-has-upcoming.html`, la sezione in `partials/section-live.html`.

| Cosa | Dove |
|---|---|
| Config, link piattaforme, email, Instagram, YouTube, ID album Bandcamp | `hugo.toml` (`[params]`) |
| Date live | `data/live.yaml` (campi: date, venue, city, address, time, link, sold_out) |
| Video YouTube | `data/videos.yaml` (ID, `title` facoltativo: altrimenti Hugo lo legge da YouTube al build) |
| Foto Instagram (generato in automatico, non editare a mano) | `data/instagram.json` + `assets/img/instagram/` |
| News | `content/{it,en}/news/*.md` (stesso nome file = traduzione collegata) |
| Template | `layouts/index.html`, `layouts/_default/baseof.html`, `layouts/news/`, `layouts/partials/` |
| Immagini hero / copertina | `assets/img/hero.jpg`, `assets/img/album-cover.jpg` (convertite in WebP da Hugo) |

## Automazioni (GitHub Actions)

- `deploy.yml` — build + deploy su push a `main`, a mano, **ogni giorno alle 04:25 UTC** (così le date live passate spariscono anche senza push) e dopo il workflow Instagram.
  - Non passare `--baseURL` al build: `configure-pages` restituisce `http://` col dominio custom.
- `instagram.yml` — ogni giorno alle 06:00 UTC scarica gli ultimi 9 post via Graph API (secrets `INSTAGRAM_TOKEN`, `INSTAGRAM_IG_USER_ID`) e committa su `main`.
- `keepalive.yml` — ogni lunedì riabilita i workflow programmati (GitHub li spegne dopo 60 giorni senza commit).

## Convenzioni

- Messaggi di commit in italiano, formato `Area: cosa cambia` (es. `Live: aggiunge data ...`).
- Date: formato internazionale con nomi di mese/giorno tradotti in base alla lingua della pagina.
- Per una nuova news: creare il file sia in `content/it/news/` sia in `content/en/news/` con lo stesso nome.
- Per una nuova data live: aggiungere una voce in `data/live.yaml`; le date passate finiscono da sole in "Date passate".

## Storico (cosa è stato fatto)

- **giu 2026** — Setup iniziale Hugo; sezioni Video, News, Foto; nav con hamburger su mobile; icone SVG nei contatti; hero panoramica con logo integrato; copertina album cliccabile; workflow Instagram automatico con immagini locali; SEO (Open Graph, Twitter Card, canonical, favicon, robots.txt); CNAME per `hellspite.com`; email `hellspite@hellspite.com`; date live con indirizzo e orario; prima news "Il sito è online".
- **estate–autunno 2026** — Riordino sezioni; data live 11/09/2026 a Latina; scorrimento fluido e ottimizzazioni mobile; nome band e prossima data nell'hero; player Bandcamp embed; lightbox foto; immagini WebP; i18n completo IT/EN con switcher, hreflang e lingua ricordata; date tradotte; news leggibili in home con archivio separato; fix `baseURL` (usciva http); archivio automatico delle date passate; rebuild giornaliero; keepalive settimanale dei workflow (ultimo commit: 2026-11-07).
- **nov 2026** — Aggiunto `CLAUDE.md` come memoria; eliminato `data/photos.yaml` (non più usato). Icona per "Aggiungi a Home" su iPhone: `static/apple-touch-icon.png` (180×180, iOS ignora le favicon SVG) + `static/site.webmanifest` con icone 192/512 in `static/img/`. Se cambia `favicon.svg`, rigenerare anche le PNG.

- **dic 2026** — News "Ospite di Mike Orange a “Un disco alla volta”" (puntata #42 del podcast, video YouTube `SBTD0V8vGAI` incorporato con lo shortcode `{{< youtube >}}` di Hugo), IT + EN.

- **dic 2026** — Revisione generale del sito (elenco di proposte, vedi "Da fare"). Sistemati subito: anteprima social (`og:image` puntava a `/img/hero.jpg`, che non esiste perché l'hero sta in `assets/` ed esce solo in WebP → ora Hugo genera un JPG 1200×630 ritagliato a destra); pagina 404 (`layouts/404.html`, GitHub Pages usa solo `/404.html`, quella IT, che ha anche una riga in inglese); `disableKinds` era finito sotto `[params]` in `hugo.toml` e quindi non funzionava → sitemap e feed di `/tags/` e `/categories/` vuoti.

- **dic 2026 (2)** — Secondo giro della revisione: in home la news più recente è intera e le altre in anteprima con "Leggi tutto"; Live in fondo quando non ci sono date; contatti con riga booking e icone Bandcamp/YouTube (`params.youtube`); titoli dei video; `--muted` schiarito (#8a837c, 5,2:1) ed etichette più grandi; menu a hamburger fino a 1140px (prima la barra si accavallava al logo tra 641 e ~1040px); font EB Garamond ospitato in `static/fonts/` (niente Google Fonts); video YouTube con miniatura servita dal sito e player `youtube-nocookie` solo al click (shortcode `layouts/shortcodes/youtube.html`, partial `yt-thumb.html` / `yt-title.html`: scaricano miniatura e titolo al build con `resources.GetRemote`, e se falliscono il build va avanti lo stesso); JSON-LD `MusicGroup` + `MusicEvent` per le date in programma (`partials/jsonld.html`).

## Da fare / idee aperte

- [ ] **Link canale YouTube**: `youtube = ""` in `hugo.toml` → l'icona nei contatti non compare finché non c'è.
- [ ] **Link Spotify e Deezer**: in `hugo.toml` sono vuoti (`spotify = ""`, `deezer = ""`), quindi i pulsanti non compaiono.
- [ ] **Date live**: tutte le date in `data/live.yaml` sono passate (l'ultima è l'11/09/2026) → aggiungere le prossime quando ci sono.
- [ ] **Token Instagram**: i token Graph API scadono; se le foto smettono di aggiornarsi, rigenerare il secret `INSTAGRAM_TOKEN`. Il workflow usa l'API `v18.0`, valutare di aggiornarla.
- [ ] **Foto Instagram vecchie**: il workflow scarica le nuove immagini ma non cancella quelle che escono dagli ultimi 9 → `assets/img/instagram/` cresce nel tempo.

<!-- Aggiungi qui sotto nuovi obiettivi man mano che emergono -->

### Proposte della revisione di dic 2026 (da valutare con Emiliano)
- [ ] **Bio / "Chi sono"**: il sito non dice chi è Hellspite né che musica fa. Sezione breve IT + EN (testo da Emiliano).
- [ ] **Alt delle foto**: usare la didascalia Instagram (il workflow può scaricare il campo `caption`).
- [ ] **Immagine hero piccola**: `hero.jpg` è 850×315; l'anteprima social 1200×630 è ingrandita. Se esiste un originale più grande, sostituirla.

