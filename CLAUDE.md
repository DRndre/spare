# Spare (ex "Conti del mese") — note per Claude

App web personale di Andrea per gestire le spese mensili. Pensata per lui, ma multi-utente:
un amico può crearsi un account e avere il suo piano, separato.
Online su **https://drndre.github.io/spare/** (repository `DRndre/spare`, GitHub Pages, branch `main`, cartella root).
Il vecchio indirizzo `https://drndre.github.io/gestione-spese/` è il repository `DRndre/gestione-spese`, che contiene
solo una pagina che reindirizza qui (e toglie il vecchio service worker): non metterci altro.
Su Supabase *Site URL* e *Redirect URLs* devono contenere `https://drndre.github.io/spare/`.

## Come lavorare con Andrea
- Rispondi in **italiano**, con parole semplici (non è un utente da gergo tecnico), e vai dritto al punto.
- Per modifiche non banali: prima spiega cosa faresti e fai le domande che servono, poi procedi.
- Quando serve cambiare il database, dai la **query SQL completa e pronta da incollare** in Supabase
  (SQL Editor → New query → Run) e aggiorna anche `supabase/schema.sql`.
- Dopo ogni push **controlla che GitHub Pages abbia pubblicato**: una volta la pubblicazione è rimasta
  bloccata "queued". Comando: `gh api repos/DRndre/spare/actions/runs --jq '.workflow_runs[0] | "\(.head_sha[0:7]) \(.status) \(.conclusion)"'`.
  Se resta bloccata, un commit vuoto la fa ripartire.
- Ricordagli di ricaricare con Ctrl + Maiusc + R per vedere le modifiche.

## Tecnologia
- HTML, CSS e JavaScript semplici (moduli ES), **nessuna build**, niente framework. Scelta voluta.
- Dati su **Supabase** (Postgres + login email/password) tramite `@supabase/supabase-js` **inclusa nell'app**:
  `js/vendor/supabase.js` (2.117.3, un file unico fatto con esbuild; istruzioni per aggiornarla in `js/vendor/LEGGIMI.txt`).
  L'unico sito esterno che l'app contatta è Supabase.
- `js/config.js` contiene URL del progetto e chiave **publishable/anon**: può stare nel codice pubblico.
  **Mai** la chiave `service_role`. Il repository è **pubblico**: niente dati personali né backup
  (`.gitignore` esclude `*backup*.json`).
- Ogni tabella ha `user_id` e Row Level Security "solo i miei dati": ognuno vede solo le sue righe.
- `sw.js` (service worker) tiene i file per l'offline, prima la rete con `cache: "no-cache"`.
  **Aumenta `VERSION` in `sw.js` a ogni modifica dei file dell'app.**

## File
- `js/calc.js` — calcoli puri, senza DOM né database: mesi, resto in tasca, 13ª/14ª, simulazione deposito.
- `js/store.js` — lettura/scrittura su Supabase (salvataggio con attesa di 700 ms e nuovo tentativo), backup.
- `js/app.js` — interfaccia: login, schede **Mesi / Deposito / Modello** (nella barra la scheda si chiama solo "Deposito").
- `css/style.css` — "stile iPhone": colori di sistema Apple come variabili, tema chiaro e scuro, carattere **Inter**
  ovunque, file in `fonts/inter.woff2` (niente Google Fonts). Blu `--accent` per tutta l'app,
  arancio `--ing` solo per tredicesima/quattordicesima.
