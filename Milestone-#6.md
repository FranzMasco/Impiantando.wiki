# Sezione Sprint #2
**Goal**:<br>
In consonanza con la metafora dell'automobile introdotta nello sprint precedente, l'obiettivo del secondo sprint è raffinare la versione "skateboard" al fine di implementare la versione "bicicletta" del nostro prodotto software. <br> Le parole chiave di questo sprint sono **completezza**, **usabilità** e **affidabilità**.

* **Completezza**: Uno degli scopi di questa iterazione è quello di implementare le user story che non sono state contemplate nel corso dell'iterazione precedente al fine di avvicinarci sempre di più al soddisfacimento del bisogno espresso dall'utilizzatore finale.

* **Usabilità**: al termine del primo sprint l'utilizzatore del prodotto software ha dichiarato di sentirsi in difficoltà nell'utilizzare alcune funzionalità prodotte a causa di aspetti poco intuitivi. L'obiettivo di questo sprint è quello di introdurre accorgimenti quali messaggi di errore, messaggi di feedback a seguito delle operazioni svolte, migliore qualità dell'interfaccia utente, per migliorare il prodotto sotto questo aspetto.

* **Affidabilità**: Al fine di migliorare la qualità e l'affidabilità del prodotto, l'obiettivo di questo sprint è quello di arricchire significativamente il testing del sotware sviluppato.

<br>

**Sprint planning**: [link Google spreadsheet Sprint Backlog](https://docs.google.com/spreadsheets/d/1Z484mQmc8YoixbpCigHjDTbwYRzPBiXwg8N_6eWgcjY/edit#gid=0)<br>

* All'inizio dell'incontro è stata valutata la team capacity prima della deadline per il rilascio della nuova versione del software. La stima ha tenuto conto dei seguenti spetti: _focus factor_ che ha caratterizzato lo sprint precedente; _maggiori competenze_ del team sia per quanto riguarda le tecnologie utilizzate sia per quanto riguarda l'utilizzo della metodologia agile. Sulla base di questi ragionamenti è stato costruito lo sprint backlog che caraterrizzerà la seconda iterazione.

* In analogia con quanto definito nello sprint goal viene introdotta nel product backlog la user story Affidabilità, per la quale l'utilizzatore del servizio Impiantando, vuole essere sicuro che con elevata probabilità non troverà malfunzionamenti nell'utilizzo del prodotto software. Nel corso del meeting sono stati conseguentementi stimati l'importanza, l'effort e l'how to demo di questa user story.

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

* **Human testing** [link Google spreadsheet](https://docs.google.com/spreadsheets/d/1BHRkJkyUi2-QTQ3jSfJG-tSn1QqWQEyjNp-IFRrHZZY/edit?usp=sharing): al fine di testare il resto del codice implementato, ad esempio i moduli Javascript che interagiscono con il web service, sono state messe in pratica delle sessioni di human testing. Quest'ultimo ha contribuito significativamente a migliorare la produttività e la qualità del software prodotto. Le sessioni di human testing sono state organizzate in forma tabellare:
    * Colonna number: indentificatore numerico del test
    * Colonna description: aspetto che si intende testare
    * Colonna test case data: riassunto delle operazioni svolte nel corso del test
    * Colonna preconditions: eventuali precondizioni che devono essere rispettate prima dell'elaborazione di un test
    * Colonna dependences: alcuni test case possono dipendere da altri test case. In questa colonna vengono espresse questo tipo di dipendenze
   * Colonna expected result: l'operatore che svolge lo human test riassume in questa colonna il risultato che si aspetta dalle operazioni svolte
   * Colonna actual result: l'operatore che svolge lo human test riporta in questa colonna l'output effettivo a seguito delle operazioni svolte
   * Notes: in questa colonna vengono riportate eventuali osservazioni ad esempio nell'eventualità in cui esista una discrepanza tra l'expected result e l'actual result

**Sprint review**: <br>
**Product backlog refinement**:<br>
**Sprint Retrospective**:<br>

# Sezione finale
**Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato**: <br>
**Conclusioni finali**:<br>



