# Chat con username e GUI in java
Per realizzare questo progetto abbiamo bisogno di conoscere come creare una connessione UDP tra client e server. Il protocollo UDP fornisce un servizio di consegna di pacchetti non affidabile, non orientato alla connessione (connectionless transport protocol). Questo protocollo UDP non è affidabile perché:

* non garantisce la consegna dei pacchetti;
* può evitare di eseguire i controlli sull’integrità dei dati trasmessi attraverso i calcoli di checksum;
* non garantisce la consegna dei dati in maniera ordinata;
* non invia messaggi sull’esito della trasmissione dei dati, quindi dei dati possono andare perduti o possono essere duplicati. Il protocollo UDP non è orientato alla connessione in quanto non viene realizzata nessuna connessione tra i due host , ma i datagrammi vengono trattati singolarmente. I vantaggi del protocollo sono:
* velocità nel trasferimento dei dati grazie alla mancanza di controlli per l’instradamento
* supporto delle comunicazione point to point(PTP) e point to multipoint (PTM) Al Livello Network un messaggio viene suddiviso in pacchetti per essere inviato. Il pacchetto, in un servizio senza connessione (connectionless), viene denominato datagramma (datagrams). Gli svantaggi sono:
* incertezza nel trasferimento dei dati, a causa della mancanza di controlli
