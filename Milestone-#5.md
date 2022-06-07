# Sezione introduttiva
### Team members
Pietro Fronza MATRICOLA: 209251 pietro.fronza@studenti.unitn.it @PietroFronzaUniTn<br>
Stefano Genetti MATRICOLA: 209469 stefano.genetti@studenti.unitn.it @StefanoGenettiUniTN<br>
Francesco Mascotti MATRICOLA: 209408 francesco.mascotti@studenti.unitn.it @FranzMasco
### Project idea
L'obiettivo del progetto è la realizzazione di una web application per la gestione di centri sportivi.<br>
La soluzione software intende offrire un servizio all’amministratore di un centro sportivo, ai responsabili dei corsi che vengono tenuti nelle strutture, alle persone che frequentano gli impianti.<br>
### Links
**Slack**: [https://join.slack.com/t/impiantando/shared_invite/zt-196dg99g0-UZTG5SYPPK8BjyLyjDNirg](https://join.slack.com/t/impiantando/shared_invite/zt-196dg99g0-UZTG5SYPPK8BjyLyjDNirg) <br>
**Apiary**: [https://app.apiary.io/impiantando1/editor](https://app.apiary.io/impiantando1/editor)<br>
**Heroku**: [https://impiantando-webapplication.herokuapp.com/](https://impiantando-webapplication.herokuapp.com/)
<br>
# Sezione generale
**Organizzazione repository**: <br>
All'interno della cartella **documentazioneUtile** vengono inseriti alcuni artefatti a supporto del processo implementativo e utili al fine di produrre una documentazione essenziale per migliorare la qualità e mantenibilità del progetto software.
L'implementazione della applicazione web è contenuto nella cartella **WebApplication** così organizzata:
- `index.js` : Punto di inizio dell'esecuzione dell'applicazione Express. Il file è contenuto nella root directory e può essere eseguito in locale con il comando `node -r dotenv/config index.js` o con il comando `start_local`. Prima di lanciare l'esecuzione è opportuno installare tutte le dipendenze necessarie con il comando `npm install`
- `app.js` : Contiente la business logic della web application. Il codice espone le API includendo i riferimenti alle routes implementate
- `.env.example` : L'applicazione utilizza delle variabili d'ambiente specificate all'interno di un file `.env`. In `.env.example` viene esemplificata la struttura del file `.env`. Per eseguire l'applicazione in locale è necessario creare il file `.env` e compilarlo come spiegato in `.env.example`
- `models` : cartella contenente i modelli che sono stati mappati all'interno della base di dati
- `public` : cartella contenente i file utilizzati dal browser dell'utente che usufruisce del servizio esposto dalle API di Impiantando
- `routes` : cartella contenente un file specifico per raggruppare le routes e i middleware appartenenti a uno stesso aspetto della web application

===AGGIORNAMENTO ORGANIZZAZIONE REPOSITORY NEL CORSO DELLA MILESTONE 6===

- `.github/workflows/node.js.yml` : in questo file viene descritto il workflow per la continuous integration e il continuous deployment del prodotto software<br>

All'interno della cartella **Web Application** si aggiungono le due seguenti sottocartelle:

- `routes_v2` : cartella contenente un file specifico per raggruppare le routes e i middleware appartenenti a uno stesso aspetto della web application. In particolare i file presenti in questa cartella implementano i metodi che caraterrizzano la versione numero due del web service
- `test` : cartella contenente i file per il testing automatizzato

<br>

**Strategia di branching**: `Gitflow Workflow`<br>
Per agevolare la collaborazione nello sviluppo del prodotto software è stata adottata la strategia di branching _Gitflow Workflow_. Il workflow utilizza due branch principali: **main** (corrispondente a _Master_ in figura) e **develop**. Il branch master ospita la storia delle release ufficiali del prodotto software. Il branch develop invece è quello che si percorre nel corso del processo implementativo e dal quale si diramano i branch corrispondenti alle diverse funzionalità. I commit sul branch main sono stati etichettati con dei tag per tenere traccia della versione del software pubblicato.<br>
![image](https://user-images.githubusercontent.com/57845191/169705872-d64585de-c826-4909-9564-a0521087e725.png)
<br>
**Product Backlog**: [link Google spreadsheet](https://docs.google.com/spreadsheets/d/10pPHYbgxsILOv5u2Qvr6jNF7CWV3lmeddB5zcvcSL1Y/edit?usp=sharing) <br>
**Definizione di "Done"**:<br>
Una user story può essere considerata "done" quando vengono rispettate le seguenti condizioni:
- Ogni task della user story è stato implementato
- Il codice è adeguatamente commentato
- Sono stati eseguiti il commit e il merge del codice nel branch di sviluppo in modo da rendere disponibile il codice agli altri membri del team
- Il codice è stato testato da almeno 2 membri del team
- Sono stati discussi e risolti eventuali errori trovati durante il testing
- L'eventuale documentazione prodotta è stata letta e revisionata da almeno 2 membri del team
- La documentazione aggiornata con gli eventuali nuovi artefatti è stata pubblicata

# Sezione Sprint #1
**Goal**: Facendo riferimento alla metafora dell'automobile proposta da Henrik Kniberg, l'obiettivo del primo sprint è produrre "la versione skateboard" del nostro prodotto software. Il team intende consegnare un _Earliest Testable Product_, la più piccola versione della web application per permettere all'utente di testarla e fornire feedback. Scopo di questo primo sprint è dunque quello di implementare le funzionalità per soddisfare i bisogni più essenziali per l'utilizzatore finale. A questo riguardo sono state incluse nello Sprint backlog le user story più importanti. Il prodotto dovrà comprendere tutte le funzionalità di interesse più significative per le categorie utente identificate: _Amministratore centro sportivo_, _Responsabile corso_, _Utente visitatore_ che esplora i centri sportivi registrati, _Utente autenticato_ che intende registrasi a uno o più corsi proposti. E' infatti rilevante estendere la possibilità di provare il software e fornire feedback a tutte le categorie che utilizzeranno Impiantando.<br>
![immagine](https://user-images.githubusercontent.com/57845191/169769386-a7c16417-023e-4c1b-965f-df6a2dad8305.png)
<br>
_Metafora dell'automobile proposta da Henrik Kniberg [Making sense of MVP (Minimum Viable Product) – and why I prefer Earliest Testable/Usable/Lovable](https://blog.crisp.se/2016/01/25/henrikkniberg/making-sense-of-mvp)_
<br><br>
**Sprint planning**: [link Google spreadsheet](https://docs.google.com/spreadsheets/d/1U_yhMOT_ivMFQHCvw1fuGecUUNeNb-EC1kt0xPhhgvA/edit?usp=sharing)<br>
- All'inizio dell'incontro è stato discusso il product backlog costruito per la Milestone numero quattro

- Utilizzando la metodologia _Planning Poker_ il team ha votato cercando di convergere sulla stima degli effort previsti per la realizzazione delle singole user story. La stima risultante per ogni user story è funzione del suo volume, del rischio ad essa associato, del livello di incertezza che la caratterizza e della sua complessità

- Nel campo _How to demo_ è stata riportata una descrizione ad alto livello per capire _quando_ una specifica user story può essere considerata completata dal punto di vista dell'utilizzatore finale

- A questo punto il team ha riflettuto sulla propria capacity e, sulla base dell'importanza e dell'effort stimato, sono state selezionate le user story che compongono il primo sprint backlog. Nel corso del meeting è stata rivista l'importanza di alcune user story sulla base della seguente osservazione: la possibilità di preinserire dati, anche in modalità _hard coded_, ci permette di valorizzare maggiormente funzionalità di visualizzazione e utilizzo piuttosto che di inserimento dati. In questo senso è stata ad esempio data maggiore rilevanza alla possibilità dell'utente di autenticarsi piuttosto che di registrarsi

- Le user story dello sprint backlog sono state divise in task

- Si sceglie di aggiungere per ogni user story un task _Eventuale produzione di documentazione utile_ dalla durata stimata di un'ora. Non per tutte le user story sarà necessario produrre documentazione. Tuttavia si ritiene opportuno che almeno un membro del team, per ogni user story, rifletta sull'eventualità di scrivere artefatti per migliorare la qualità e mantenibilità del progetto software

- Il team ha stimato la quantità di lavoro previsto in ore per lo svolgimento dei singoli task. In alcuni casi la stima tiene conto del tempo necessario per consultare materiali utili per capire come implementare determinati aspetti.

- E' stato inizializzato un ambiente _Slack_ per tenere traccia delle date e dei verbali riassuntivi dei daily scrum meeting che verranno svolti. Un membro del team è stato delegato al mantenimento dello spazio su Slack

<br>

**Test cases**: [link Google spreadsheet](https://docs.google.com/spreadsheets/d/1o5KSUgb4XQADsny_TTYVsF7tXyLDAgBdW5bnFqeGu8M/edit#gid=0) <br>
**Sprint review**: <br>
Al termine dell'iterazione è stata svolta una demo. Quest'ultima ha permesso di elaborare dei feedback e delle riflessioni nel corso del meeting. Di seguito si riassumono gli aspetti più importanti che sono emersi:
- Sprint goal review: in consonanza con quanto espresso nella definizione dello _sprint goal_ sono state implementate tutte le funzionalità più importanti al fine di soddisfare le esigenze più essenziali delle varie categorie di utilizzatori finali. In sintesi:<br><br>
    i. Ogni categoria di utente contemplata dal progetto software ha la possibilità di autenticarsi per accedere alla propria homepage<br><br>
   ii. L'amministratore del centro sportivo può aggiungere, modificare, cancellare impianti sportivi e aggiungere, cancellare i corsi che si svolgono in questi ultimi<br><br>
  iii. L'utente responsabile di un corso può visualizzare i corsi che gestisce e l'elenco degli iscritti<br><br>
   iv. L'utente autenticato che si è iscritto a uno o più corsi può visualizzare sulla sua homepage l'elenco dei corsi ai quali si è iscritto<br><br>
    v. La bacheca impiantando propone la lista dei centri sportivi registrati al servizio. Accedendo alle singole realtà è possibile consultare la lista delle strutture impiantistiche e dei corsi proposti<br><br>
   vi. Una volta che si è completata la procedura di autenticazione l'utente può registrarsi a uno o più corsi<br><br>

La user story _Modifica corso_ non è stata completata. L'importanza della possibilità di modificare un corso da parte di un utente amministratore è stata infatti rivalutata sulla base della seguente osservazione: per modificare un corso è possibile in modo abbastanza rapido cancellarlo per poi ricrearlo con le informazioni aggiornate. In questo senso si preferisce rimandare lo sviluppo dell'interfaccia utente per la modifica del corso al prossimo sprint.

- Feedback: la demo ha dimostrato che tutte le funzionalità implementate funzionano correttamente e che soprattutto soddisfano i bisogni discussi nel corso della preparazione delle user story. Durante il meeting è emerso che l'interfaccia grafica molto minimale non invoglia l'utente a utilizzare il servizio e rende in alcuni punti poco intuitivo l'uso del software. Nel corso di questa prima iterazione il focus è stato quello di concentrarsi principalmente sulle funzionalità che il servizio intende offrire. Tuttavia nel corso della prossima iterazione è prevista l'implementazione di alcuni aspetti volti a migliorare l'usabilità del prodotto software: migliorare l'interfaccia utente, introdurre messaggi di errore e feedback per dare un riscontro visivo all'utente a seguito delle sue azioni.

- Next steps: per ora l'applicativo software è esegubile solo in ambiente locale. Uno degli scopi del prossimo sprint è quello di trasferire il codice su un servizio di hoisting.

**Product backlog refinement**: Le osservazioni emerse nel corso dello sprint review ci permettono di svolgere un _Product backlog refinement_<br>
- Nel corso di questa prima iterazione sono stati elaborati dei test case solo dal punto di vista descrittivo, senza implementare codice di verifica automatizzata. Si sceglie di aggiungere al product backlog una user story "non funzionale" _Affidabilità_ nel contesto della quale l'utilizzatore della web application vuole essere sicuro che con elevata probabilità non troverà malfunzionamenti nell'utilizzo del prodotto software. Per soddisfare questo bisogno il file con i test cases viene arricchito e si elaborano specifici task per l'implementazione di testing automatizzato. A questo scopo sarà necessario modificare alcune delle funzioni Javascript già implementate per specificare dei valori di ritorno a seconda dell'esito di determinate operazioni.

Nel corso del meeting sono ermersi anche i seguenti aspetti. Quest'ultimi non causano direttamente una modifica del product backlog. Tuttavia questi aspetti saranno utili per migliorare la suddivisione in task delle user story che saranno prese in considerazione nel contesto del prossimo sprint backlog.

- Come anticipato nel meeting precedente, la user story _Modifica corso_ non è stata del tutto completata. L'implementazione dell'interfaccia utente per la modifica di un corso viene per tanto rimandata a uno sprint successivo.

- Nel corso del meeting il team riflette che è opportuno nei prossimi sprint aggiungere degli accorgimenti per migliorare la consistenza dei dati nel contesto di operazioni di modifica e cancellazione di documenti della base di dati.

**Sprint Retrospective**: Al termine dello sprint si è svolto un meeting per riflettere su _come_ è stata svolta l'iterazione al fine di identificare elementi utili per migliorare i prossimi sprint.<br>
- Cosa è andato bene<br><br>
    i. L'abitudine di svolgere il _Daily scrum meeting_ si è rivelata essere molto utile. I brevi incontri hanno reso significativamente migliore la collaborazione all'interno del gruppo di lavoro. Con queste occasioni infatti ogni membro del gruppo è rimasto aggiornato sullo svolgimento dei vari aspetti del progetto.<br><br>
   ii. L'utilizzo di un Google spreadsheet condiviso con l'elenco delle cose da fare ha agevolato la collaborazione e ha guidato il processo implementativo incentrandolo sul completamento degli aspetti più importanti<br><br>
  iii. Il tool per la gestione della whiteboard su github si è rilevato efficace per avere un'idea dello stato di avanzamento del lavoro<br><br>
   iv. L'utilizzo della metodologia _Planning Poker_ è stato utile per migliorare il processo di velocity estimation<br><br>
    v. La strategia di branching adottata è stata messa in pratica correttamente<br><br>
   vi. L'utilizzo della piattaforma Discord ha permesso al team di collaborare e rimanere in contatto efficacemente anche quando non è stato possibile incontrarsi di persona<br><br>
  vii. Tenere traccia su Slack dei punti di discussione emersi nel corso dei meeting ha agevolato e migliorato la produzione del presente documento<br><br>

- Cosa non è andato bene<br><br>
    i. Nel corso dello sprint il team si è reso conto di non aver quantificato opportunamente l'effort di alcuni task. Talvolta le stime non hanno tenuto bene in considerazione il tempo necessario per approfondire alcuni aspetti essenziali e la laboriosità dell'implementazione di certi elementi, a prima vista di più rapida realizzazione<br><br>
   ii. Si è osservato che tendenzialmente i meeting svolti in remoto non hanno saputo avere la stessa qualità di quelli che si sono tenuti di persona. Molto spesso i tempi di svolgimento del meeting in remoto sono stati caraterizzati da una durata eccessiva rispetto a quella consigliata dalla metodologia agile di Scrum<br><br>
  iii. Talvolta è capitato di dimenticarsi di aggiornare lo sprint backlog dopo aver svolto alcune funzionalità<br><br>

- Cosa possiamo fare per migliorare<br><br>
   i. Per quanto possibile si cercherà di avere a disposizione più momenti per collaborare di persona allo svolgimento del progetto. Si è osservato infatti che una frequente comunicazione tra i membri del gruppo di lavoro garantisce riultati migliori<br><br>
  ii. E' importante che ogni membro del gruppo automatizzi l'abitudine di indicare il proprio nome all'interno dello sprint backlog prima dell'inizio dello sviluppo di una feature e, nel corso dell'implementazione mantenere aggiornato l'effort residuo<br><br>
 iii. Prendere spunto dall'esperienza vissuta per migliorare l'identificazione dei task negli sprint successivi<br><br>
  iv. Prendere spunto dall'esperienza vissuta per proporre stime dell'effort migliori che tengano conto del tempo necessario per consultare materiale di approfondimento essenziale e del tempo richiesto per costruire le interfacce grafiche<br><br>  



