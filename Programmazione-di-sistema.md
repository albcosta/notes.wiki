# Introduzione
## API e ABI
### Application Programming Interface - API
Funzioni e strutture dati che sono offerte al programmatore per ottenere l’accesso ai servizi offerti dal sistema sottostante.
### Application Binary Interface - ABI
Definiscono quale formato deve avere un prodotto software per essere compatibile con il S.O. ed a quali convenzioni deve sottostare. Le ABI sono supportate dagli strumenti che compongono la toolchain, cioè l’insieme di tools che supportano lo sviluppo di un prodotto:
* Compilatore: traduce una serie di istruzioni scritte in un linguaggio di programmazione (codice sorgente) in istruzioni di un altro linguaggio (codice oggetto).
* Linker: effettua il collegamento tra programma oggetto e librerie del linguaggio necessarie per l’esecuzione del programma.
* Debugger: software per l’analisi e l’eliminazione dei bug.
* Profiler: permette un analisi del programma a fine statistico (istruzioni usate, uso della memoria, tempo di esecuzione).
* Inspector: ambiente che osserva quali istruzioni sono eseguite, in che modo, e notifica se c’è qualche problema.

Per sviluppare un programma che s’interfacci direttamente con il sistema operativo occorre conoscere
le API da chiamare, quindi definire le funzioni e tipi dei parametri, e bisogna conoscere le convenzioni
generali definite dal sistema operativo.
