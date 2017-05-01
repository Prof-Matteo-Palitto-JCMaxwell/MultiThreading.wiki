Condivisione risorse e comunicazione tra Threads.

# STATIC: IL PROBLEMA

Come visto e spiegato nel paragrafo ["variabili"](https://github.com/Prof-Matteo-Palitto-JCMaxwell/MultiThreading/wiki/TicTac#variabili) del programma TicTac, l'uso delle variabili STATIC e' altamente sconsigliato per l'eventualita' dei conflitti tra i vari threads.

Tutti voi, non avendo di meglio da usare, avete GIUSTAMENTE usato una variabile STATIC condivisa da i 3 threads per lo svolgimento dell'Esercizio 1.

Se avesste eseguito il codice mote volte sarebbe capitato che il risultato del punteggio, qualche volta, non fosse corretto per lo stesso motivo visto sopra.

Il problema sta nel fatto che non c'e' un accesso controllato alla variabile condivisa... allo stesso modo di un incrocio stradale senza semafori e senza segnali: tutte le macchine passano nell'incrocio (risorsa condivisa tra auto che percorrono direzioni diverse), e prima o poi avviene l'incidente...

# SOLUZIONE
Per il problema dell'incrocio stradale, la soluzione e' aggiungere il semaforo.

Per il problema della variabile codivisa la soluzione e' il semaforo!!!

In alcuni linguaggi di programmazione vengono chiamati SEMAFORI, per quanto riguarda JAVA vengono chiamati MONITOR.

# MONITOR

I MONITORs sono OGGETTI che mettono a disposizione alcune delle loro variabili ad altri OGGETTI che "vivono" all'interno di THREADs.

L'accesso alle variabili condivise dal MONITOR, i vari OGGETTI nei THREADs, dovranno usare solo ESCLUSVAMENTE i METODI messi a disposizione dal monitor.

I metodi del MONITOR che danno accesso alle variabili condivise saranno dette CRITICHE e saranno contraddistinte dalla parola-chiave SYNCHRONIZED.

La parola SYNCRONIZED chiude l'accesso alla variabile condivisa agli altri THREADs che vogliono usare la stessa risorsa MENTRE IN USO da un THREAD. 

## ESEMPIO 1
Vediamo come si sarebbe dovuto svolgere l'Esercizio 1 con l'uso del MONITOR:

Sostituisco la variabile STATIC che memorizza l'ultimo THREAD che scrive sullo schermo con un MONITOR.

In questo caso la risorsa condivisa e' lo schermo, perche' vorremmo che il punteggio fosse incrementato quando TOE viene scritto sullo schermo subito dopo TAC.

Qunindi possiamo creare una CLASSE MONITOR chiamata "Schermi" in cui c'e' una variabile che memorizza l'ultimo thread che ha scritto sullo schermo.
```
Class Schermi {

  string ultimoTHREAD = ""; // ultimo thread che ha scritto sullo schermo

  public synchronized string ultimoThread() {  // fornisce il valore della variabile condivisa
    return this.ultimoTHREAD;
  }

  public synchronized void scrivi(string thread, string msg) {
    System.out.println(msg);
    this.ultimoTHREAD = thread;
  }

}
```