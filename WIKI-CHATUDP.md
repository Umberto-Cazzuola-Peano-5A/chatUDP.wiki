# Chat con username e GUI in java
Per realizzare questo progetto abbiamo bisogno di conoscere come creare una connessione UDP tra client e server. Il protocollo UDP fornisce un servizio di consegna di pacchetti non affidabile, non orientato alla connessione (connectionless transport protocol). Questo protocollo UDP non è affidabile perché:

* non garantisce la consegna dei pacchetti;
* non garantisce la consegna dei dati in maniera ordinata;
* velocità nel trasferimento dei dati grazie alla mancanza di controlli per l’instradamento

## COME FUNZIONA
Il progetto consiste nella realizzazione di una Chat UDP in cui più utenti (Clients) possono collegarsi ad uno stesso server e simulare quindi, una chat di gruppo in cui scambiarsi messaggi.

Al progetto originale ho aggiunto aggiunto due funzioni:

* l'utente può aggiungere il proprio username una volta che è stata stabilita la connessione al server, in modo da essere identificabile dagli altri utenti collegati in chat.
* Aggiunta di un'interfaccia grafica per rendere la chat più user-friendly e quindi più semplice da utilizzare.

## MODIFICHE APPORTATE
1. Nella classe SendUserToServer ho permesso all'utente di inserire il suo username così da poter essere riconosciuto dagli altri client. Quindi dopo aver inserito l'username da tastiera, ho dovuto unire nella variabile messaggio sia l'username che il messaggio da inviare.

CODICE:

    System.out.println("usarname: ");         
    
    String user= tastiera.nextLine();
    
    messaggio = user+": "+tastiera.nextLine();


2.Come seconda modifica ho inserito l'interfaccia grafica GUI utilizzando il JFrame. 