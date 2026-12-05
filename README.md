# Ciuchino Level — V1.1

Livella per camper che dice **su quali ruote mettere i cunei e a che altezza**. È un'app web installabile (PWA) per Chrome su Android: usa i sensori del
telefono oppure un sensore IMU esterno (Bluetooth o USB). Funziona **senza server, senza account e senza rete** (la rete serve solo per aprirla la prima volta).
Dentro l'app si chiama «Camper in Piano»; «Ciuchino Level» è il nome del progetto e dell'icona (un asinello con una livella).

---

## ★ La versione ufficiale V1.1

> ### `CiuchinoLevel_V1.1.html`
> App completa in **un solo file** (338.119 byte) · SHA-256 `160a98e0a3151bbb18c588c4c2fa5b7f174c288c5ae4ea56373d2707fd04d3cd`

* È identica, byte per byte, a `release/index.html`. È la V1.0 (la «build interna 7», congelata il 2026-12-01) con **due modelli di cunei in più**: *Fiamma Level Up Jumbo* (gradini 6 · 11 cm) e
  *Fiamma Level Up Premium* (7 · 13 · 17 cm). Il calcolo, i sensori e il resto dell'app sono quelli della V1.0; il piè di pagina dell'app ora dice «versione 1.1».
* La **V1.0 è conservata intatta** in `archivio/CiuchinoLevel_V1.0.html` (337.656 byte, SHA-256 `e4a70f3f2405ddfdd3b55d24a7035ef2fe3ac9993396b9b7653f3c981977e3a1`).
* Per **installarla come app** e usarla senza rete servono anche gli altri 6 file di `release/` (service worker, manifest, 4 icone): vedi sotto.
* Per controllare che nulla sia stato modificato: `node tools/verify-release.mjs`.

> **Stato onesto della V1.1.** Tutte le prove sono simulazioni su un computer (sensori finti, Bluetooth e USB finti). Le prime versioni sono state usate dall'utente sul suo Pixel 9 Pro XL;
> le ultime modifiche (modelli di cunei, 2 o 3 cunei, un cuneo solo) **non sono ancora state provate sul camper**, e il parser del sensore WitMotion non è mai stato provato con un sensore vero.
> Le altezze dei due modelli nuovi sono lette da un disegno quotato, non misurate sui cunei. **Con il Fiamma Level Up Premium alla tolleranza predefinita (0,6°) circa 1 terreno simulato su 70
> non arriva mai in piano (i cunei «rimbalzano» fra davanti e dietro): portare la tolleranza a 0,7° in Impostazioni lo evita.** L'elenco completo dei limiti è in [`PROJECT_STATE.md`](PROJECT_STATE.md), §10.

---

## Cosa c'è in questa cartella

```
CiuchinoLevel-V1.1/
├── CiuchinoLevel_V1.1.html   ← FILE UFFICIALE V1.1 (l'app in un solo file)
├── README.md                 ← questo file: installare, usare, sviluppare
├── PROJECT_STATE.md          ← stato del progetto: architettura, modello matematico, decisioni, problemi noti
├── CHANGELOG.md              ← registro delle versioni (V1.1, V1.0 e storia precedente)
├── FILES.md                  ← elenco di tutti i file e di tutte le risorse necessarie
├── SHA256SUMS.txt            ← impronte SHA-256 dei file congelati
├── package.json              ← comandi di comodo (npm run …); non ha dipendenze
├── archivio/                 ← la V1.0 ufficiale (un solo file), intatta, per confronto
├── release/                  ← pacchetto PWA da pubblicare, 7 file — CONGELATO, non si modifica
├── src/                      ← sorgenti da cui si ricostruisce release/ (template, service worker, manifest, icone, caratteri, raglio)
├── tools/                    ← build, verifica, studio statistico, generatore di icone
├── tests/                    ← test dei calcoli (Node) e test nel browser (Python + Playwright)
└── docs/screenshots/         ← 5 schermate (simulazione su computer)
```

![In piano](docs/screenshots/01-in-piano.png)
![Due ruote](docs/screenshots/02-due-ruote.png)
![Un cuneo solo](docs/screenshots/03-un-cuneo.png)

*(Schermate di simulazione su un computer; la vista orizzontale e le impostazioni dei cunei sono in `docs/screenshots/04…` e `05…`.)*

---

## Installare e usare

**Serve:** Chrome su Android e un indirizzo **https**. Chrome non dà i sensori di movimento alle pagine aperte da file o da indirizzi senza https.

