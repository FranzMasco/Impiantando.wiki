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
**Apiary**: [https://app.apiary.io/impiantando1/editor](https://app.apiary.io/impiantando1/editor)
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
- `routes` : cartella contenente un file specifico per raggruppare le routes e i middleware appartenenti a uno stesso aspetto della web application<br>

**Strategia di branching**: `Gitflow Workflow`<br>
Per agevolare la collaborazione nello sviluppo del prodotto software è stata adottata la strategia di branching _Gitflow Workflow_. Il workflow utilizza due branch principali: **main** (corrispondente a _Master_ in figura) e **develop**. Il branch master ospita la storia delle release ufficiali del prodotto software. Il branch develop invece è quello che si percorre nel corso del processo implementativo e dal quale si diramano i branch corrispondenti alle diverse funzionalità. I commit sul branch main sono stati etichettati con dei tag per tenere traccia della versione del software pubblicato.<br>
![image](https://user-images.githubusercontent.com/57845191/169705872-d64585de-c826-4909-9564-a0521087e725.png)
<br>
**Product Backlog (Milestone #4)**: [https://docs.google.com/document/d/14zkRvLL3frsEESJUXi0N1T1DnUkv15t4909_L43ZJxE/edit?usp=sharing](https://docs.google.com/document/d/14zkRvLL3frsEESJUXi0N1T1DnUkv15t4909_L43ZJxE/edit?usp=sharing) <br>
**Product Backlog esteso con story points e how to demo**:[https://docs.google.com/spreadsheets/d/10pPHYbgxsILOv5u2Qvr6jNF7CWV3lmeddB5zcvcSL1Y/edit?usp=sharing](https://docs.google.com/spreadsheets/d/10pPHYbgxsILOv5u2Qvr6jNF7CWV3lmeddB5zcvcSL1Y/edit?usp=sharing) <br>
**Definizione di "Done"**:<br>
Una user story può essere considerata "done" quando vengono rispettate le seguenti condizioni:
- Ogni task della user story è stata implementata
- Il codice è adeguatamente commentato
- Sono stati eseguiti il commit e il merge del codice nel branch di sviluppo in modo da rendere disponibile il codice agli altri membri del team
- Il codice è stato testato da almeno 2 membri del team
- Sono stati discussi e risolti eventuali errori trovati durante il testing
- La documentazione è stata letta e revisionata da almeno 2 membri del team
- La documentazione aggiornata è stata pubblicata

# Sezione Sprint #1
**Goal**: <br>
**Sprint planning**: [https://docs.google.com/spreadsheets/d/1U_yhMOT_ivMFQHCvw1fuGecUUNeNb-EC1kt0xPhhgvA/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1U_yhMOT_ivMFQHCvw1fuGecUUNeNb-EC1kt0xPhhgvA/edit?usp=sharing) <br>
**Test cases**: [https://docs.google.com/spreadsheets/d/1o5KSUgb4XQADsny_TTYVsF7tXyLDAgBdW5bnFqeGu8M/edit#gid=0](https://docs.google.com/spreadsheets/d/1o5KSUgb4XQADsny_TTYVsF7tXyLDAgBdW5bnFqeGu8M/edit#gid=0) <br>
**Sprint review**: <br>
**Product backlog refinement**: <br>
**Sprint Retrospective**: <br>




