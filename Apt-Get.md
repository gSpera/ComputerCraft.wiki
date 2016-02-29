Apt-Get è un programma che permette di scaricare programmi da pastebin tramite gui/terminale
La particolarità di questo programma è l'utilizzo di repository online.

Il programma puo essere utilizzato sia tramite gui scrivendo nella shell
`apt-get`
o da terminale installando direttamente i programmi tramite
`apt-get install <NomeProgramma>`
le repository posso essere aggiunte tramite
`apt-get repository add <IndirizzoUrl>`
oppure tramite repo invece di repository
`apt-get repo add <IndirizzoUrl>`

si possono anche rimuvere le repository tramite
`apt-get repository remove <IndirizzoUrl>`
oppure tramite repo invece di repository
`apt-get repo add <IndirizzoUrl>`

P.s.:I tag <> servono per indicare cosa scrivere e vanno OMESSE
quindi andrebbe inserito
`apt-get repository add https://github.com/JackSpera/ComputerCraft`
 
Le pagine repository devo essere costituite così
`
RUNnome|abc123
ISTnome|abc123
`
Come funzione:
*Le prime tre lettere indicano la modalità:
**RUN indica che il file deve essere solamente eseguito ma non salvato(utile per installer)
**IST indica che il file deve essere salvato