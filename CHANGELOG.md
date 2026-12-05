# Registro delle versioni (CHANGELOG)

Formato ispirato a «Keep a Changelog». Numeri di versione: MAGGIORE.MINORE.CORREZIONE. Date: AAAA-MM-GG. Il testo è in italiano come l'app.
La voce più recente è in alto. Ogni nuova versione deve aggiungere qui la sua voce (vedi `PROJECT_STATE.md`, §13).

---

## [1.1.0] — 2026-12-04 — Due modelli di cunei in più: Fiamma Level Up Jumbo e Fiamma Level Up Premium

**Richiesta:** «Aggiungiamo all'applicazione alcuni altri cunei», con la schermata dell'inserzione Amazon.it del *Fiamma 97901-053 Kit Level Up Jumbo* (disegno quotato 14 / 11 / 6 cm, 58 × 24 cm) e, fra le miniature,
il Level Up standard (13 / 10 / 7 / 4 cm, 57 × 20 cm: già presente nell'app) e un cuneo grande (83 × 26–31 cm, quote 20 / 17 / 13 / 7 cm). Aggiunti i due modelli che mancavano.

**File ufficiale:** `CiuchinoLevel_V1.1.html` — 338.119 byte — SHA-256 `160a98e0a3151bbb18c588c4c2fa5b7f174c288c5ae4ea56373d2707fd04d3cd`.
È identico, byte per byte, a `release/index.html`. La V1.0 ufficiale resta **intatta** in `archivio/CiuchinoLevel_V1.0.html` (SHA-256 `e4a70f3f…3a1`).

### Aggiunto nell'app
- **Fiamma Level Up Jumbo**: gradini **6 · 11 cm** (due soli gradini; kit da due cunei, 58 × 24 cm).
- **Fiamma Level Up Premium**: gradini **7 · 13 · 17 cm** (set da due cunei, 83 × 31 × 20 cm).
- Nel menu delle Impostazioni i modelli sono ora sei, in quest'ordine: Fiamma Level Up, Jumbo, Premium S, Premium, Thule Levelers, Milenco Quattro 3. Il menu e il testo dei gradini si costruiscono da soli dall'elenco `WEDGE_PRESETS`: nessuna funzione è stata cambiata.
- **Etichette di versione:** il piè di pagina dice «versione 1.1» (era «versione 7») e la cache del service worker si chiama `camper-in-piano-v1.1` (era `camper-in-piano-v7`). Al primo avvio dopo la pubblicazione il telefono scarica la versione nuova
  (si vede alla seconda apertura dell'app) e cancella la vecchia memoria; piani e impostazioni salvati (`camper-in-piano.v1`) non si toccano.

**Come sono stati ricavati i gradini.** Nei disegni di Fiamma la quota più alta è l'altezza *totale* del cuneo, con il fermo di fine corsa (circa 3 cm): Level Up 13 = 10 + 3, Jumbo 14 = 11 + 3, Premium 20 = 17 + 3.
La ruota poggia sui gradini, quindi nell'app si usano gli altri: Jumbo 6 · 11, Premium 7 · 13 · 17. Le quote coincidono con le schede di rivenditori (Camperlands per il Jumbo, Berger Camping UK per il Premium).
Un rivenditore elencava invece per il Jumbo tre livelli 4 · 7 · 10 (quelli del Level Up standard, probabile scheda copiata): si è seguito il disegno dell'utente. Nessuna altezza è stata misurata su un cuneo vero (`PROJECT_STATE.md`, §10, n. 17).

**Nessun'altra modifica all'app.** Il blocco `CORE` differisce dalla V1.0 solo per le due righe dei modelli e un commento; i blocchi `PARSERS`, `BRAY` e `PWA` (sensori, Bluetooth e USB, raglio, installazione) sono identici, byte per byte.
L'algoritmo di calcolo non è stato toccato.

### Limite noto emerso con i nuovi modelli (non corretto, documentato)
- **Tolleranza troppo stretta per il primo gradino** (`PROJECT_STATE.md`, §10, n. 16). Con il **Premium** (primo gradino 7 cm) alla tolleranza predefinita 0,6° circa 1 terreno simulato su 70 (22 su 1605) non arriva mai in piano:
  i cunei «rimbalzano» fra davanti e dietro. Da 0,61° in su (quindi con il valore 0,7° del cursore delle Impostazioni) nessuno. Il **Jumbo** (primo gradino 6 cm) ha lo stesso limite più in basso: nessun caso a 0,6°, il 4,5% a 0,5°.
  Regola pratica: metà del primo gradino deve stare dentro passo × sin(tolleranza). Il limite esisteva già, per tolleranze molto strette, con i modelli della V1.0 (a 0,3°); non era stato misurato.
  La V1.1 non lo corregge né lo segnala: la richiesta era aggiungere modelli e il calcolo non si tocca senza un motivo e una prova.

### Cambiato solo nei test e negli strumenti (non nell'app)
- `tests/test-core.mjs`: da 121 a **133** controlli. Sei modelli (nomi in ordine, id unici, almeno due gradini ciascuno); le quote di Jumbo e Premium; nuova sezione 18 (Jumbo a 1° di beccheggio, a 1° di rollio e a 3° «oltre il cuneo»; Premium a 3° e a 4°;
  metà del primo gradino contro la tolleranza); le prove sul modello fisico del Premium usano la tolleranza 0,7° (`testTol`); controllo del limite di §10, n. 16 (Premium a 0,6°, 0,62°, 0,65°, 0,7°; Jumbo a 0,6° e 0,5°).
- `tests/ui/ui_test_v7.py`: da 119 a **132** controlli (menu con sei modelli, quote, consiglio atteso, «oltre il cuneo» del Jumbo, Premium a 3°). `tests/ui/pwa_test.py` e `tests/ui/ui_test_install.py`: nuovo nome della cache e del piè di pagina.
  `tests/ui/_paths.py`, `tools/verify-release.mjs`, `package.json` (1.1.0): nome del file ufficiale e versione.
- Totali: **247** controlli sui calcoli (235), **974** nel browser (961), controllo a mutazioni 13 su 13.
- `tools/study-advice.mjs`: il generatore casuale ora riparte dallo stesso seme a ogni configurazione (prima era uno solo per tutte le righe, e aggiungere un modello spostava i terreni dei successivi).
  Le percentuali dei modelli già presenti sono perciò un poco diverse da quelle della V1.0 (altri terreni casuali, stesso calcolo): tabella nuova in `PROJECT_STATE.md`, §10, n. 6.
- `SHA256SUMS.txt` comprende anche `archivio/CiuchinoLevel_V1.0.html`.

---

## [1.0.0] — 2026-12-01 — Primo rilascio ufficiale: «Ciuchino Level V1.0»

**Congelamento della build interna 7.** La richiesta era: fissare lo stato attuale, **senza cambiare il funzionamento e senza nuove funzioni**, e rendere il progetto indipendente
dalla chat e dall'intelligenza artificiale con cui è stato scritto.

**File ufficiale:** `CiuchinoLevel_V1.0.html` — 337.656 byte — SHA-256 `e4a70f3f2405ddfdd3b55d24a7035ef2fe3ac9993396b9b7653f3c981977e3a1`.
È identico, byte per byte, a `release/index.html` e alla build 7 consegnata subito prima del congelamento.

### L'app (invariata)
Nessuna riga dell'app è stata modificata. Per questo il piè di pagina dice ancora «Camper in Piano · versione 7» e la cache del service worker si chiama `camper-in-piano-v7`:
**V1.0 = build interna 7**. Funzioni presenti (descritte in `PROJECT_STATE.md`, §9):

- Livella per camper con bolla, beccheggio e rollio, **consiglio per ruota** (centimetri e gradino del cuneo) e banner «Solleva N ruote» / «Basta un cuneo» / «In piano».
- **Modello a sospensione cedevole**: un cuneo alto *h* sotto una sola ruota inclina il camper di *h*/2 su entrambi gli assi; soluzione esatta con al massimo due ruote; scelta fra i gradini veri con un punteggio
  in unità di tolleranza; **arrotondamento per eccesso**; memoria del consiglio contro lo sfarfallio.
- Cunei: modelli preimpostati (Fiamma Level Up, Fiamma Level Up Premium S, Thule Levelers, Milenco Quattro 3) o a mano (gradino e altezza massima, anche rampa continua); impostazione **2 o 3 cunei**.
- Piani memorizzati (con il camper in piano) con compensazione dell'inclinazione del telefono; più piani; copia di sicurezza a testo.
- Sensori del telefono (4 orientamenti) e **sensori IMU esterni** via **Bluetooth** (testo/Nordic UART, WitMotion, personalizzato) e **USB** (testo, WitMotion).
- Rilevamento del movimento, isteresi del verde, bip e vibrazione, **raglio dell'asinello dopo 4 secondi di bolla verde costante**, schermo sempre acceso.
- **Vista orizzontale a schermo fisso** per il monitor in cast; tema chiaro/scuro; PWA installabile con uso senza rete e pannello di controllo dell'installazione.

### Aggiunto intorno all'app (non ne cambia il funzionamento)
- **Documentazione:** `README.md`, `PROJECT_STATE.md` (architettura, modello matematico, calibrazione, sensori, BLE/USB, stabilizzazione, problemi noti, decisioni da non cambiare), `CHANGELOG.md`, `FILES.md`, `SHA256SUMS.txt`.
- **Sorgenti** in `src/` e **build riproducibile** (`tools/build.mjs`): dai sorgenti si ricostruisce `release/` identico, byte per byte (`--check`).
- **Test dei calcoli** in `tests/` (Node, senza dipendenze): 235 controlli (calcoli 121, sensori esterni 43, raglio 27, installazione 44).
- **Test nel browser** in `tests/ui/` (Python + Playwright): 961 controlli in 8 file, con sensori, Bluetooth e porta seriale finti.
- **Controllo a mutazioni** (`tests/mutation-check.mjs`): 13 errori inseriti di proposito nel codice, tutti rilevati dai test.
- **Strumenti:** `tools/verify-release.mjs` (impronte SHA-256), `tools/study-advice.mjs` (statistiche sui consigli su terreni simulati), `tools/make_icons.py` (icone dall'immagine originale).
- **Schermate** di simulazione in `docs/screenshots/`.

### Cambiato solo nei test e negli strumenti (non nell'app)
- I percorsi dei test e degli strumenti sono ora relativi alla cartella del progetto (prima erano percorsi assoluti di una macchina di lavoro); i test leggono `release/index.html`.
- `tests/ui/ui_test_v7.py`: il controllo «rampa continua, una ruota sola bassa» accetta 9,3–9,7 cm invece di 9,4–9,5. Il valore esatto cade su un confine di arrotondamento (9,5 cm) e il rumore del simulatore
  (±0,003 cm) lo faceva oscillare fra 9,4, 9,5 e 9,6 (in 24 esecuzioni: 1, 15 e 8 volte). Era un controllo troppo stretto, non un difetto dell'app.
- `tests/ui/ui_test_v7.py`: tre controlli sulla stessa inclinazione (beccheggio 1,2°, rollio 1,0°, cunei a mano 2,5/10: quelli di «Personalizzato», «3 cunei» e «2 cunei») accettano ora tutti e due i consigli «10,0 · 5,0» e «10,0 · 2,5».
  Sono due consigli quasi alla pari (punteggio 1,39 e 1,42): quale appare dipende dal rumore delle prime letture, poi la memoria del consiglio lo tiene (in 40 prove: 5,0 nove volte su dieci, 2,5 una su dieci). Tutti e due lasciano il camper
  in tolleranza (il controllo fisico che segue resta invariato). Il problema è emerso durante la verifica del rilascio, ripetendo i test: erano controlli troppo rigidi, non un difetto introdotto; il comportamento è quello della build 7
  ed è descritto in `PROJECT_STATE.md`, §10, n. 7a.
- `tools/make_icons.py`: legge l'immagine originale da `src/assets/originali/` (prima aveva un percorso assoluto); verificato che riproduce le cinque immagini di `src/assets/` byte per byte.

### Problemi noti alla V1.0 (non corretti, solo documentati)
Elenco completo in `PROJECT_STATE.md`, §10. I principali:
- Mai provata sul camper con inclinazioni reali; le build 6 e 7 sono provate solo con test e simulazioni.
- Il parser del sensore WitMotion (WT9011DCL e famiglia) non è mai stato provato con un sensore vero; il fondoscala ±16 g è un'ipotesi; la porta USB su Android non è mai stata provata.
- iPhone/Safari non supportati e non provati.
- L'arrotondamento «per eccesso» è un compromesso: il 25–40% dei consigli simulati lascia il camper un po' corto ma entro la tolleranza, e l'interfaccia non lo segnala.
- Quando due consigli sono quasi alla pari, la stessa inclinazione può dare l'uno o l'altro (dipende dal rumore delle prime letture; poi la memoria del consiglio lo tiene). Tutti e due lasciano il camper in tolleranza.
- Con la rampa continua i centimetri mostrati possono variare di 0,1 cm col rumore.
- Il piano non avvisa se l'orientamento del telefono impostato è diverso da quello con cui è stato memorizzato.
- Il modello fisico (molle uguali, baricentro al centro) è un'ipotesi non misurata su un camper vero.

### Verifica del rilascio (2026-12-03)
Fatta su una copia nuova, scompattata dallo ZIP consegnato, su un computer Linux (Node 22.23.5, Python 3.13, Playwright 1.63.0, Chromium 157): **non** su un telefono e **non** con sensori veri.
- `node tests/run-all.mjs` → 235/235 · `python3 tests/ui/run-ui.py` → 961/961 · `node tests/mutation-check.mjs` → 13/13.
- `node tools/build.mjs --check` → i 7 file ricostruiti dai sorgenti coincidono con `release/`. `node tools/verify-release.mjs` → impronte tutte corrispondenti; `sha256sum -c SHA256SUMS.txt` → tutti OK.
- `tests/ui/ui_test_v7.py`, dopo i ritocchi descritti sopra, è stato ripetuto 6 volte di seguito: sempre 119/119. I test nel browser non sono deterministici (`PROJECT_STATE.md`, §10, n. 13).

---

## Storia precedente alla 1.0 (ricostruita)

> Ricostruita dalle richieste fatte durante lo sviluppo, **in ordine di tempo**; il progetto è iniziato attorno al 2026-11-22. La numerazione delle build 1–5 è approssimativa e può non coincidere con quella
> usata allora; le build 6 e 7 sono certe (l'impostazione dei cunei a 4 era della 6; l'attuale 2 o 3 è della 7). Non esistono i file delle versioni intermedie: restano solo la V1.0 e queste note.

- **Prima versione.** Livella per camper per il Pixel 9 Pro XL: bolla, beccheggio e rollio, piano memorizzato, indicazione di quali ruote salgono sui cunei.
- **Sensori del telefono.** La prima versione non trovava i sensori: aggiunte la diagnosi («nessun dato»: file locale, anteprima, permessi), la guida per usare un indirizzo https, i due tipi di sensore del telefono
  (`devicemotion` e `deviceorientation`), l'inversione del segno.
- **Predisposizione ai sensori IMU esterni.** Ingresso unico delle misure, profili Bluetooth (Nordic UART, WitMotion) e USB, profilo personalizzato, montaggio degli assi, riconnessione automatica, diagnostica.
  Il profilo WitMotion è scritto dalla documentazione del costruttore, in vista dell'acquisto di un WT9011DCL.
- **Vista orizzontale a schermo fisso** per il monitor del camper in cast, come opzione delle impostazioni (la vista verticale resta quella di sempre).
- **Raglio di conferma** dopo 4 secondi di bolla verde costante, con il file audio dell'utente.
- **Build 5 — Icona e installazione.** Icona «Ciuchino Level» fornita dall'utente, manifest e service worker, pannello «Installa come app» che spiega perché Chrome apre la pagina invece dell'app (problema visto sulla build 4 caricata su GitHub).
- **Build 6.** Scheda «Misure» rinominata «Impostazioni», con dentro la scelta di come è rivolto il telefono; **modelli di cunei** preimpostati (Fiamma Level Up e Premium S, Thule Levelers, Milenco Quattro 3); scelta di 2, 3 o 4 cunei;
  arrotondamento sempre per eccesso.
- **Build 7 (richiesta del 2026-11-29).** Cunei a **2 o 3** (il 4 è stato tolto: non serve; le impostazioni vecchie con 4 valgono 3); con 2 cunei si correggono rollio e beccheggio insieme; **un cuneo solo** quando una sola ruota è troppo bassa e
  le altre sono alla stessa altezza; modello a sospensione cedevole; scelta del consiglio con punteggio e margine contro i gradini troppo grandi; memoria del consiglio. Questa è la V1.0.