- **Scheda Mesi** (ordine): anni + mesi (pulsanti con solo il nome; pallino e testo rossi solo nei mesi in negativo, anche in tabella), nome del mese ("Segue il Modello" / "personalizzato · Torna al Modello"),
  sezioni con titolo piccolo grigio e totale a destra (`secHead`): *Resto in tasca*, *Entrate* (Stipendio, Buoni pasto
  (numero, dal Modello; solo se il valore del buono > 0), 13ª/14ª; sotto, riquadro **Entrate extra** "solo questo mese": elenco
  come le spese, raggruppato per **tipo** (Lavoretto, Regalo, Vincita, Rimborso, Vendita, Altro + tipi dell'utente), modulo "Nuova entrata
  extra" con i tipi a scelta e "Nuovo tipo"; `entrateEditor`, `mesi.entrate` jsonb, `piani.cat_entrate`, query 14, `haEntrate()`;
  senza colonna resta la vecchia cifra unica), *Risparmio* (deposito/messo da parte, Prelievo "Ripresi dal deposito"), *Spese* (in cima, con almeno 2 spese, selettore **Per categoria | Per data** (nel Modello
  "Per inserimento"): a gruppi (nei mesi, dentro ogni categoria le più recenti in alto e le senza data in fondo) oppure elenco unico, le più recenti in alto e le senza data in fondo, con l'icona della categoria davanti al nome.
  **Data delle spese** (solo nei mesi, `v.d` "AAAA-MM-GG" in `voci`, nessuna colonna; `fixVoci` la conserva): nel modulo "Nuova spesa" c'è il campo
  **Data** (calendario, di base oggi o il primo del mese se non è il mese in corso, `dataPerMese`; si può scegliere qualsiasi giorno dal mese di partenza in poi, anche lontano nel futuro: se il giorno è in un altro mese la spesa va in quel mese e l'app apre quel mese; `months()` arriva almeno fino all'ultimo mese con dati); l'etichetta di una spesa già messa resta limitata al suo mese; etichetta "12 nov" sotto il nome che apre il calendario (`tagData`);
  in "Per data" le spese senza data hanno "Aggiungi la data". Le spese del Modello non hanno data; "Copia dal mese prima" non copia le date; scelta per dispositivo
  in `localStorage` "spare-ordine-spese", vale anche nel Modello; modulo aperto con "+ Aggiungi una spesa"), *Il tuo anno*: Entrate / Spese / Al deposito dell'anno, barra colorata
  delle entrate dell'anno (come quella del resto in tasca), elenco delle 5 categorie più pesanti ("+ Mostra di più" / "− Mostra di meno"),
  poi blocchi separati: *Al deposito* (verde) e riquadro grigio senza titolo (niente "Rimasto in tasca" né "Spese mese per mese") con due coppie Mese migliore / Mese peggiore:
  sopra titoletto **Entrate** (migliore = entrato di più, soldi nuovi senza "Dal mese prima" né buoni, con etichetta 13ª/14ª; "entrati a <mese>"),
  sotto **Spese** (migliore = speso meno, tutte le spese anche con i buoni; "spesi a <mese>"); frecce verde su / arancio giù;
  aprono il mese; a pari merito "entrati a giugno e dicembre" (2 mesi) o "entrati in 10 mesi" e si apre il primo; se tutti uguali una riga sola) (niente spesa media né "In tasca a fine <mese>": tolte da Andrea). Niente percentuali in più. Nei riepiloghi dell'anno (Mesi e Deposito) **cifre con i centesimi** (`eur0` ora = `eur`; prima arrotondate, Andrea ha cambiato idea).
  "Vedi la tabella completa" apre la tabella, letta come un conto (`righeAnno`): Mese | Dal mese prima (solo con il riporto) | + Stipendio |
  + 13ª/14ª | + Entrate extra | = Entrate | − Uscite (solo spese pagate con i soldi) | − Messo da parte (`toDep`) | = Resto. Nel totale
  "Dal mese prima" = cifra di inizio anno e "Resto" = fine anno (non sommati, se no gli stessi soldi contano più volte).
  "Scarica in Excel" (`js/xlsx.js`: piccolo generatore .xlsx senza librerie, zip senza compressione) scarica "Spare <anno>.xlsx". Testi corti: "Stipendio" (mai "netto").
