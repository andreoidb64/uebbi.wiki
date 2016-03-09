
### Patch per reboot.py

Per intenderci, è il comando che viene avviato dall’ultima icona in basso a destra del desktop di Uebbi.<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235412.jpg)<br>
Consente di attivare le seguenti opzioni, indispensabili per gli sviluppatori:<br>
– Telnet su porta 23 (quella standard)<br>
– FTP r/w su / (root)<br>
<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235425.jpg)
![](https://github.com/andreoidb64/img/blob/master/20160309_235439.jpg)
![](https://github.com/andreoidb64/img/blob/master/20160309_235452.jpg)


Naturalmente è da usare con criterio, ma permette agli sviluppatori di effettuare modifiche senza dover impazzire per rimuovere i blocchi che ne blindano le configurazioni.<br>



Una volta abilitata, usando FTP sarai in grado di modificare la password di root o quella di webby, semplicemente modificando le informazioni presenti in /root/etc/shadow<br>

Per farla semplice:<br>
Se ad esempio l’hash della password di root è XXXXXXXXXXX e quello della password di webby è YYYYYYYYYYY e tu, inoltre,<br>
<br>
1) Conosci la password di webby.<br>
2) Hai i privilegi di scrittura del file shadow.<br>
<br>
Allora ti basterà copiare l’hash della password che conosci in quella dell’utente di cui non conosci la password per fare login con il suo utente.<br>
<br>
Esempio:<br>
<br>
File /root/etc/shadow originale:<br>
`root:XXXXXXXXXXX:14582:0:99999:7:::`<br>
`webby:YYYYYYYYYYY:14582:0:99999:7:::`<br>
<br>
File /root/etc/shadow modificato:<br>
`root:YYYYYYYYYYY:14582:0:99999:7:::`<br>
`webby:YYYYYYYYYYY:14582:0:99999:7:::`<br>
<br>
Questo exploit, tipicamente, viene usato per resettare la password amministrativa di un sistema linux di cui hai perduto la password, usando un sistema di boot alternativo (maintenance boot).<br>
<br>
_**IMPORTANTE**_:<br>
Il file shadow è terminato con fine riga = LF<br>
Controlla che l’editor utilizzato non modifichi la terminazione con CR+LF<br>
Altrimenti nessuno potrà più usare telnet!
