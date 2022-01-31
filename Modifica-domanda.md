In questa pagina, l’utente ha la possibilità di modificare o cancellare la domanda associata all’id presente nel path.
A differenza della pagina di creazione di una domanda, all’avvio la pagina di modifica effettuerà un recupero di tutti i dati della domanda in questione.
Il recupero consiste nel presentare all utente il campo del titolo già riempito, la preview dell’immagine nel caso questa fosse stata caricata in fase di creazione e, se la domanda non era aperta, vengono mostrate le corrispettive risposte/scelte nel momento in cui viene scelta la tipologia corrispondente.
A questo punto, l’utente può modificare il titolo della domanda dallo stesso campo di testo. Premendo il pulsante “upload” può caricare una nuova immagine oppure può semplicemente rimuovere quella già esistente premente sul pulsante “clear”. Successivamente può scegliere una nuova categoria o quella che aveva già selezionato in creazione ed, infine, può selezionare la tipologia di domanda sempre tra le 3 disponibili. Nel caso in cui non sia aperta, la pagina permetterà all’utente di poter aggiungere le corrispettive scelte/risposte della domanda che sta creando. Se si volesse rimuovere una risposta creata, basterà premere su “remove answer”.
Infine, premendo conferma verrà modificata la domanda e aggiornata nel database solo se tutti i seguenti controlli vengono soddisfatti:
* Campo titolo non vuoto
* È stata selezionata una categoria
* È stata selezionata una tipologia di domanda
* Se la domanda non è aperta, le risposte/scelte devono essere almeno 2 e nessuna risposta/scelta può essere vuota.

La stessa pagina offre un’ulteriore possibilità: la cancellazione della domanda. L’operazione è facilmente eseguibile premendo sul pulsante “Delete question”. La domanda verrà rimossa dal database e rimossa da tutti i questionari in cui era presente indipendentemente da tutte le operazioni precedenti fatte sulla stessa pagina.
All'avvenuta rimozione della domanda verrà caricata la homepage.

![Modifica domanda](https://github.com/UnimibSoftEngCourse2022/progetto-questionari-1-dev-team/blob/documentation/image/modifyQuestion.png)