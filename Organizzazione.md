* Componenti

Elvis Nazifi (163666):  Backend developer

Programmatore  Y     :  Backend developer

Programmatore  X     :  Frontend developer

Programmatore  Z     :  Frontend developer

* Release e stories

Due Release, la prima dovrà far vedere solo le funzioni basi login utente, login amministratore, inserisci nota.
La seconda release implementerà la funzione di invio mail a tutti gli amministratori o i delegati alla lettura delle note anonime, poi si implementerà la pagina di visualizzazione per amministratori di tutte le note, e lo sviluppo finale della UI.

* Comunicazione

Utilizzo di un gruppo Slack per la comunicazione tra i vari componenti del progetto, slack permette di avere una storicità dei fili inviati, e messaggi relativi al progetto.

* Branching strategy

Si è pensato che io sviluppo in primis su master, la pagina index alla quale accedere al server con google gmail, fatto ciò il programmatore y crea un branch login, e sviluppa il sistema di login, io nel branch devfunz creo il sistema di inserimento note e i file html ed ejs di risposta, e poi il programmatore x apre un nuovo brach frontdev, per poi creare UI.
Una volta finita questa fase si si fa una merge su master di tutte e tre, per creare la prima release, poi si dirama il progetto di nuovo in 3 parti e si implementano le ultime funzioni, io creo la pagina di visualizzazione note ed invio email per amministratori, Y vede se è necessario implementare un db per il salvataggio di tutti i file o utilizzare file XML, X continua la sviluppo del UI, per arrivare alla 2 release. In fine in programmatore Z implementa dei test con jade, per trovare possibili errori da correggere ecc...

https://waffle.io/Elvisnando/progetto

