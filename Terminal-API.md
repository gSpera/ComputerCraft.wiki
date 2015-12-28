#Con queste API puoi creare facilmente utili terminali come questo:<br>
![](http://i.imgur.com/RfK0hmD.png)

###Come fare:<br>
1. Scarichiamo le API eseguendo<br>
`pastebin get L3PhrK4x TerAPI`<br>
<br>
1. Creiamo il file che usfruirà delle API:<br>
`edit <nomeProgramma>`<br>
e scriviamo:<br>
<br>
`os.loadAPI("TerAPI")`<br>
`function worm() `<br>
&nbsp;&nbsp;&nbsp;`shell.run("worm")`<br>
`end`<br>
`function adventure()`<br>
&nbsp;&nbsp;&nbsp;`shell.run("adventure")`<br>
`end`<br>
<br>
`Termi=TerAPI.newTer(`<br>
`32768,`<br>
`1,`<br>
`{"Benvenuto Nel Terminale","Provami OS","Made by JS Corp"},`<br>
`{"Worm","Avventura","Esci"},`<br>
`{worm,adventure,CHIUDI}`<br>
`)`<br>
<br>
`TerAPI.loadTer(Termi)``<br>
<br>
Ora salviamo ed avviamo.Se non hai sbagliato niente dovrebbe funzionare,
###

###Come funziona:<br>
Ma come funziona??<br>
1. Alla linea 1 Carichiamo l'API TerAPI<br>
1. Poi decidiamo cosa dovrà fare ogni pulsante con delle funzioni.<br>
1.Grazie alle API creiamo il nuovo Terminale con <nomeTerminale>=TerAPI.newTer<br>
e gli diamo come argomenti:<br>
1 Colore del Testo<br>
2 Colore dello Sfondo<br>
3 Un Array contenente tutte le Intestazioni<br>
4 I nomi del pulsanti<br>
5 I nomi delle funzioni(nello stesso ordine dei pulsanti)<br>
###
Ora carichiamo il Terminale tramite:<br>
`TerAPI.loadTer(<nomeTerminale>)`<br>
###Nota Bene:<br>
la funzione CHIUDI è preinstallata<br>
e permette di chiudere il terminale<br>
<br>