Condivisione risorse e comunicazione tra Threads.

# STATIC: IL PROBLEMA

Come visto e spiegato nel paragrafo ["variabili"](https://github.com/Prof-Matteo-Palitto-JCMaxwell/MultiThreading/wiki/TicTac#variabili) del programma TicTac, l'uso delle variabili STATIC e' altamente sconsigliato per l'eventualita' dei conflitti tra i vari threads.

Tutti voi, non avendo di meglio da usare, avete GIUSTAMENTE usato una variabile STATIC condivisa da i 3 threads per lo svolgimento dell'Esercizio 1.

Se avesste eseguito il codice mote volte sarebbe capitato che il risultato sarebbe non corretto per lo stesso motivo visto sopra.

Il problema sta nel fatto che non c'e' un accesso controllato alla variabile condivisa... allo stesso modo di un incrocio stradale senza semafori e senza segnali: tutte le macchine passano nell'incrocio (risorsa condivisa tra auto che percorrono direzioni diverse), e prima o poi avviene l'incidente...

# SOLUZIONE
Per il problema dell'incrocio stradale, la soluzione e' aggiungere il semaforo.

Per il problema della variabile codivisa la soluzione e' il semaforo!!!

In alcuni linguaggi di programmazione vengono chiamati SEMAFORI, per quanto riguarda JAVA vengono chiamati MONITOR.


