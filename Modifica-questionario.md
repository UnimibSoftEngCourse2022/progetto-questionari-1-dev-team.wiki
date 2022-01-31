![modifySurveyImage](https://github.com/UnimibSoftEngCourse2022/progetto-questionari-1-dev-team/blob/documentation/image/modifySurvey.png)

-	**Accessibilità**: Raggiungibile solo da utenti autenticati e creatori 
	del questionario stesso.

-	Nella pagina Survey Editing vengono presentate tutte le informazioni riguardanti
	un questionario creato dall'utente autenticato con le varie opzioni di modifica.
-	Nella sezione "Info":
    -	Codice del questionario;
    -	Nome;
    -	Data creazione;
    -	Username creatore;
-	Nella sezione **Add Questions** vengono mostrate di default le domande appartenenti
	al questionario. Se non possiede domande, o in generale, se una qualsiasi ricerca
	non ha prodotto risultati, l'utente visualizza l'avviso "No results found".
-	Opzioni della pagina:
    - 	**Modifica del nome** - Al di sotto della sezione info, l'utente può
        inserire un nuovo nome da assegnare al questionario nella text input
        "New Survey Name". Se lasciata vuota il sistema non aggiornerà il
        nome;
    -	**Salvataggio delle modifiche** - Tutte le modifiche vengono registrate 
        solamente se l'utente clicca il bottone "Save All Changes";
    -	**Eliminazione del questionario** - Cliccando sul bottone "Delete Survey",
        il questionario viene elimanto assieme a tutte le risposte che un qualsiasi
        utente ha dato. Con l'avvenuta eliminazione viene mostrata la **Home**;
    -	**Compilazione del questionario** - Cliccando sul bottone "Compile", si viene
        reindirizzati alla pagina **Compile Survey**;
    -	**Ricerca domande** - Nella parte destra della pagina è presente
        la sezione dedita alla ricerca delle domande nel sistema. Le modalità
        di ricerca sono indipendenti, quindi non vengono applicati filtri
        multipli. Come per la ricerca dei questionari in Home, i risultati
        sono presentati con l'approccio Lazy Loading, quindi poi divisi in pagine.
        Ogni pagina contiene al massimo tre domande. Cliccando sul link 
        "Next Page" vengono riportati nuovi risultati oppure l'avviso
        "No results found". Cliccando sul link "Previous" si può tornare indietro 
        nella navigazione. Le domande sono presentate in Cards contenenti le 
        seguenti informazioni:
        -	Categoria;
        -	Username creatore;
        -	Testo della domanda;
        Qui di seguito sono raccolte le opzioni di ricerca:
        -	**Ricerca per testo** - Inserendo un testo nella text input
            "Find Questions By Text" e premendo il tasto "Search" adiacente,
            il sistema mostra solo le domande contenenti il testo come
            sottosequenza. Se l'input è lasciato vuoto non vengono mostrati
            risultati;
        -	**Domande del questionario** - Cliccando sul bottone
            "Show survey questions" vengono mostrate solo 
            le domande appartenenti al questionario, se ne esistono;
        -	**Domande dell'utente** - Cliccando sul bottone 
            "Show your questions" il sistema mostra solo le domande 
            create dall'utente;
        -	**Ricerca per categoria** - Cliccando sul bottone
            "Find By Category" e selezionando una delle categorie disponibili,
            vengono riportati i risultati della ricerca.
    -	**Modifica domande** - Alla sommità di ogni card è riportata una checkbox 
        detta "Selected". Il sistema mostra come selezionate tutte le domande che 
        appartengono al questionario. L'utente può selezionarne di nuove 
        o deselezionarne altre. 
        -	Ogni modifica di appartenenza delle domande rimane applicata 
            durante tutte le fasi di ricerca anche senza il salvataggio effettivo 
            dei cambiamenti;
        -	Cliccando sul bottone "Reset questions" tutte le modifiche di sessione 
            , quindi non ancora confermate tramite il bottone "Save all changes", 
            vengono annullate;
        -	Cliccando sul bottone "New Question" si viene reindirizzati alla pagina
            **Create question**.
    -	**Dettagli domanda** - In ogni card è presente un bottone detto "Details".
        Cliccando su di esso, il sistema apre il modale contenente le informazioni
        dettagliate della domanda:
        -	Categoria;
        -	Username creatore;
        -	Tipo della domanda (Open, Closed multiple choice, 
            Closed single choice);
        -	Testo della domanda;
        - 	Opzioni della domanda (vuoto se non contiene opzioni).
        -	Immagine, se presente.
        Per poter chiudere il modale è necessario cliccare sul bottone 'X' nella
        su tob-bar. Se l'utente è il creatore della domanda viene mostrato
        il bottone "Edit Question" nel footer del modale. Il bottone porta
        alla pagina **Edit Question**.