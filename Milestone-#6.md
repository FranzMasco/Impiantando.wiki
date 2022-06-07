# Sezione Sprint #2
**Goal**:<br>
In consonanza con la metafora dell'automobile introdotta nello sprint precedente, l'obiettivo del secondo sprint è raffinare la versione "skateboard" al fine di implementare la versione "bicicletta" del nostro prodotto software. <br> Le parole chiave di questo sprint sono **completezza**, **usabilità** e **affidabilità**.

* **Completezza**: Uno degli scopi di questa iterazione è quello di implementare le user story che non sono state contemplate nel corso dell'iterazione precedente al fine di avvicinarci sempre di più al soddisfacimento del bisogno espresso dall'utilizzatore finale.

* **Usabilità**: al termine del primo sprint l'utilizzatore del prodotto software ha dichiarato di sentirsi in difficoltà nell'utilizzare alcune funzionalità prodotte a causa di aspetti poco intuitivi. L'obiettivo di questo sprint è quello di introdurre accorgimenti quali messaggi di errore, messaggi di feedback a seguito delle operazioni svolte, migliore qualità dell'interfaccia utente, per migliorare il prodotto sotto questo aspetto.

* **Affidabilità**: Al fine di migliorare la qualità e l'affidabilità del prodotto, l'obiettivo di questo sprint è quello di arricchire significativamente il testing del sotware sviluppato.

<br>

