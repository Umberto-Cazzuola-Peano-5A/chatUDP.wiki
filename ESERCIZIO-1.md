L'esercizio 1 richiedeva di inserire l'username all'accesso del client sul server, in questo modo collegando più client è possibile riconoscere chi sta mandando messaggi.
Per aggiungere l'username ho modificato il file SendUserInuputToServer.java, inserendo un System.out.printl che chiede all'utente di inserire l'username e con uno scanner la stringa viene salvata. 
E nel comando dove leggo il messaggio che l'utente invia ho aggiunto l'username, così il server stampa l'username del rispettivo client all'inivio di un messaggio.
