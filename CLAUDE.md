# Giappone 2027: istruzioni per Claude Code

App web di una sola pagina (`index.html`) per condividere con i compagni di viaggio il viaggio in Giappone dal 21 marzo al 1° aprile 2027. È costruita come CHO (repo `Negativo3D/CHO`): niente framework né build, installabile sul telefono come app e pubblicata con GitHub Pages. Rispondi e scrivi commit in italiano.

## Dal 1° gennaio 2027: grafica e funzioni dal modello di Itinera

`index.html` e `sw.js` si generano dal modello dell'app di Itinera (repo privato `Negativo3D/itinera`, `app-cliente/modello.html`) con `node strumenti/famiglia.mjs <cartella di questo repo>` lanciato da quel repo: la grafica (stile Play Store, pillola in basso con Home al centro, Home in una schermata, Viaggio a schede Voli · Hotel · Info, Servizi con app utili, SOS e Farnesina, meteo e cambio) si cambia lì, non qui a mano. Lo script copia così com'è il blocco cifrato `<script id="seme">`: il codice del viaggio non serve. Restano uguali la riga nel cloud (`sha256('giappone-2027|' + codice)` nella tabella `cho_sync`) e i dati dei telefoni: le vecchie chiavi `g27-…` passano da sole a `giappone-2027-…` (`chiaviVecchie`). Paese, fuso e coordinate delle città, che i dati della famiglia non hanno, arrivano da `predefiniti` nello script. Senza agenzia l'app mostra le impostazioni complete (Chi sei, viaggiatori, invito, collegamento al cloud). `strumenti/decifra.mjs` e `costruisci.mjs` funzionano come prima sul blocco cifrato. Le sezioni qui sotto su stile e schede descrivono la versione precedente.

## Regola d'oro: i dati del viaggio sono segreti

Il repository è **pubblico**. Date, hotel, prezzi e prenotazioni stanno solo:
- nel blocco cifrato `<script id="seme">` di `index.html` (AES-GCM, chiave dal codice del viaggio);
- nel cloud Supabase, sempre cifrati.

Regole:
- **Mai** scrivere il codice del viaggio in file, commit, PR o issue. Se serve, chiedilo all'utente e usalo solo come variabile d'ambiente `CODICE`.
- **Mai** committare `privato/`: è già in `.gitignore`.
- Non scrivere dati personali del viaggio in chiaro nel codice (README, commenti, test).

## Modificare i dati del viaggio

```bash
CODICE=XXXX-XXXX-XXXX-XXXX node strumenti/decifra.mjs     # crea privato/viaggio.json
# modifica privato/viaggio.json
CODICE=XXXX-XXXX-XXXX-XXXX node strumenti/costruisci.mjs  # ricifra dentro index.html
```

`costruisci.mjs` aggiorna l'ora di modifica (`agg`) solo degli elementi cambiati. Così le modifiche fatte dagli utenti nell'app restano, tranne su quegli elementi. Un elemento tolto dal file viene segnato come eliminato anche sui telefoni.

Gli utenti modificano quasi tutto dall'app. Ricostruire il blocco cifrato serve solo per cambi strutturali o di massa.

## Modello dei dati

Raccolte: `viaggiatori`, `tappe`, `giorni` (con `voci` collegate ai `luoghi` tramite `l`), `alloggi`, `voli`, `luoghi`, `info`, più l'oggetto `viaggio`. Le sezioni Spese e Da fare sono state tolte su richiesta dell'utente: `todo`, `budget` e `spese` restano nei dati ma non si vedono.
- Ogni elemento ha `id`, `agg` (ora dell'ultima modifica), `da` (chi l'ha fatta) e, se eliminato, `del: true`. Questi nomi sono riservati: non usarli come campi dei dati (i voli usano `origine` e `destinazione`).
- I voli con scalo sono una tratta per record: `tipo` (andata, ritorno, interno) e `tratta` (1, 2, …). In Voli e hotel andata e ritorno sono una scheda con le tratte numerate sotto; ogni tratta apre il suo dettaglio con compagnia, numero e stato in tempo reale.
- Nell'unione tra telefono, cloud e blocco cifrato vince, elemento per elemento, la modifica più recente (funzione `unisci`).

## Sincronizzazione

Usa Supabase via REST, di default sulla stessa tabella di CHO (`cho_sync`: `codice`, `dati`, `aggiornato`).
- La riga si identifica con `sha256('giappone-2027|' + codice)`.
- La sincronizzazione parte all'apertura, 1,5 secondi dopo ogni modifica e ogni minuto.
- Il link d'invito porta codice, URL e chiave anon nel frammento `#`, che non viene mai inviato al server.

## Come lavorare

