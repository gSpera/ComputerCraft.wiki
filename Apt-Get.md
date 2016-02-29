Apt-Get è un programma che permette di scaricare programmi da pastebin tramite gui/terminale<br>
La particolarità di questo programma è l'utilizzo di repository online.<br>
<br>
Il programma puo essere utilizzato sia tramite gui scrivendo nella shell<br>
`apt-get`<br>
o da terminale installando direttamente i programmi tramite<br>
`apt-get install <NomeProgramma>`<br>
le repository posso essere aggiunte tramite<br>
`apt-get repository add <IndirizzoUrl>`<br>
oppure tramite repo invece di repository<br>
`apt-get repo add <IndirizzoUrl>`<br>
<br>
Si possono anche rimuvere le repository tramite<br>
`apt-get repository remove <IndirizzoUrl>`<br>
oppure tramite repo invece di repository<br>
`apt-get repo add <IndirizzoUrl>`<br>
<br>
P.s.:I tag <> servono per indicare cosa scrivere e vanno OMESSE<br>
quindi andrebbe inserito<br>
`apt-get repository add https://github.com/JackSpera/ComputerCraft`<br>
 <br>
Le pagine repository devo essere costituite così<br>
`
RUNnome|abc123 <br>
ISTnome|abc123
`<br>
Come funzione:<br>
*Le prime tre lettere indicano la modalità:<br>
**RUN indica che il file deve essere solamente eseguito ma non salvato(utile per installer)<br>
**IST indica che il file deve essere salvato<br>