- **Scheda Deposito** (ordine): *Sul conto* (numero grande = saldo stimato **di oggi**, sotto "Previsto a dicembre <anno in corso>"
  (a dicembre: dicembre dell'anno dopo; `mesePrevisto()`), con il dettaglio versati + interessi − bollo fino a quel mese), *Obiettivo* ("+ Imposta un obiettivo", poi stato + "Modifica"),
  *Tasso nel tempo* (periodi, "+ Aggiungi un cambio di tasso"), *Impostazioni del conto* (saldo di partenza, tasse, bollo),
  *Il tuo anno* (anni, Versato / Interessi netti, grafico a barre verdi del saldo mese per mese, "Vedi la tabella completa").
  Senza deposito (*Risparmi*) stessa struttura: *Messo da parte*, *Obiettivo*, *Impostazioni*, *Il tuo anno* (Messo da parte / Prelievi).
- **Scheda Modello** (ordine; il Modello serve solo a impostare le regole fisse, quindi **niente riquadro "Ti restano"**):
  titolo "Il mese tipo" (a destra quanti mesi personalizzati), riga "I tuoi conti partono da" (sotto le frasi, prima di Entrate), frase "Qui imposti le regole fisse: le entrate, le spese e il
  risparmio che si ripetono ogni mese.", sotto in grigio "I mesi che non hai personalizzato seguono il Modello…", *Entrate* (Stipendio e Buoni pasto affiancati;
  Buoni pasto in un solo riquadro "20 × 6,50 €" con `buoniField`, con un piccolo interruttore accanto al titolo (`piani.buoni_on`,
  query 13): spento il riquadro resta ma grigio, cifre tenute, nei mesi i buoni spariscono (`valBuono()` in calc.js = 0);
  nella guida interruttore "Ricevo i buoni pasto" nel primo passaggio; niente più "Entrate extra" nel Modello), *Mensilità* (pulsanti 12/13/14, riquadri arancio 13ª/14ª con il mese, interruttore "13ª e 14ª al deposito"),
  *Risparmio* (riga a tutta larghezza + interruttore "Uso un conto deposito"), *Spese*, *Altre impostazioni* (solo
  interruttore "Avviso resto basso": spento = soglia 0; acceso chiede "Avvisami sotto", cifra obbligatoria, messaggio rosso;
  spegnendolo la cifra si cancella).
- Regole di design: scelte sì/no = **interruttore** stile iPhone (`switchRow`, classe `.sw`), anche nella configurazione guidata;
  scelte da un elenco = spunta. Un campo da solo = riga a tutta larghezza (`moneyField` con `cls: "riga"`).
  Moduli per aggiungere (spesa, tasso) = riquadro grigio arrotondato dentro la scheda, con titolo ("Nuova spesa", "Nuovo tasso"),
  pulsanti Annulla / Aggiungi, campi obbligatori con messaggio rosso; Esc chiude. Obiettivo: Annulla, "Elimina obiettivo".
- **Animazioni** (`js/anim.js`, sobrie stile iPhone, nulla con "Riduci movimento", mai mentre scrivi): pillola che scivola
  in schede / 12-13-14 / tema; contenuto che entra cambiando scheda o mese; numeri con `data-k`/`data-n`/`data-f` che contano
  (da 0 quando entri in una scheda, dal valore prima quando cambi mese o modifichi); barre che si riempiono, barre del Deposito
  che crescono, barra dell'obiettivo; moduli Nuova spesa / Nuovo tasso / Obiettivo che scendono e risalgono (focus con
  `preventScroll`, se no il titolo resta nascosto); riga appena aggiunta (spesa, tasso, categoria) con lampo azzurro.
  Per far provare modifiche delicate dal telefono: copia dell'app in `anteprima/` su main (senza service worker), poi toglierla.
