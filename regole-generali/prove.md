<!-- copia delle regole generali del proprietario, scritta dal pannello SANDY: non modificarla qui (si cambia dal pannello, pagina «Regole») -->
# Prove e verifiche (regole di dettaglio)

Fanno parte delle regole generali del proprietario (CLAUDE.md generale, sezione «Regole di dettaglio») e valgono quanto quelle.

## Prove e verifiche

- Le foto di prova si fanno sempre alle misure del telefono: 360×640, 390×844, 430×932 e 768×1024 (e in
  orizzontale se l'app si usa così), controllando che niente si sovrapponga o esca dallo schermo.
- Quando si può, prova i tocchi su un telefono vero (il Samsung collegato al PC) e usa la parte cambiata fino in
  fondo col dito; non basta farla finire dal codice. Se il telefono non è collegato, dillo invece di provare
  solo sul PC.
- Coda del telefono (decisione del 16/12/2026, vale per tutti i progetti): ogni prova automatica sul telefono
  passa da `C:\Progetti\coda\telefono.mjs`, mai lanciata da sola. Dalla cartella del progetto: `segna --cosa="…"
  -- <comando>` mette la prova nella lista del progetto, `prova` la fa girare (dentro la coda comune, gruppo
  `telefono`), `lista` dice cosa manca, `togli --id=N --perche="…"` solo se non serve più, `stato` dice se il
  telefono è pronto. Regole fisse: un lavoro alla volta; un progetto alla volta (prima finiscono le prove del
  progetto che ha usato il telefono per ultimo); senza telefono o senza permesso le prove aspettano e il pannello
  SANDY mostra «Serve il telefono» coi passi; prima e dopo ogni prova si chiudono solo le schede aperte dalla prova
  e i collegamenti del PC (app, foto e dati del proprietario non si toccano); 20 minuti al massimo. Una prova resta
  «da provare» finché non passa sul telefono: prima di dire che un lavoro è finito, `lista` non deve avere prove
  di quel lavoro ancora da fare.
- Due file separate (decisione del 17/12/2026): i lavori del PC e le prove sul telefono hanno ognuno la sua fila. Un
  lavoro del PC e una prova sul telefono di progetti diversi girano insieme, a piena potenza, senza aspettarsi e senza
  togliersi memoria. Se sono dello stesso progetto valgono l'ordine di arrivo e la RAM, come prima. Sul telefono resta
  una prova alla volta.
- Le prove usano copie o dati finti, mai i dati veri del proprietario né i server veri (classifiche, account).
- Gli script e le prove che fai per controllare vanno eliminati dopo: non devono restare nel progetto.
- Dove c'è, lancia il controllo automatico del progetto (prova e fotografa le schermate) dopo ogni modifica e
  prima di pubblicare; ogni schermata nuova va aggiunta.