1. **Pubblica** i **7 file di `release/`** (già estratti, tutti nella *stessa cartella*) su un sito https: il tuo hosting oppure GitHub Pages.
   I file sono: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-192.png`, `icon-maskable-512.png`.
   Questo progetto non contiene alcuna configurazione di hosting e non ha pubblicato nulla: è una scelta di chi lo possiede. Funziona anche in una sottocartella (percorsi relativi).
2. **Apri** l'indirizzo con Chrome sul telefono → menu ⋮ → **Installa app**. Se si apre come una normale pagina internet invece che a schermo intero, apri Impostazioni › *Installa come app*: il pannello dice quale file manca o che cosa non va.
3. **Impostazioni:** passo e carreggiata del camper (cm), modello dei cunei (o gradino e altezza massima a mano), quanti cunei hai (2 o 3), tolleranza, e come è rivolta la parte alta del telefono.
4. **Piani › Memorizza piano:** con il camper già **in piano** (controllato con una livella a bolla) e il telefono appoggiato nel posto che userai di solito. Servono 5 secondi.
5. **Livella:** l'app mostra beccheggio e rollio e dice quali ruote alzare («Solleva 2 ruote», «Basta un cuneo»…). Sali sui cunei, l'app rilegge, e quando è verde sei in piano.

Facoltativi, in Impostazioni: bip e vibrazione, **raglio dopo 4 secondi di bolla verde**, vista **orizzontale a schermo fisso** (per un monitor in cast), schermo sempre acceso, sensore esterno.
Senza sensori si può provare tutto con «Simulazione».

Sensore esterno (Bluetooth o USB): vedi [`PROJECT_STATE.md`](PROJECT_STATE.md) §6–7. Via USB serve un cavo OTG.

---

## Provare l'app dal computer

```
cd release
python3 -m http.server 8000        # poi apri http://localhost:8000 con Chrome
```

`localhost` conta come indirizzo sicuro, quindi il service worker funziona; un computer non ha i sensori di movimento: usa **Impostazioni › Simulazione**.
(Dal telefono, `http://indirizzo-del-computer:8000` **non** basta: senza https i sensori restano bloccati.)

---

## Sviluppare

**Requisiti.** Per costruire e per i test dei calcoli: **Node.js 18 o più recente** (nessun pacchetto da installare). Per i test nel browser: Python 3, `pip install playwright` e Chrome o Chromium
(se serve, `CHROME_PATH=/percorso/di/chrome`). Per rigenerare le icone (facoltativo): Python 3 con numpy, Pillow e scipy.

**Comandi** (dalla cartella principale; equivalenti `npm run …` se hai npm):

| Comando | Che cosa fa |
|---|---|
| `node tests/run-all.mjs` | **247 controlli** sui calcoli: assi, piano memorizzato, angoli, ruote e cunei, arrotondamento, modelli, parser dei sensori, raglio, installazione (pochi secondi) |
| `node tests/mutation-check.mjs` | rompe di proposito 13 punti del codice in una copia e verifica che i test se ne accorgano |
| `python3 tests/ui/run-ui.py` | **974 controlli nel browser** con sensori finti (circa 9 minuti); salva le schermate in `tests/ui/_out/` |
| `node tools/build.mjs` | costruisce l'app dai sorgenti di `src/` in `build/` |
| `node tools/build.mjs --check` | ricostruisce in memoria e confronta, byte per byte, con `release/` |
| `node tools/verify-release.mjs` | controlla le impronte di `SHA256SUMS.txt` e che il file ufficiale sia uguale a `release/index.html` |
| `node tools/study-advice.mjs` | statistiche sui consigli dei cunei su terreni casuali simulati |

**Come è fatta.** Un solo file HTML: `src/template.html` (CSS, HTML e un solo `<script>`), con tre segnaposto (caratteri, favicon, raglio) che la build incorpora in base64.
La logica di calcolo sta in blocchi delimitati da marcatori (`CORE`, `PARSERS`, `BRAY`, `PWA`) che i test estraggono e provano senza browser. Dettagli in [`PROJECT_STATE.md`](PROJECT_STATE.md) §2.

**Per cambiare qualcosa** (la V1.1 non si tocca: ogni modifica fa una nuova versione; per aggiungere un modello di cunei basta una riga in `WEDGE_PRESETS`, vedi `PROJECT_STATE.md` §4 e §13):
1. modifica `src/template.html` (o gli altri file di `src/`), una modifica piccola per volta;
2. `node tools/build.mjs` e prova l'app da `build/` servita in https o da `localhost`;
3. lancia i test (tabella sopra) e, se hai cambiato le costanti del calcolo, `node tools/study-advice.mjs`;
4. per pubblicare: aggiorna il numero di versione nel piè di pagina, il nome della cache in `src/pwa/sw.js` (senza, i telefoni restano sulla versione vecchia), `package.json`, `CHANGELOG.md` e `SHA256SUMS.txt`.

I test leggono `release/index.html`: per provare una versione nuova copia lì la build, oppure cambia il percorso nei test.

---

## Documenti

* [`PROJECT_STATE.md`](PROJECT_STATE.md) — **da leggere per primo** se si riprende il progetto: obiettivo, architettura, modello matematico, quattro appoggi e cunei, calibrazione, sensori, BLE/USB,
  stabilizzazione, funzioni implementate, **problemi noti**, **decisioni da non cambiare**, test.
* [`CHANGELOG.md`](CHANGELOG.md) — le versioni 1.1 e 1.0 e la storia che le ha precedute.
* [`FILES.md`](FILES.md) — ogni file del progetto e ogni risorsa necessaria per eseguirlo.

## Diritti e licenze

* **Caratteri** Barlow e Barlow Condensed: SIL Open Font License 1.1 (testi in `src/fonts/`).
* **Raglio** (`src/assets/raglio_originale.mp3`) e **immagine dell'icona** (`src/assets/originali/ciuchino-level-originale.png`): forniti dall'utente, che ne detiene i diritti.
* **Codice dell'app e dei test:** nessuna licenza è stata scelta (`package.json`: `UNLICENSED`); decide l'autore del progetto.
