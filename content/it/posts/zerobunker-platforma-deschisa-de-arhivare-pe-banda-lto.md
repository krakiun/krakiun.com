---
title: "ZeroBunker: ho creato una piattaforma aperta per l'archiviazione su nastro LTO"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

Ho creato [ZeroBunker](https://zerobunker.eu), una piattaforma open source in cui **chiunque abbia un'attrezzatura LTO può diventare fornitore di archiviazione a lungo termine**, con i prezzi che decide da solo.

## Da dove è partita

È nata da un mio bisogno. Lavoro con l'intelligenza artificiale e accumulo molti dati: set di addestramento, modelli, archivi che non apro per mesi, ma che non posso permettermi di perdere.

Lo storage in cloud si paga ogni mese, all'infinito, e tutti i dati restano presso una sola azienda. **Io volevo il contrario: pagare una volta sola e avere i dati in più posti, presso persone diverse.**

Il nastro LTO serve proprio a questo. La cartuccia si scrive una volta e resta sullo scaffale, scollegata da qualsiasi rete. Non consuma corrente e non può essere attaccata da remoto.

## Cos'è ZeroBunker

ZeroBunker non è un'azienda di storage. È un software open source (licenza AGPL-3.0) e un elenco pubblico di fornitori indipendenti.

Ogni fornitore ha la sua attrezzatura, il suo paese, i suoi prezzi e i suoi conti di pagamento. La piattaforma non possiede cartucce, non riceve soldi e non prende commissioni.

I file vengono cifrati sul tuo computer, nell'applicazione desktop, prima di partire. **Né il fornitore né la piattaforma possono leggerli.** La password della cassaforte e il codice di archiviazione restano solo da te. Se li perdi, nessuno può ricostruirli per te.

Paghi all'inizio, direttamente al fornitore: lo spazio temporaneo di caricamento e l'archiviazione. Per il periodo in cui i dati restano sul nastro non paghi nulla. Paghi di nuovo solo se ti serve il recupero.

## Chiunque abbia un'attrezzatura LTO può diventare fornitore

Se hai un'unità LTO e un posto dove tenere le cartucce offline, puoi candidarti. Ti serve anche uno spazio di storage compatibile con S3 per il caricamento temporaneo e un metodo di pagamento: un conto Stripe per la carta oppure un portafoglio Bitcoin.

**I prezzi li decidi tu.** La piattaforma non impone alcuna tariffa. I soldi arrivano direttamente sul tuo conto.

Ogni richiesta viene verificata e approvata prima di comparire nell'elenco. Dopo l'approvazione, il fornitore conferma ogni mese di avere tutte le cartucce. Chi non conferma esce dall'elenco, e gli incidenti restano nello storico pubblico del fornitore, che non può cancellarlo.

L'elenco si è appena aperto e non ha ancora fornitori approvati. Se hai l'attrezzatura, puoi essere tra i primi.

## La mia regola: i dati in tre posti

I dati che contano devono stare in tre posti, non in uno solo.

1. **Prima copia presso un fornitore ZeroBunker.**
2. **Seconda copia presso un altro fornitore ZeroBunker**, meglio se in un altro paese. L'applicazione ti permette di scegliere fino a tre fornitori e ognuno conserva una copia completa.
3. **Terza copia a casa tua.** Chiedi al fornitore di spedirti a domicilio una cartuccia LTO con il tuo archivio. Questo si concorda direttamente con lui, non tramite la piattaforma.

Se un fornitore scompare, ti resta l'altro. Se scompaiono entrambi, hai la cartuccia nell'armadio. **Così sei sicuro di non perdere i dati.**

## La piattaforma non offre alcuna garanzia

Lo dico chiaramente: **ZeroBunker non garantisce nulla.** È una piattaforma aperta per tutti. La conferma mensile è la dichiarazione del fornitore, nessuno va a contare le sue cartucce.

Quello che la piattaforma offre è trasparenza: codice che puoi leggere, cifratura fatta da te e lo storico pubblico di ogni fornitore. Per questo insisto sulle tre copie. La sicurezza nasce dal fatto che i tuoi dati si trovano in più posti, non da una promessa.

## Dove trovarla

L'applicazione è su [zerobunker.eu](https://zerobunker.eu), per macOS, Windows e Linux. Il codice è su GitHub: [l'applicazione desktop](https://github.com/ZeroBunker/ZeroBunker) e il [server](https://github.com/ZeroBunker/backend).

Se hai dati da conservare a lungo termine, dai un'occhiata al progetto. Se hai un'attrezzatura LTO, candidati e stabilisci i tuoi prezzi.
