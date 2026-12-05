# Elenco dei file e delle risorse necessarie (FILES.md)

Tutto ciò che serve per **eseguire** l'app, per **ricostruirla** e per **verificarla**. Le impronte (SHA-256) di ogni file congelato sono in `SHA256SUMS.txt`.
**File ufficiale della versione 1.1: `CiuchinoLevel_V1.1.html`.** (La V1.0 ufficiale è conservata intatta in `archivio/CiuchinoLevel_V1.0.html`.)

---

## 1. Per eseguire l'app

### 1.1 Un file solo: `CiuchinoLevel_V1.1.html` (338.119 byte)
È l'app completa e autosufficiente: pagina, stile, programma, i tre caratteri, la piccola icona della linguetta e il raglio sono **dentro il file**.
Servito da un indirizzo **https** funziona e dà accesso ai sensori. Da solo **non** si può installare come app né usare senza rete (mancano manifest, icone e service worker: i collegamenti a quei file danno solo errore 404, senza danni).
Aperto come file dal telefono (`file://`) si apre, ma **Chrome non dà i sensori**.

### 1.2 Pacchetto completo: i 7 file di `release/`, **tutti nella stessa cartella**

| File | Byte | A che cosa serve | Se manca |
|---|---|---|---|
| `index.html` | 338.119 | l'app (identica al file ufficiale) | l'app non c'è |
| `sw.js` | 1.589 | service worker: tiene l'app in memoria (uso senza rete) e la aggiorna | niente uso senza rete; il pannello «Installa come app» lo segnala |
| `manifest.webmanifest` | 706 | nome, colori, a schermo intero, elenco icone | Chrome non propone l'installazione |
| `icon-192.png` | 91.662 | icona «any» 192×192 | installazione impossibile (serve un'icona da almeno 192) |
| `icon-512.png` | 535.628 | icona «any» 512×512 | avviso: schermata di avvio |
| `icon-maskable-192.png` | 48.996 | icona adattiva Android 192×192 | avviso: icona piccola su fondo bianco |
| `icon-maskable-512.png` | 279.721 | icona adattiva 512×512; anche `apple-touch-icon` | come sopra |

Per pubblicarla: copiare questi 7 file, già estratti, nella stessa cartella di un sito https (il proprio hosting o GitHub Pages). Funziona anche in una sottocartella (percorsi relativi).
Il nome `index.html` non si cambia (lo usano manifest e service worker).

---

## 2. Risorse esterne durante l'esecuzione: **nessuna**

* Nessuna CDN, nessun carattere o script scaricato da altri siti, nessuna API, nessun server proprio, nessun account, nessuna statistica.
* L'unica rete usata è il download dei file dell'app dal sito in cui li hai pubblicati (e solo finché il service worker non li ha in memoria).
* **Incorporato nel file:** caratteri *Barlow* 400 e 600 e *Barlow Condensed* 700 (solo latino, woff2 in base64), favicon 64 px, raglio (mp3 in base64).
* **Dati dell'utente:** restano nel telefono, in `localStorage` (chiave `camper-in-piano.v1`). Copia di sicurezza: testo da copiare/incollare nell'app.

---

## 3. Requisiti dell'ambiente di esecuzione

* **Browser:** Chrome su Android, aggiornato (il codice descrive il comportamento di Chrome 121 o più recente per i permessi dei sensori). La pagina deve essere in **contesto sicuro** (https oppure `http://localhost`) e **non dentro un'anteprima/iframe**.
* **Funzioni del browser usate:** sensori di movimento e orientamento (`devicemotion`, `deviceorientation`), Web Bluetooth, Web Serial, Screen Wake Lock, Web Audio, Vibration, Fullscreen e blocco dell'orientamento, `localStorage`,
  service worker e Cache Storage, manifest. **Ognuna è facoltativa**: se manca, l'app lo dice e continua con il resto (l'unica indispensabile per misurare è l'accesso ai sensori, dal telefono o da un sensore esterno, oppure la simulazione).
* **Permessi:** sensori di movimento per il sito (di norma concessi da Chrome); «dispositivi vicini» per il Bluetooth; la porta USB si concede dal selettore del browser. Nient'altro (nessuna posizione, nessuna fotocamera, nessun microfono).
* **Hardware facoltativo:** un sensore IMU Bluetooth (WitMotion WT901BLE / BWT901 / WT9011DCL — **da verificare**), un sensore USB-seriale con cavo **OTG**, oppure un sensore «fai da te» che invia righe di testo.
* **Non supportati:** iPhone/Safari (non ha Web Bluetooth né Web Serial; il resto non è stato provato).

---

## 4. Per sviluppare e verificare (non servono per usare l'app)

| Strumento | Per che cosa | Versione usata nella verifica |
|---|---|---|
| **Node.js ≥ 18** (nessun pacchetto npm) | build, test dei calcoli, controllo a mutazioni, verifica delle impronte, studio statistico | 22.23.5 |
| **Python 3** + `playwright` (`pip install playwright`) | test nel browser | Python 3.13, Playwright 1.63.0 |
| **Chrome o Chromium** | test nel browser (`CHROME_PATH=/percorso` per sceglierlo; altrimenti il Chromium di Playwright) | Chromium 157 |
| Python 3 + `numpy`, `Pillow`, `scipy` | solo `tools/make_icons.py` (rigenera le icone) | numpy 2.5.3, Pillow 12.3.0, scipy 1.18.1 |

Un server locale per provare l'app (`python3 -m http.server`, dentro `release/`) basta; non serve nient'altro.

---

## 5. Elenco di tutti i file della cartella

**Radice**

| File | Contenuto |
|---|---|
| `CiuchinoLevel_V1.1.html` | **file ufficiale V1.1**: l'app in un solo file (= `release/index.html`) |
| `README.md` | installare, usare, sviluppare |
| `PROJECT_STATE.md` | stato del progetto: architettura, modello matematico, sensori, decisioni, problemi noti |
| `CHANGELOG.md` | registro delle versioni |
| `FILES.md` | questo elenco |
| `SHA256SUMS.txt` | impronte SHA-256 dei file congelati (controllo: `node tools/verify-release.mjs`) |
| `package.json` | comandi `npm run …`; nessuna dipendenza |
| `.gitignore` | esclude `build/`, `node_modules/`, `__pycache__/`, `tests/ui/_out/` |

**`archivio/`** — `CiuchinoLevel_V1.0.html`: il file ufficiale della V1.0 (337.656 byte), intatto, solo per confronto o ritorno alla versione precedente. Non serve per eseguire o costruire la V1.1; le sue impronte sono in `SHA256SUMS.txt`.

**`release/`** — pacchetto PWA **congelato** (7 file, §1.2).

**`src/`** — sorgenti da cui `tools/build.mjs` ricostruisce `release/` identico, byte per byte

| File | Contenuto |
|---|---|
| `src/template.html` | **il codice dell'app** (HTML, CSS, JavaScript) con tre segnaposto: `/*__FONTS__*/`, `<!--__ICON__-->`, `__BRAY_B64__` |
| `src/pwa/sw.js`, `src/pwa/manifest.webmanifest` | service worker e manifest (copiati in `release/` così come sono) |
| `src/assets/icons/*.png` | le quattro icone (192, 512, maskable 192 e 512) |
| `src/assets/favicon-64.png` | favicon, incorporata nel file HTML |
| `src/assets/raglio_originale.mp3` | il raglio (65.246 byte), incorporato nel file HTML |
| `src/assets/originali/ciuchino-level-originale.png` | l'immagine originale dell'icona (1254×1254, 2,4 MB), da cui `tools/make_icons.py` ricava le icone |
| `src/fonts/*.woff2` | Barlow 400 e 600, Barlow Condensed 700 (latino) |
| `src/fonts/LICENSE-Barlow.txt`, `LICENSE-BarlowCondensed.txt` | licenza SIL Open Font License 1.1 dei caratteri |

**`tools/`**

| File | Contenuto |
|---|---|
| `build.mjs` | costruisce l'app (`build/`) e con `--check` la confronta con `release/` |
| `verify-release.mjs` | controlla `SHA256SUMS.txt` e che il file ufficiale sia uguale a `release/index.html` |
| `study-advice.mjs` | statistiche sui consigli dei cunei su terreni simulati |
| `make_icons.py` | rigenera le icone dall'immagine originale (facoltativo) |

**`tests/`** — leggono `release/index.html`

| File | Contenuto |
|---|---|
| `run-all.mjs` | lancia i 4 file Node e stampa il riepilogo (`-v` per ogni controllo) |
| `test-core.mjs` (133), `test-ext.mjs` (43), `test-bray.mjs` (27), `test-pwa.mjs` (44) | test dei calcoli (247 controlli) |
| `mutation-check.mjs` | controllo a mutazioni (13) |
| `ui/run-ui.py` | lancia i test nel browser e stampa il riepilogo |
| `ui/_paths.py`, `ui/uihelp.py` | percorsi e funzioni di aiuto comuni |
| `ui/ui_test2.py` (60), `ui_test_land.py` (469), `ui_test_ext.py` (84), `ui_test_bray.py` (63), `ui_test_install.py` (119), `ui_test_v7.py` (132), `pwa_test.py` (20), `pwa_subpath_test.py` (27) | test nel browser (974 controlli in tutto) |
| `ui/_out/` | creata dai test: schermate di prova; **non** fa parte del progetto |

**`docs/screenshots/`** — cinque schermate di simulazione: `01-in-piano`, `02-due-ruote`, `03-un-cuneo`, `04-orizzontale`, `05-impostazioni-cunei`. Sono state fatte con la V1.0 e non sono state rifatte: nella V1.1 l'unica differenza visibile è che il menu dei modelli di cunei (`05…`) ne elenca sei invece di quattro.

---

## 6. Risorse di terzi e diritti

| Risorsa | Origine | Diritti |
|---|---|---|
| Barlow, Barlow Condensed (latino, woff2) | pacchetto `@fontsource` 5.3.0; caratteri di «The Barlow Project Authors» (github.com/jpt/barlow) | SIL Open Font License 1.1 (testi in `src/fonts/`): uso e redistribuzione consentiti, con la licenza |
| Raglio (`raglio_originale.mp3`) | fornito dall'utente (generato con ElevenLabs, come da sua indicazione) | dell'utente |
| Immagine «Ciuchino Level» e icone derivate | fornita dall'utente | dell'utente |
| Codice dell'app, test, strumenti, documenti | scritti per questo progetto | nessuna licenza scelta (`UNLICENSED`): decide l'autore |

Nessun'altra risorsa di terzi è inclusa o richiesta.