- **Sicurezza** (`js/sicurezza.js`, menu ☰ → Sicurezza): ultimo accesso (`last_sign_in_at`), verifica in due passaggi
  **facoltativa** con app di autenticazione (TOTP di Supabase, gratis; niente SMS), più app collegabili ("+ Aggiungi un'altra
  app", consigliato come riserva perché Supabase non dà codici di riserva), "Rimuovi", "Esci da tutti i dispositivi"
  (`signOut({scope:"global"})`). All'accesso `start()` chiede il codice se `nextLevel` è aal2. Nel database la policy
  restrittiva "codice se attivo" (query 8) pretende aal2 solo da chi ha la verifica. Se un utente perde tutte le app:
  Supabase → Authentication → Users → utente → togliere il fattore. Il proprietario del progetto vede i dati di tutti
  in Table Editor (le RLS valgono tra utenti, non per lui): Andrea lo sa.
- **Spese a tempo / a rate** (solo nel Modello): voce con `da: "AAAA-MM"` e `rate: n` facoltativi (in `voci` jsonb, nessuna
  colonna nuova; `fixVoci` li conserva). `attivaNel(v, id)` / `fineSpesa(v)` in calc.js: `monthData` conta solo le spese
  attive nel mese. Nel modulo "Nuova spesa" del Modello interruttore "Solo per un periodo" → Dal mese + Numero di rate
  (obbligatorio, "Ultima rata: …"); se il periodo tocca mesi personalizzati chiede "Solo nel Modello" / "Anche in quei mesi".
  Ogni riga del Modello ha l'icona calendario per impostare/cambiare/togliere il periodo; etichetta azzurra
  "nov 2026 → ott 2027 · ancora N rate", grigia e riga sbiadita se finita o non iniziata. "Ti restano" e il totale
  Spese del Modello contano le spese attive nel mese di oggi (`meseRif()`), con "a <mese>" se ci sono spese a tempo.
- **Buoni pasto (di lato)**: `piani.buoni_num`/`buoni_valore` ("20 × 6,50 €"), `mesi.buoni_num` (null = come il Modello).
  **Non** entrano nel resto in tasca: sotto il resto c'è la riga "Buoni pasto: X disponibili · usati Y · avanzano Z" (nel
  Modello "+ X in buoni pasto · ne usi Y"). Le spese di **Spesa** e **Svago e uscite** (`CAT_BUONI` in calc.js) e delle categorie dell'utente con l'interruttore
  "Si può pagare con i buoni pasto" (menu ☰ → Categorie → modifica; `b: true` in `piani.categorie`, nessuna colonna; `catBuoni(piano)`;
  esempio di Andrea: "Bar e distributori" per il distributore Foorban al lavoro) hanno il chip
  "Paga con i buoni" / "Pagata con i buoni" (`v.buoni = true` in `voci`, nessuna colonna; anche interruttore nel modulo Nuova
  spesa, visibile solo per quelle categorie): escono dai buoni e **non toccano mai il resto**. I buoni non usati si accumulano
  (`buoniAvanzati` in monthData, da 0 dal primo mese); se "avanzano" va sotto zero il numero è rosso, senza frasi né blocchi
  (scelta di Andrea: segna con i buoni solo ciò che paga davvero con Edenred). Riepilogo dell'anno: Entrate = solo soldi,
  Spese "più X con i buoni", riga "Buoni pasto · Ricevuti · usati · avanzano". Le entrate extra sono solo nei mesi.
  Nei mesi le spese a rate: "Rata 3 di 6 · fino a apr 2027".
  Provate e tolte prima (non riproporre): voce automatica "Spesa (buoni pasto)"; borsellino con icona biglietto su tutte le
  spese; frase "mancavano X €, pagati di tasca".
- **Modello spento** (`piani.usa_modello`, query 13; interruttore "Usa il Modello" sotto "I tuoi conti partono da"): tutto il
  Modello (Entrate, Mensilità, Risparmio, Spese) resta visibile ma grigio e bloccato (`.mod-corpo.spento`, `inert`), cifre tenute;
  restano attivi mese di partenza, "Uso un conto deposito" (subito sotto "Usa il Modello") e *Altre impostazioni*. `modelloOn()` in calc.js:
  mesi non personalizzati vuoti, niente 13ª/14ª automatica (`extraInfo` null: si scrivono come entrate extra).
  **I buoni pasto restano attivi anche con il Modello spento** (scelta di Andrea): il riquadro "Buoni pasto" esce dal corpo grigio e
  sta sotto "Uso un conto deposito"; `valBuono()` non guarda più `usa_modello`, ogni mese riceve i buoni del riquadro.
  Scelta di Andrea: "tutto spento tranne le impostazioni". Gli interruttori compaiono solo se la colonna esiste (`haModello()`).
