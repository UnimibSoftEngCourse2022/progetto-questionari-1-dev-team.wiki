1. Creare un database per il progetto (chiamarlo, per esempio, unimibdb);
2. Aprire il file application.properties ed impostare le seguenti proprietà:
    * spring.datasource.url: inserire l'url nel formato JDBC per il database (esempio: `jdbc:mysql://indirizzodatabase:porta/nomedatabase?eventualiparametri=valore`);
    * spring.datasource.username: nome utente per l'accesso al database;
    * spring.datasource.password: password per l'accesso al database.
3. Per avviare l'esecuzione:
    * Da binario, è sufficiente utilzzare il comando `java -jar unimibmodules-1.0.0-SHANPSHOT.jar`;
    * Da codice sorgente, usare il comando `mvn exec`.

Attenzione: se dovesse essere necessario riavviare il programma è consigliabile impostare la proprietà spring.jpa.hibernate.ddl-auto a "none".  
Al primo avvio potrebbero verificarsi errori del tipo `SQLException`; questi sono causati da errori di Hibernate durante la creazione del database. In questo caso è sufficiente lanciare nuovamente l'applicazione.
Se dovessero presentarsi altri eccezioni di Hibernate o riguardanti la creazione di bean, è possibile che si sia verificato un errore nella connessione al database.