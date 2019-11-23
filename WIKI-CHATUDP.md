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

## LATO SERVER

Con la riga di codice "DatagramSocket nomeSocket = new DatagramSocket(numeroPorta)" creiamo un socket in ascolto sulla porta indicata.
Dobbiamo creare un datagram packet "DatagramPacket nomeDatagramPacket = new DatagramPacket(buffer, buffer.length)" che crea un pacchetto coi buffer che noi abbiamo precedentemente creato utilizzando il codice "byte[] buffer = new byte[1024]".
Dopo abbiamo bisogno di ricevere il pacchetto in arrivo dal client e lo facciamo tramite un server.receive(nomeDatagramPacket).
I comandi nomeDatagrampacket.getAddress() e nomeDatagrampacket.getPort() ci permettono di risalire all'indirizzo IP e alla porta con i quali il pacchetto è stato inviato, quindi ci permettono di scoprire il mittente del messaggio in arrivo.

## LATO CLIENT
Con la riga di codice "DatagramSocket nomeSocket = new DatagramSocket()" creiamo un socket per l'invio dei messaggi.
Dobbiamo creare un datagram packet " DatagramPacket sendpack = new DatagramPacket(buffer, buffer.length, InetAddress.getLoopbackAddress() , numeroPorta);" che crea il pacchetto da inviare col buffer che noi abbiamo precedentemente creato utilizzando il codice "byte[] buffer = new byte[1024]" e nel buffer insieriamo i dati da inviare con i comandi:

* buffer1 = message.getBytes();
* buffer = username1.getBytes();

Dopo abbiamo bisogno di inviare il pacchetto in arrivo dal client e lo facciamo tramite un client.send(nomeDatagramPacket).
I comandi nomeDatagrampacket.getAddress() e nomeDatagrampacket.getPort() ci permettono di risalire all'indirizzo IP e alla porta con i quali il pacchetto è stato inviato, quindi ci permettono di scoprire il mittente del messaggio in arrivo.

## MODIFICHE APPORTATE
1. Nella classe SendUserToServer ho permesso all'utente di inserire il suo username così da poter essere riconosciuto dagli altri client. Quindi dopo aver inserito l'username da tastiera, ho dovuto unire nella variabile messaggio sia l'username che il messaggio da inviare.

CODICE:
    
    String username;

    System.out.println("Inserisci username > ");

    username = tastiera.nextLine();


2. Come seconda modifica ho inserito l'interfaccia grafica GUI utilizzando il JFrame. 