# Unità Pastorale Pisanova — nuovo sito (base di lavoro)

Base preparata il 16 dicembre 2026. Non è il sito pubblicato: è la struttura
da cui partire, con i contenuti già noti e quelli ancora da raccogliere
segnati esplicitamente. Sito attuale: https://unitapastoralepisanova.altervista.org

## Il problema vero

Il sito attuale è pulito, ma fermo: l'ultimo foglio "Comunità della
settimana" è il N° 953 (22–28 novembre 2026), la sezione appuntamenti dice
"Nessun appuntamento in programma" e l'ultimo avviso è del 26 novembre 2026.
La pagina Attività è vuota. Quindi la scelta tecnica conta meno di una
domanda: **chi aggiorna il sito ogni settimana, e con quanto sforzo?**
Chi aggiorna vince: la piattaforma giusta è quella che quella persona
riesce a usare senza chiedere aiuto ogni volta.

## Decisione: WordPress o statico?

Alice e gli altri due che ci lavorano hanno detto che vogliono WordPress.
È una scelta sensata, a queste condizioni:

**WordPress conviene se** chi aggiorna avvisi, orari e appuntamenti non è
tecnico. Un pannello con campi fissi (titolo, data, chiesa, testo) evita
che ogni aggiornamento rompa il layout. È anche la strada più semplice per
far pubblicare il foglio settimanale a chi già lo prepara.

**Lo statico conviene se** aggiorna sempre la stessa persona tecnica e i
contenuti cambiano poco. È più veloce, senza manutenzione, senza plugin da
aggiornare e senza rischi di sicurezza. Ma ogni avviso richiede qualcuno
che sappia modificare il codice o un file di contenuti: se quella persona
sparisce per un mese, il sito si ferma — esattamente quello che è successo.

**Raccomandazione:** WordPress, ma impostato bene fin dall'inizio:

- Tipi di contenuto separati: **Avviso** (breve, datato, scade da solo),
  **Appuntamento** (data, ora, chiesa), **Messa/orario** (giorno, ora,
  chiesa), **Attività** (chi, quando, dove, contatto). Niente pagine libere
  da impaginare a mano ogni settimana.
- Un solo modello per la home: prossime messe, avvisi recenti, prossimi
  appuntamenti si riempiono da soli dai contenuti sopra.
- Tema leggero, testo grande (almeno 16px), pulsanti grandi: il sito deve
  funzionare da telefono, la domenica mattina, anche per chi non è giovane.
- Aggiornamenti automatici attivi e un backup: WordPress senza manutenzione
  diventa un problema di sicurezza nel giro di un anno.
- Ruoli: chi pubblica avvisi non deve poter toccare tema e impostazioni.

La demo statica in `index.html` in questo repo serve a mostrare struttura e
tono prima di costruire il tema WordPress. I contenuti della demo sono
quelli già pubblici sul sito attuale, marcati "da riconfermare" dove
possono essere cambiati.

## Struttura contenuti

1. **Home** — "Tre chiese, una sola comunità". Prima schermata: prossime
   messe per ciascuna chiesa, avvisi recenti, prossimi appuntamenti.
   Niente slider automatici, foto reali delle chiese.
2. **Orari messe** — tabella unica giorno → ora → chiesa, con legenda
   (SM = San Michele degli Scalzi, SF = Sacra Famiglia, MaC = Maccatella),
   eccezioni evidenziate e data di ultimo aggiornamento. Lo stesso blocco
   va riusato in home e nel footer, così si aggiorna in un posto solo.
3. **Avvisi** — brevi, datati, con scadenza. Separati dalle notizie lunghe.
   Il foglio "Comunità della settimana" va qui o in una sua sezione, con
   archivio per numero/data.
4. **Le tre chiese**
   - San Michele degli Scalzi — Via San Michele degli Scalzi 167, Pisa;
     tel. 050 544767 (dal sito attuale, da riconfermare).
   - Maccatella — Via Maccatella 18, Pisa; oratorio Nostra Signora di
     Lourdes. Sul sito attuale non c'è un telefono: da chiedere.
   - Sacra Famiglia — Via Enrico Pistolesi 2, 56124 Pisa;
     tel. 050 598223 (dal sito attuale, da riconfermare).
   Per ciascuna: foto reale, indirizzo con link alla mappa, orari propri,
   una riga di storia (i testi storici del sito attuale sono buoni e
   specifici: si riusano).
5. **Attività** — oggi vuota. Schede semplici per gruppo/attività: chi è,
   quando si incontra, dove, chi contattare. Da raccogliere dai gruppi,
   non da inventare.
6. **Contatti** — segreteria (orari da chiedere), telefoni delle tre
   chiese, email se esiste, indirizzo. Oggi manca una sezione contatti
   chiara: è una delle prime cose da sistemare.

## Orari messe noti (da riconfermare)

Riportati dalla pagina Celebrazioni del sito attuale, letta il 16 dicembre
2026. Vanno riconfermati con la parrocchia prima di pubblicarli, perché il
sito è fermo da fine novembre:

- Domenica: 08:00 Sacra Famiglia · 09:00 Maccatella · 10:00 San Michele
  degli Scalzi · 18:30 Sacra Famiglia
- Lunedì–Venerdì: 18:00 Sacra Famiglia
- Sabato: 17:30 prefestiva San Michele degli Scalzi · 18:30 prefestiva
  Sacra Famiglia

## Da raccogliere (checklist)

Vedi `CONTENUTI.md`: foto reali, orari segreteria e confessioni, email,
telefono Maccatella, elenco attività/gruppi con referenti, chi aggiorna
ogni settimana e chi approva, dominio e hosting definitivi.

## File in questo repo

- `README.md` — questo documento: struttura e decisione.
- `index.html` — demo statica di struttura e tono (non il sito finale).
- `CONTENUTI.md` — checklist dei contenuti da raccogliere e confermare.