**Sprint planning**: [link Google spreadsheet Sprint Backlog](https://docs.google.com/spreadsheets/d/1Z484mQmc8YoixbpCigHjDTbwYRzPBiXwg8N_6eWgcjY/edit#gid=0)<br>

* All'inizio dell'incontro è stata valutata la team capacity prima della deadline per il rilascio della nuova versione del software. La stima ha tenuto conto dei seguenti spetti: _focus factor_ che ha caratterizzato lo sprint precedente; _maggiori competenze_ del team sia per quanto riguarda le tecnologie utilizzate sia per quanto riguarda l'utilizzo della metodologia agile. Sulla base di questi ragionamenti è stato costruito lo sprint backlog che caraterrizzerà la seconda iterazione.

* In analogia con quanto definito nello sprint goal viene introdotta nello sprint backlog la user story Affidabilità, per la quale l'utilizzatore del servizio Impiantando, vuole essere sicuro che con elevata probabilità non troverà malfunzionamenti nell'utilizzo del prodotto software. Nel corso del meeting sono stati conseguentementi stimati l'importanza, l'effort e l'how to demo di questa user story.

* E' stata discussa la user story Assistenza cliente il cui effort era stato inizialmente valutato con un punto di domanda. Per questa iterazione si sceglie di soddisfare il bisogno in modo semplice. Viene aggiunto un footer alle pagine, con indicati gli estremi per contattare l'assistenza. Il feedback da parte degli utilizzatori permetterà di capire meglio se sarà necessario raffinare lo sviluppo di questo aspetto negli sprint successivi.

* L'impellenza delle user stories Compatibilità e Responsività è stata rivalutata. Per quanto riguarda la compatibilità, le tecnologie utilizzate risultano essere già compatibili con i principali browser odierni (figura 1). Si decide pertanto di non introdurre la user story Compatibilità in questo sprint backlog in quanto già sufficientemente realizzata. Per quanto riguarda la responsività, l'introduzione del framework Bootstrap prevista nel contesto della user story Usabilità, garantirà un buon livello di responsività. A seguito di questa osservazione si sceglie di non inserire nello sprint backlog la user story Responsività.

* Come prima user story dello sprint backlog si riporta il completamento della "Modifica corso" che non era stata ultimata nell'iterazione precedente.

* Le user story selezionate per popolare lo sprint backlog sono state divise in task dei quali è stato stimato l'effort in numero di ore.

* Come nell'iterazione precedente per ogni user story si sceglie di aggiungere un task _Eventuale produzione di documentazione utile_. Questa volta la durata stimata per quest'attività è di trenta minuti. Non per tutte le user story sarà necessario produrre documentazione. Tuttavia si ritiene opportuno che almeno un membro del team, per ogni user story, rifletta sull'eventualità di scrivere artefatti per migliorare la qualità e mantenibilità del progetto software.

* Al termine del meeting un membro del team è stato delegato per l'inizializzazione della whiteboard su github con l'aggiunta dei nuovi task.

 
![immagine](https://user-images.githubusercontent.com/57845191/172136849-a8066bc1-080b-45da-89dd-b5d36b83b2ff.png)
_[Figura 1.1]: Compatibilità Fetch_

<br>

![immagine](https://user-images.githubusercontent.com/57845191/172136873-76133412-7bcf-4609-b6af-306d1149c4e5.png)
_[Figura 1.2]: Compatibilità framework Bootstrap_

**Test cases**:<br>
Uno degli obiettivi che caraterizza questo sprint è arricchire il valore del software prodotto raffinandolo attraverso un processo di testing approfondito. In generale il testing è stato diviso in due parti:

* **Implementazione testing automatizzato** [link Google spreadsheet](https://docs.google.com/spreadsheets/d/1o5KSUgb4XQADsny_TTYVsF7tXyLDAgBdW5bnFqeGu8M/edit#gid=0): al fine di testare le API esposte dal servizio REST sono state implementate delle suite di testing utilizzando il framework JavaScript Jest ed in particolare il modulo SuperTest.
 <br>

![immagine](https://user-images.githubusercontent.com/57845191/172157036-65423a54-8086-4bef-b2c9-03d7bd44dfeb.png)<br>
_[Figura 2]: Testing coverage_

<br>

* **Human testing** [link Google spreadsheet](https://docs.google.com/spreadsheets/d/1JBj0kcKAB0w933d6GhzfxSSfZJ6tvjBffGkxjVgSJXY/edit?usp=sharing): al fine di testare il resto del codice implementato, ad esempio i moduli Javascript che interagiscono con il web service, sono state messe in pratica delle sessioni di human testing. Quest'ultimo ha contribuito significativamente a migliorare la produttività e la qualità del software prodotto. In questa fase il codice è stato osservato dal punto di vista della semantica piuttosto che dal punto di vista asettico delle singole funzionalità. Le sessioni di human testing sono state organizzate in forma tabellare:
    * Colonna number: indentificatore numerico del test
    * Colonna description: aspetto che si intende testare
    * Colonna test case data: riassunto delle operazioni svolte nel corso del test
    * Colonna preconditions: eventuali precondizioni che devono essere rispettate prima dell'elaborazione di un test
    * Colonna dependences: alcuni test case possono dipendere da altri test case. In questa colonna vengono espresse questo tipo di dipendenze
   * Colonna expected result: l'operatore che svolge lo human test riassume in questa colonna il risultato che si aspetta dalle operazioni svolte
   * Colonna actual result: l'operatore che svolge lo human test riporta in questa colonna l'output effettivo a seguito delle operazioni svolte
   * Notes: in questa colonna vengono riportate eventuali osservazioni ad esempio nell'eventualità in cui esista una discrepanza tra l'expected result e l'actual result

**Sprint review**: <br>
Al termine dell'iterazione è stata svolta una demo. Quest'ultima ha permesso di elaborare dei feedback e delle riflessioni nel corso del meeting. Di seguito di riassumono gli aspetti più importanti che sono emersi:<br>

* Deployment del prodotto su un servizio di hoising remoto: è stata accolta positivamente la possibilità di provare il prodotto dai propri dispositivi senza necessitare dell'installazione di una versione locale<br>

* Sprint goal review: nel corso dell'implementazione sono state implementate le funzionalità volte a soddisfare i bisogni dell'utilizzatore finale in termini di _completezza_ e _usabilità_, come espresso nella definizione dello sprint goal.<br>
      In sintesi:
    * E' stata completata la user story _Modifica corso_ non del tutto finita nello sprint precedente
    * Per quanto riguarda l'_usabilità_ sono stati inseriti messaggi di feedback e di errore che guidano l'utilizzatore nel corso dell'esperienza. Inoltre ogni interfaccia utente è stata significativamente raffinata con il framework Bootsrap
    * Sono state implementate le funzionalità al fine di soddisfare quei bisogni dell'utilizzatore finale non contemplati nel prodotto della prima iterazione. In questo stato il prodotto è completo in tutte le sue funzioni più importanti

* Feedback: la demo ha dimostrato che tutte le funzionalità implementate soddisfano i bisogni discussi nel corso della preparazione delle user story. Durante il meeting è stato in particolare apprezzato il miglioramento per quanto riguarda l'usabilità del prodotto software. Grazie ai messaggi di feedback, ai messaggi di errore e a un front-end più accattivante, l'esperienza dell'utilizzatore finale ha avuto un riscontro più positivo rispetto all'iterazione precedente.
Al fine di soddisfare la user story _Assistenza cliente_ si ritiene sufficiente la soluzione proposta, che prevede la presenza di un footer con i contatti dell'assistenza sempre visibile all'utilizzatore su tutte le pagine.

* Next steps: allo stato attuale il servizio è completo di tutte funzionalità più importanti, sia dal punto di vista dei requisiti funzionali sia dei requisiti non funzionali. La prossima iterazione intende avvicinare progressivamente il prodotto alla sua versione più completa. Prima di tutto il software dovrà soddisfare le user story _Esportazione lista partecipanti_ e _Notifiche_, che non sono ancora state attualmente prese in considerazione. A quel punto grazie ai feedback raccolti nel corso della discussione della demo sarà possibile raffinare ulteriormente le funzionalità già rilasciate. Infine, scopo della prossima iterazione, sarà quello di concretizzare gli elementi innovativi introdotti con la metodologia del design thinking.

**Product backlog refinement**:<br>
Nel corso del meeting si è ragionato sulla necessità di introdurre nel product backlog delle user story al fine di concretizzare gli aspetti innovativi introdotti nel corso del processo di design thinking nel contesto della Milestone 4. Tuttavia si ritiene opportuno rimandare la formulazione dettagliata delle user story riguardanti questi aspetti all'inizio del prossimo sprint. Per il momento la riflessione del team ha avuto lo scopo di chiarire gli aspetti che saranno introdotti come segue:

* Visualizzazione centri sportivi: la sezione dell'applicativo _Explore Impiantando_ dovrà essere aggiornata come schematizzato nei mockup proposti nella Milestone 4. Con questa soluzione si intende velocizzare la ricerca di un centro sportivo sulla base della propria posizione geografica. L'attuale interfaccia dal design convenzionale, non consente una visione così ampia e immediata delle realtà registrate alla piattaforma.

* Lettura informazioni impianti sportivi: una delle funzionalità più importanti del progetto è quella di consentire la visualizzazione degli impianti presenti all’interno di un centro sportivo. Anche per questo aspetto dovranno essere implementate user story per ricostruire l'idea schematizzata nella Milestone 4. Una rappresentazione 2D innovativa, come quella proposta nella documentazione precedente, permette infatti di capire a colpo d’occhio quali attività possono essere svolte.

* Lo sport come stile di vita: la metodologia del design thinking ha portato all'idezione della formula innovativa illustrata nella Milestone 4 volta a invertire il processo di iscrizione ai corsi attualmente proposto all'interno del programma. Il team ritiene questa idea particolarmente interessante. Per tanto le user story che riguardano questo aspetto dovranno essere caratterizzate da un'importanza maggiore rispetto ad altre.

**Sprint Retrospective**:<br>
Al termine dello sprint si è svolto un meeting per riflettere su come è stata svolta l'iterazione al fine di identificare elementi utili per migliorare i prossimi sprint.
* Cosa è andato bene

    i. Anche in questo sprint l'abitudine di svolgere il daily scrum meeting si è rivelata essere molto utile. I brevi incontri rendono migliore la collaborazione all'interno del gruppo di lavoro. Con queste occasioni infatti ogni membro del gruppo è costantemente aggiornato sullo svolgimento dei vari aspetti del progetto.<br>

   ii. Anche in questo sprint la strategia di branching adottata è stata messa in pratica efficacemente

  iii. Ancora una volta la piattaforma Discord ha permesso al team di collaborare e rimanere in contatto anche quando non è stato possibile incontrarsi di persona

  iv. I tool a supporto della metodologia agile tra cui i fogli di lavoro condivisi, la whiteboard di github hanno confermato la loro efficacia

   v. Le maggiori competenze dei membri del team sia dal punto di vista delle tecnologie adottate sia dal punto di vista dell'utilizzo della metodologia agile hanno permesso di quantificare in modo più accurato le stime degli effort. Questo ha permesso di completare tutti i task dello sprint backlog.

  vi. Il team pensa di aver migliorato nel corso di questa iterazione la propria capacità di suddivisione del lavoro. Quest'ultimo aspetto è stato anche conseguenza di una maggiore familiarità con l'utilizzo della metodologia agile. Tali fattori hanno determinato minori livelli di stress, l'opportunità di imparare cose nuove, produrre soluzioni dal nostro punto di vista più avanzate e di maggiore qualità.

* Cosa non è andato bene

   i. Spesso è stato trascurato il task tipico di ogni user story _Eventuale produzione di documentazione utile_.

  ii. Progressivamente si è abbandonata la pratica di riportare su Slack il riassunto di ogni daily scrum meeting. Molto spesso infatti si tendeva a comporre verbali sbrigativi, ripetitivi e quindi di scarsa utilità. Per questo motivo con il tempo il team ha deciso di riassumere sulla piattaforma Slack solo i meeting più significativi come utili punti di riferimento.

    iii. Nel precedente sprint retrospective è stato appuntato il fatto che la collaborazione al progetto di persona porta a risultati migliori, probabilmente grazie a una miglior comunicazione tra i membri del team. Nonostante il fatto che inizialmente il team è riuscito ad incontrarsi più di frequente, purtroppo complice il progressivo finire delle lezioni, il lavoro nel corso della maggior parte dei giorni di sprint si è svolto collaborando in remoto. Fortunatamente la famigliarità progressivamente acquisita nell'utilizzo di piattaforme di VoIP, messagistica istantanea e distribuzione digitale a questi scopi, ha comportato risultati positivi.


* Cosa possiamo fare per migliorare

    i. Durante l'incontro il team riflette che è opportuno imporsi dei constraint più stringenti sulla durata dei daily scrum meeting.
  
    ii. Il team si impone di dedicare periodicamente uno spazio alla studio e alla consultazione di materiale di approfondimento anche se talvolta può non sembrare necessario ad esempio per il fatto di possedere una maggiore esperienza.

    iii. Il team è attualmente composto da soli tre elementi. Tuttavia si considera interessante sperimentare nel prossimo sprint la tecnica agile di sviluppo del software del ([pair programming](https://it.wikipedia.org/wiki/Pair_programming)).

# Sezione finale
**Diagramma infrastrutturale del deploy finale**: <br>
![immagine](https://user-images.githubusercontent.com/57845191/172330458-b5649c00-d358-4a26-a990-59b29d30471e.png)<br>
_[Figura 3]: Diagramma infrastrutturale del deploy finale_
<br>

L'architettura di riferimento è il modello Client/Server.

<br>

* **Client**<br>
Il browser è l'applicativo client che permette di eseguire la web application. Attraverso il protocollo HTTP il client interroga il server remoto che invia le pagine web in modo che possano essere elaborate e visualizzate dal browser. Le pagine web vengono popolate da codice Javascript. I metodi Javascript eseguiti lato client interrogano in modo asincrono le API esposte dal servizio REST il quale risponde con file in formato JSON per rappresentare le risorse richieste. A quel punto l'elaborazione Javascript consente di aggiornare dinamicamente il contenuto del DOM.
Parte della logica computazionale risiede dunque lato client. In particolare una volta completato il processo di autenticazione, le informazioni di interesse che identificano l'utente autenticato vengono memorizzate all'interno dei cookie del browser e gestite esclusivamente dal client. In questo modo si rispetta il paradigma stateless tipico del servizio RESTful da noi implementato. 

* **Server**<br>
Il server side della nostra architettura REST-compliant si compone di:

1. Un web server ospitato sulla piattaforma di hoisting Heroku. Qui ci sono i file delle pagine web che compongono la user interface di Impiantando. Inoltre, qui è anche presente il codice delle operazioni HTTP (GET, POST, PATCH, DELETE) che caratterizzano il servizio web. Questi metodi incapsulano la complessità interna della loro implementazione. In questo senso l'utilizzatore delle API intergisce con il web service, come spiegato nella documentazione, richiamando i metodi esposti.
Ogni interazione con il server avviene in modalità stateless.

2. Un persistent layer ospitato in cloud dalla piattafroma MongoDB Atlas Database ([https://cloud.mongodb.com](https://cloud.mongodb.com)). Qui sono memorizzate le nostre web resource rappresentate testualmente in formato JSON. In figura 4 viene proposto lo schema della base di dati.
Per inserire, cancellare, modificare, visualizzare le risorse del nostro sistema informativo, i metodi del web service interagiscono con le API esposte da Mongo DB.

<br>

![immagine](https://user-images.githubusercontent.com/57845191/172346660-bc5e1f2d-daa9-4783-bb11-f77790fcdbfa.png)<br>
_[Figura 4.1]_

<br>

![immagine](https://user-images.githubusercontent.com/57845191/172346758-34cd2888-8626-4d41-a8aa-9bf58243439a.png)<br>
_[Figura 4.2]_

<br>


**CI/CD**: <br>
Il progetto utilizza GitHub Actions per gestire l'insieme di passaggi automatizzati che vengono eseguiti per fornire una nuova versione del software. La pipeline di integrazione e distribuzione continua (CI/CD) si compone dei seguenti passaggi:
* Build: la fase di compilazione dell'applicazione
* Test: la fase in cui il codice viene testato
* Rilascio: la fase in cui l'applicazione viene fornita al repository
* Deployment: in questa fase il codice viene distribuito sulla piattaforma Cloud Heroku
<br>
Il principale vantaggio di una soluzione di questo tipo sta nell'automazione delle procedure coinvolte, benché ognuna di esse possa essere eseguita manualmente.<br>
<br>

![immagine](https://user-images.githubusercontent.com/57845191/172342800-b7ab2673-3930-41b5-8597-d273db45079a.png)<br>
_[Figura 5]: Continuous integration e continuous deployment_

**Stack tecnologico utilizzato**: <br>

In questa sezione vengono descritte le tecnologie, i moduli, le librerie utilizzate per l'implementazione del prodotto software.

* HTML <br>
La struttura delle pagine delle quali la web application si compone, è descritta con il linguaggio di markup HTML.

* CSS <br>
La formattazione di alcuni elementi presenti nei documenti HTML è definita in CSS.

* JavaScript <br>
Il linguaggio di programmazione per l'elaborazione lato client è JavaScript. Principalmente le funzioni Javascript interagiscono in modo asincrono con i servizi offerti dall'API. Tali operazioni vengono delegate al modulo Javascript `fetch()`. Quest'ultimo scambia informazioni con il web service manipolando parte della pipeline HTTP, in particolare il contenuto del HTTP request e del HTTP response. Le informazioni così ottenute possono essere inettate dinamicamente all'interno delle pagine della web application. 

* Bootstrap <br>
Il framework Bootstrap è utilizzato per personalizzare gli elementi del front-end conferendo loro una stile più moderno, più intuitivo, più accattivante.

* Node.js <br>
Il codice lato back-end è implementato in Node.js. Tra i vantaggi di questa scelta abbiamo: una più semplice sincronizzazione poiché sia il lato server che il lato client sono scritti nello stesso linguaggio di programmazione; la possibilità di sfruttare i vantaggi del package manager NPM; buone prestazioni grazie al motore V8 di Google.

* Express <br>
Obiettivo principale del progetto è quello di implementare un servizio REST API. Lo sviluppo della uniform interface si concretizza in un insieme di metodi HTTP (GET, POST, PATCH, DELETE). Quest'ultimi sono stati realizzati utilizzando il framework per applicazioni web Express.

* MongoDB
Le risorse che compongono il REST API service sono memorizzate in modo persistente in un database NoSQL gestito dal DBMS MongoDB. In quest'ultimo le risorse sono rappresentate in documenti in stile JSON con schema dinamico. Il codice Node.js interagisce con la base di dati importando il modulo _mongoose_. 

* JSON Web Token
In consonanza con il paradigma stateless, il controllo degli accessi alla nostra applicazione utilizza un meccanismo token-based. A questo scopo si importa il modulo _jsonwebtoken_ utilizzato per creare e verificare JSON web tokens.
In sintesi il processo di autenticazione e autorizzazione si sviluppa come segue:
    * Per autenticarsi si interroga l'API specificando nel body della richiesta un nome utente e una password. Se le credenziali sono corrette il web service include nell'header di risposta un JSON web token. Quest'ultimo viene costruito con il modulo _jsonwebtoken_ a partire dal payload della richiesta HTTP e una chiave di cifratura segreta. Il jwt viene quindi memorizzato nei cookie del browser con altre informazioni identificative dell'utente autenticato.
    * La fase di autorizzazione avviene inserendo nella richiesta HTTP il JSON web token. L'esecuzione di alcune API viene filtrata da middleware Express volti a controllare la validità del jwt specificato.

* Jest - supertest
Il testing automatizzato è sviluppato con il modulo _supertest_. Il codice così costruito verifica che il comportamento dei metodi esposti dal web service sia quello atteso e dichiarato all'interno della documentazione.


**Conclusioni finali**:<br>
Al termine di questa esperienza il team è soddisfatto dei propri risulati. Alla fine del secondo sprint tutti gli elementi che ci eravamo preventivati sono stati completati. In alcuni aspetti i risultati ottenuti hanno superato le aspettative iniziali.<br>
All'inizio del progetto il team non possedeva esperienza pregressa su molte delle tecnologie utilizzate. In questo senso il progetto è stata un'opportunità per apprendere e mettere in pratica tante cose nuove. In generale il progetto è evoluto seguendo un processo iterativo riassumibile in tre passaggi:
1. Imparare in tempi brevi come utilizzare una determinata tecnologia
2. Condividere con gli altri membri del gruppo quello che si è imparato
3. Mettere in pratica quello che si è appreso per creare qualcosa di nuovo o migliorare aspetti già presenti

<br>

Alcuni membri del team erano già stati coinvolti in passato all'interno di progetti software sviluppati seguendo metodologie agili. Questo progetto tuttavia ha permesso di acquisire una maggiore famigliarità con queste pratiche portando alla luce aspetti e potenzialità che non si conoscenvano.

<br>

Similmente, tutti nel gruppo di lavoro avevano già utilizzato git. Tuttavia nessuno aveva mai messo in pratica una precisa strategia di branching. In questo contesto il team si è sorpreso dell'efficacia del workflow utilizzato sia per gestire il versionamento del software sia per supportare la collaborazione nel suo sviluppo. 


