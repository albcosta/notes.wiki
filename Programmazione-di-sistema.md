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

Per sviluppare un programma che s’interfacci direttamente con il sistema operativo occorre conoscere le API da chiamare, quindi definire le funzioni e tipi dei parametri, e bisogna conoscere le convenzioni generali definite dal sistema operativo.

## Handle e File Descriptor
### File descriptor
Nei sistemi operativi Unix, un file descriptor è un numero intero non negativo che rappresenta un file, una pipe o un socket aperto da un processo e sul quale il processo può effettuare operazioni di input/output.
### File handler
I file handler sono puntatori a strutture dati che contengono una serie di informazioni, tra cui anche i file descriptor.

## Gestione degli errori
Le API invocate possono avere successo oppure fallire, quindi bisogna sempre verificare l’esito e adottare una strategia adeguata.
### WINDOWS
Una volta appurato che si è verificato un errore, è possibile chiamare la funzione DWORD **GetLastError()** che restituisce un intero a 32 bit contenente il codice di errore, che può essere tradotto attraverso la utility di VisualStudio ErrorLookup oppure chiamando la funzione **FormatMessage(…)**. Bisogna fare attenzione al fatto che la funzione GetLastError() restituisce solo l’ultimo errore verificatosi, quindi se si sono verificati più errori a catena, questi vengono persi. Per questo motivo bisogna chiamare la funzione il prima possibile. 

### LINUX
Il modo con cui un’API indica il fallimento della richiesta varia: di solito un valore pari a **-1** indica il fallimento, ma è bene consultare la documentazione online. Si accede al codice di errore ispezionando il contenuto della pseudo-variabile globale **errno **(che come nel caso precedente viene sovrascritta se verifichino altri errori:

#define errno(*__errno_location()).

## Uso di stringhe
La codifica e gestione del testo è un argomento molto più complesso di quanto possa sembrare. La rappresentazione dei caratteri a 8 bit (char) è insufficiente per la maggior parte degli alfabeti; per questo il consorzio Unicode ha definito una rappresentazione standard che prevede alcuni milioni di simboli rappresentati da numeri interi, la cui codifica richiede almeno 21 bit. Le rappresentazioni possibili sono:
* UTF-32 in cui ogni simbolo occupa 32 bit
* UTF-16 in cui un simbolo può occupare una o due parole da 16 bit
* UTF-8 in cui un simbolo può occupare da una a quattro parole di 8 bit

### WINDOWS
Ci sono due tipi base:
* char: 8 bit, codifica ASCII estesa
* wchar_t: 16 bit, codifica Unicode troncata
In più abbiamo il tipo generico TCHAR definito nel file <tchar.h>

### LINUX
Per default il compilatore GCC codifica eventuali caratteri non-ASCII con la codifica UTF-8: poiché la stringa che ne deriva termina correttamente con \O , questo non crea problemi al kernel

# Il modello di esecuzione
## Modello di esecuzione di un programma
Ogni linguaggio di programmazione propone uno specifico modello di esecuzione, cioè l’insieme di comportamenti attuati dall’elaboratore a fronte dei costrutti di alto livello del linguaggio. Questo modello non corrisponde del tutto a un dispositivo reale, ma è una sua astrazione e occorre perciò introdurre uno strato di adattamento che implementi il modello nei termini offerti dal dispositivo soggiacente. 

Questo compito è svolto dal **compilatore** che effettua una traduzione programma-dispositivo in parte riscrivendo il linguaggio in istruzioni più semplici (**codice macchina**), e in parte avvalendosi di una libreria di esecuzione. Questo comportamento è presente in tutti gli eseguibili, indipendentemente dal programma scelto.
Le librerie di esecuzione offrono agli applicativi meccanismi di base per il loro funzionamento attraverso due insiemi di
funzioni, uno invisibile al programmatore, l’altro a supporto delle astrazioni del linguaggio di programmazione (ad esempio la malloc in C).

Il modello di esecuzione nei linguaggi C e C++ fa diverse assunzioni:
* I programmi sono pensati come se fossero gli unici utilizzatori di un elaboratore, completamente dedicato a loro (principio di isolamento). Le eventuali interazioni si riducono al più all’uso di risorse persistenti, come il file system.
* Il programma assume di poter accedere a qualsiasi indirizzo di memoria nel quale scrivere o leggere dati o eseguire codice macchina.
* Un programma è formato da un insieme di istruzioni eseguite, una per volta, nell’ordine indicato dal programmatore. Non ci sono limiti sulle istruzioni da eseguire, sul tempo richiesto e sulla memoria necessaria.
* Il programma è costituito da un flusso di esecuzione il cui punto di partenza è predefinito. Nel linguaggio C, si tratta della funzione main(), mentre in C++ si tratta dei costruttori delle variabili globali.
* Una struttura a pila, lo stack, permette di gestire chiamate annidate tra funzioni. E’ supportata la ricorsione, l’uso di variabili locali e in C++ viene supportata anche la gestione strutturata delle eccezioni.
* A partire dallo standard ISO/IEC 9899:2011 in un programma possono essere attivati diversi flussi di esecuzione (tanti quanti sono i core) eseguiti parallelamente al primo e dotati ciascuno di un proprio stack.