- Ogni modifica in un branch `claude/...` con una PR verso `main`, come in CHO.
- Quando cambia l'app, aumenta `VERSIONE` in `index.html` e il nome di `CACHE` in `sw.js`. L'app legge `VERSIONE` dalla pagina pubblicata (`controllaVersione`, all'apertura, al ritorno in primo piano e ogni 10 minuti) e, se è diversa, mostra l'avviso "È disponibile la versione…" con il pulsante Aggiorna; la versione in uso è scritta in fondo alla Home e nelle Impostazioni. Il service worker chiede sempre al server con `cache:'no-cache'`, perché GitHub Pages tiene le pagine in cache 10 minuti.
- Provala su un telefono simulato (Playwright, viewport iPhone) servendo la cartella con `python3 -m http.server`.
- Per la sincronizzazione, intercetta le chiamate a Supabase con un finto server in memoria, come in `strumenti/prova.mjs`.

## Spirito dell'app

L'app è un **compagno di viaggio pratico**: dice dove andare oggi, apre la mappa, ricorda l'hotel della notte. Non deve essere assillante: niente scadenze in evidenza, contatori, avvisi rossi, promemoria o liste di cose da fare. Le schede sono tre: **Home** (conto alla rovescia, orologi Italia e Giappone come due display digitali affiancati, giorno per giorno), **Map** (nel codice la scheda si chiama ancora `luoghi`) e **Voli e hotel**. Le sezioni Spese e Da fare sono state tolte apposta. Prima di aggiungere qualcosa chiediti: serve davvero mentre si è in giro?

## Stile grafico

Lo stile è **Odoo** (palette e font delle app O&M dell'utente), in versione **grande, ariosa e sempre chiara**. L'utente ha bocciato la versione densa e piccola, quindi va mantenuto così in ogni modifica:
- **solo tema chiaro**: niente modalità scura, anche se il telefono è impostato in scuro;
- fondo `#eef4f9`, superfici bianche, bordi `#e4ebf3`, accento teal `#0f8f9a`;
- titoli in **Archivo**, testo in **IBM Plex Sans** a 17px; niente etichette minuscole o in monospazio;
- **poche informazioni per schermata**: gli elenchi mostrano icona, nome, una riga di contesto e al massimo un'azione; i dettagli stanno in una scheda che si apre al tocco (`foglioDettaglio`, `foglioGiornoVista`);
- barra delle schede in basso compatta (icona e nome affiancati, alta 48px); pulsanti alti almeno 46–48px, icone a linea SVG (oggetto `ICO`) in riquadri colorati con `color-mix`, niente emoji nell'interfaccia.

La scheda **Map** (nel codice `luoghi`) è tutta mappa: Leaflet (in `vendor/leaflet`, sfondo chiaro Esri Light Gray con nomi in inglese, ripiego su Esri World Street Map e poi OpenStreetMap; CARTO ora chiede una chiave) a schermo pieno in `#mappa-box`, fuori da `#app` per non ricaricarla a ogni tocco. La barra in alto (`.topbar.sopra-mappa`) e i filtri per città galleggiano sopra la mappa.
- L'elenco **I nostri luoghi** è un pannello in basso (`.cassetto`): chiuso mostra titolo, conteggio e filtri per tipo; trascinato in su (o toccando la maniglia) si apre fino a metà schermo. Contiene gli hotel scelti o prenotati e i luoghi; i filtri per città e per tipo (Tutti, Hotel e le categorie) valgono sia per l'elenco sia per la mappa.
- I luoghi principali di ogni città sono precaricati con la posizione (circa 40, nel blocco cifrato); gli utenti ne aggiungono altri: "+" sulla mappa o "Aggiungi", poi si tocca il punto sulla mappa (campi nascosti `lat`/`lon`). Dalla scheda di dettaglio si modificano e si spostano ("Sposta sulla mappa"). I quartieri sono stati tolti perché facevano confusione.
- Categorie (`CAT`): Da vedere, Ristorante, Caffè e dolci, Parchi e natura, Shopping, Altro; ognuna ha la sua icona, usata sia nell'elenco sia sulla mappa.
- Sulla mappa ci sono solo gli hotel scelti o prenotati (colore della città, etichetta verde se prenotato) e i luoghi. I badge si adattano allo zoom: sotto 10 uno per città, sotto 14 compatti, poi col nome. Toccando un badge o una riga dell'elenco si apre la scheda di dettaglio.
- Negli hotel non si mostrano i prezzi; nell'elenco Voli e hotel toccando l'hotel si apre il suo sito. Si vedono solo gli hotel scelti o prenotati (`hotelScelti`): le alternative restano nei dati con stato `proposta` ma non compaiono. Lo stato non si cambia dall’app: si aggiorna nel blocco cifrato su richiesta dell’utente (Osaka, Kyoto e Hakone sono prenotati).

Il programma giorno per giorno è volutamente vuoto, tranne i giorni di trasferimento (arrivo, Osaka→Kyoto, Kyoto→Hakone, Hakone→Tokyo, partenza) con treni e orari indicativi.

**Animazione d'apertura** (`#alba`, circa 3,3 secondi, si salta con un tocco, disattivata con Riduci movimento): è la scena dell'icona che prende vita. Il cielo passa dalla notte al tramonto, il sole sorge dietro il Fuji, il ramo di ciliegio ondeggia, cadono i petali e compare il titolo. La scena si adatta tagliando la parte alta, quindi il ramo sta in un SVG a parte agganciato in alto a sinistra. La precedente animazione con la samurai è stata bocciata: non usare personaggi né spezzoni di film.

L'icona dell'app è originale, in stile anime: il sorgente è `strumenti/icona.svg` e i PNG si rigenerano da lì.