- **Ogni mese a mano**: in Mesi il link
  **"Copia dal mese prima"** (entrate, risparmio, prelievo e spese; non la 13ª/14ª; se il mese è già personalizzato chiede
  conferma; non c'è nel primo mese); nella configurazione guidata, solo al primo accesso, interruttore
  "Preferisco inserire ogni mese a mano" (salta le spese fisse, **spegne il Modello** senza cancellare niente; finire la guida
  normalmente lo riaccende); con il Modello vuoto o spento (`modelloVuoto()`)
  i mesi dicono "Da compilare" e il Deposito "Stima solo sui mesi che hai compilato".
- **Dal mese prima** (resto che passa al mese dopo, `piani.riporto` acceso di base + `piani.residui` jsonb `{"AAAA-MM": euro}`,
  query 12; UI solo se la colonna esiste, `haRiporto()`): `dalMesePrima` in calc.js parte da 0 (o dalla cifra scritta) nel
  primo mese e porta avanti il resto, anche negativo. Le cifre a mano **non** personalizzano il mese (stanno nel piano).
  In Mesi primo campo di *Entrate* "Dal mese prima" (accetta il meno; hint "Automatico: resto di <mese>" / "Cifra vera,
  scritta da te · Torna all'automatico"; primo mese "scrivi quanto hai sul conto"); il totale Entrate lo comprende.
  `calcMonth`: `resto` = con il riporto (numero grande, pallini rossi), `restoMese` = solo il mese (riepilogo e tabella
  dell'anno, mese migliore/peggiore), più riga "In tasca a fine <mese>". Interruttore "Porta il resto al mese dopo" in
  *Altre impostazioni* del Modello. Spiegato in Come funziona.
- **In sospeso (Andrea ha detto di aspettare):** regole più severe per la password.
  Domanda aperta (Andrea non ha ancora risposto): aggiungere una coppia **"Da parte"** (mese migliore / peggiore per i soldi
  messi da parte) nel riepilogo dell'anno, sotto Entrate e Spese?
  **Dashboard / Riepilogo** (Andrea deve capire bene come farla): bozza nel branch **`anteprima-riepilogo-2`** (= main del 30/10/2026 +
  riepilogo; il vecchio `anteprima-riepilogo` è superato), **online in `anteprima/`** (copia con `git archive anteprima-riepilogo-2
  index.html css js fonts icons`, senza manifest né service worker, noindex, bollino arancio). Composizione: deposito/risparmi,
  "In tasca" (resto con il riporto, se acceso), "Buoni pasto" (quelli che avanzano), investimenti; i primi tre senza guadagno. Scheda "Riepilogo" prima: Quello che hai (deposito + altri
  investimenti, conto corrente escluso), Altri investimenti scritti a mano (nell'anteprima in localStorage; nell'app vera
  servirebbe una colonna jsonb), mese di oggi, anno in breve con top 3 categorie e grafico del resto, rate in corso, obiettivo.
  Decisioni di Andrea (d'accordo): dati veri da aggiornare ogni tanto, non solo previsioni; per ogni investimento **quanto
  versato + quanto vale oggi + data di aggiornamento**; il conto corrente passa dal residuo del mese (farlo prima);
  provarla sul telefono prima di decidere (il residuo del mese ora c'è: "Dal mese prima"). **Già predisposto:** colonna `piani.investimenti` jsonb (query 9) e in store.js
  `fixInvestimenti` / `state.piano.investimenti` `[{id, nome, tipo: "investimento"|"conto", versato, valore, aggiornato}]`,
  salvata solo se la colonna esiste (`colInvestimenti`), compresa nel backup, con `storico: [{data, versato, valore}]`
  (un punto a ogni aggiornamento, per il grafico nel tempo). Nessuna schermata ancora.
  **Stile voluto: come Moneyfarm** — valore totale grande, versato totale, guadagno in € e %, grafico nel tempo
  "valore" contro "versato" (deposito dalla simulazione mese per mese, investimenti dallo storico), scelta del periodo
  (1 anno / tutto), composizione per prodotto in € e %. Rendimenti TW/MW e confronti con altri fondi: no.
- Tipi di entrata: `ENT_BASE`, `tipiEntrata()`, `tipoInfo()` in categorie.js; menu ☰ → Categorie ha in alto "Spese / Entrate extra"
  (categorie-ui.js con `tipo`). `mesi.entrate_extra` resta come somma dell'elenco (calc e store la tengono allineata).
  Riepilogo dell'anno: blocco "Entrate extra" per tipo sotto le categorie di spesa. "Dal mese prima": nessuna scritta sotto,
  solo "Torna all'automatico" se l'hai corretta (non nel primo mese).
- `js/categorie.js` — 17 categorie di base (Casa, Auto e trasporti, Abbonamenti, Cura personale, Spesa, Salute,
  Svago e uscite, Animali, Viaggi, Rate e prestiti, Regali, Figli, Sport, Abbigliamento, Formazione, Tasse, Altro)
  con colore e icona (set Lucide, licenza ISC, icone incluse nel file), più quelle dell'utente. Una categoria
  sconosciuta o eliminata conta come "Altro". `js/categorie-ui.js`: menu ☰ → Categorie (crea, modifica, elimina:
  le spese di una categoria eliminata passano in Altro); "Nuova categoria" anche da "+ Aggiungi una spesa".
- `js/guida.js` — **Configurazione guidata** in 4 passaggi (entrate, mensilità, spese fisse con esempi da spuntare,
  risparmi/deposito; niente riepilogo: "Fine" porta nella scheda Mesi sul mese di oggi; tolto su richiesta di Andrea): parte al primo accesso ("Inizia la configurazione") e si riapre dal menu ☰
  senza cancellare le spese già presenti. Si può saltare ("Salta" nel primo passaggio o "Salta, configuro da solo"
  nel benvenuto): si va al Modello vuoto. Contiene anche la pagina **Come funziona** (menu ☰).
- Tema: menu ☰ → Automatico / Chiaro / Scuro, salvato **per dispositivo** in `localStorage` ("spare-tema"),
  applicato con `data-theme` sull'html (script in testa a `index.html`, così non lampeggia).
- `js/logo.js` + `icons/logo.svg` — logo "spare": scritta in **Fraunces 800** trasformata in disegno (niente
  carattere da caricare) con sotto la barra colorata delle spese. Usato in alto nella pagina e nell'accesso.
- `icons/` — icone dell'app (scritta Fraunces + barra), `favicon.svg`/`favicon-32.png` ("s" + barra).
  In `icons/alternativa-inter/` c'è la prima versione dell'icona con la scritta in Inter, tenuta come alternativa.
- Titolo della scheda del browser: "Spare | Mesi", "Spare | Deposito" (o "Risparmi"), "Spare | Modello" dentro l'app;
  slogan **"Spare | Quanto ti resta?"** per accesso, benvenuto e anteprima del link (tag og: in `index.html`,
  immagine `icons/anteprima.png` 1200×630).
- **Schermo nero all'avvio**: in `index.html` uno script controlla dopo 12 secondi se accesso e app sono ancora nascosti (Supabase che non risponde, progetto in pausa, errore JS) e mostra "Non riesco ad aprire Spare" con il dettaglio dell'errore e "Riprova". Successo a dicembre 2026: progetto Supabase gratuito messo in pausa.
- `supabase/schema.sql` — schema completo, rieseguibile (contiene anche gli `alter table` successivi).

## Modello dei dati
- **piani** (una riga per utente, il "Modello" = mese tipo): stipendio, entrate_extra, risparmio,
  soglia (0 = nessun avviso), mensilita (12/13/14), tredicesima, quattordicesima, mese_13, mese_14 (1-12),
  extra_al_deposito, usa_deposito, mese_inizio, mese_fine, senza_fine, voci (jsonb `[{id, nome, importo, cat}]`),
  categorie (jsonb `[{k, n, c, i}]`: categorie create dall'utente; chiave `c…`, colore esadecimale, nome icona),
  investimenti (jsonb, vedi Riepilogo in sospeso).
- **depositi** (una riga per utente): saldo_iniziale, obiettivo (0 = nessuno), obiettivo_nome, tasse (26), bollo (0,2), periodi
  (jsonb `[{id, da: "AAAA-MM", tasso, nome}]`: ogni tasso vale dal suo mese fino al successivo).
  Le colonne `tasso_promo`, `tasso_base`, `inizio_promo`, `mesi_promo` sono della prima versione e non si usano più.
- **mesi** (solo i mesi personalizzati; gli altri seguono il Modello): stipendio, entrate_extra (solo del mese; null = 0), buoni_num (null = come il Modello),
  risparmio, prelievo, extra (null = importo di 13ª/14ª dal Modello), extra_dep (quanta 13ª/14ª al deposito; null = come il Modello), voci.

## Regole di calcolo
- Resto in tasca = stipendio + entrate extra + 13ª/14ª − spese (tranne quelle "pagate con i buoni") − risparmio − 13ª/14ª (se vanno nel deposito).
  Buoni che avanzano = buoni avanzati dai mesi prima + buoni del mese − spese pagate con i buoni.
- "Senza fine": i mesi arrivano fino a dicembre dell'anno dopo quello di oggi.
- Deposito: versamenti a inizio mese; interesse mensile = saldo × tasso ÷ 12, meno il 26% di tasse,
  meno il bollo annuo ÷ 12. È una stima.
- Con `usa_deposito` spento la scheda "Deposito" diventa "Risparmi": stessi conti senza interessi
  (parte da `depositi.saldo_iniziale`, "Già da parte all'inizio"), con tabella mese per mese.
- Obiettivo (in Deposito e in Risparmi): barra di avanzamento sul saldo di oggi e mese in cui si raggiunge,
  proseguendo oltre la fine del periodo con il Modello (al massimo 50 anni).
- Chi parte da zero: inizio = mese corrente, senza fine, 13 mensilità, deposito spento.
- **Niente "Dal mese / Fino a" nel Modello**: i conti sono sempre senza fine (`pianoFromRow` e la guida forzano `senza_fine = true`).
  Il mese di partenza si sceglie nel benvenuto (primo accesso: "I tuoi conti partono da", di base il mese in cui ti registri,
  da gennaio di 2 anni fa fino al mese prossimo, `mesiPartenza()`, uguale anche nel Modello) e si vede/cambia **in cima al Modello** (riga "I tuoi conti partono da"). Non è nella configurazione guidata (scelta di Andrea).
- **13ª/14ª in parte al deposito** (solo nei Mesi): nel mese della 13ª/14ª, sotto Risparmio, riquadro "14ª al deposito" con tre
  pulsanti **Tutta / Una parte / Niente** (`sceltaExtraDep`; di base quello del Modello; "Una parte" apre "Quanta?", di base la metà).
  `mesi.extra_dep`: null = come il Modello (tutta se "13ª e 14ª al deposito" è acceso, se no niente), 0 = niente, cifra = una parte
  (al massimo tutta). Prima era una cifra libera: lo 0 confondeva (non tornava al Modello).
  Il Modello resta tutto sì / tutto no. Il campo compare solo se la colonna esiste (`haExtraDep()`, query 11).

## Modifiche al database già eseguite su Supabase (in ordine)
1. Schema iniziale (`piani`, `depositi`, `mesi`, RLS).
2. `depositi.periodi` + conversione dei vecchi campi promo in periodi.
3. `piani.mensilita`, `mese_13`, `mese_14`, `senza_fine`.
4. `piani.entrate_extra`, `mesi.entrate_extra`.
5. `piani.usa_deposito`.
6. `depositi.obiettivo`, `depositi.obiettivo_nome`.
7. `piani.categorie`; spostate "Fondo conigli" → animali e "Klarna Multa" → rate (Modello e mesi).
8. Funzione `public.ha_verifica()` (security definer: `auth.mfa_factors` non è leggibile dagli utenti) e policy restrittiva
   "codice se attivo" su `piani`, `depositi`, `mesi`. (Un primo tentativo che leggeva direttamente `auth.mfa_factors` aveva bloccato l'app.)
9. `piani.investimenti` jsonb (predisposizione per il Riepilogo).
10. Buoni pasto: `piani.buoni_num`, `piani.buoni_valore`, `mesi.buoni_num`; entrate extra del Modello spostate nei buoni.
11. `mesi.extra_dep` (13ª/14ª in parte al deposito). **Da eseguire** (finché manca, il campo non compare).
12. `piani.riporto`, `piani.residui` (Dal mese prima). **Da eseguire** (finché manca, la funzione non compare).
13. `piani.buoni_on`, `piani.usa_modello` (interruttori di buoni pasto e Modello). **Da eseguire**.
14. `mesi.entrate` jsonb, `piani.cat_entrate` jsonb (entrate extra con il tipo; vecchie cifre → "Altro"). **Da eseguire**.

## Come provare le modifiche
- `node --check js/app.js` e test dei calcoli importando `js/calc.js` da uno script `.mjs`.
- Per vedere le schermate senza Supabase: servire la cartella con `python3 -m http.server`, aprire con
  Playwright e intercettare `js/vendor/supabase.js` con un modulo finto che restituisce dati di prova
  (`createClient` con `from().select().eq().maybeSingle()`, `upsert`, `auth.getSession`).
