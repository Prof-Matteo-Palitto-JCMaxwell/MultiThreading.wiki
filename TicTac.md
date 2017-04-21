## Descrizione
Implementa 2 threads che contano da 10 a 1.

Vuole mettere in evidenza come i due thread vengono eseguit contemporaneamente.

```

Main Thread iniziata...
<1> TIC: 10  <-- inizio thread TIC
<1> TIC: 9
<1> TIC: 8
<2> TAC: 10  <-- inizio thread TAC
<1> TIC: 7
<2> TAC: 9   <--+
<1> TIC: 6   <--+--- TIC e TAC threads sono eseguite contemporaneamente
<2> TAC: 8   <--+
<1> TIC: 5
<2> TAC: 7
Main Thread completata! tempo di esecuzione: 2357ms <-- MAIN thread termina
THREAD 2 e' stata interrotta! bye bye...  <-- thread TAC viene interrotta
<1> TIC: 4
<1> TIC: 3
<1> TIC: 2
<1> TIC: 1  <-- thread TIC termina normalmente
```