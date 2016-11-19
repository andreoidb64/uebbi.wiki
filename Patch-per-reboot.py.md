<b>AGGIORNAMENTO 2016-11-19:</b>
<br>La procedura descritta in "Patch per reboot.py" per accedere all'utenza amministrativa "root" di Uebbi è stata superata da una nuova, più pratica, procedura cgi-bin. Per applicarla, basta semplicemente:

1. Abilitare il servizio ftp e <u>sovrascriscrivere</u> il corrispondente file cgi-bin/run presente nel dispositivo (fw=2.2) con il file che potete scaricare da questo github in [cgi-bin/run](https://raw.githubusercontent.com/andreoidb64/uebbi/master/root_www_cgi-bin_run) (ricordate di fare una copia di backup del file originale, che vi servirà in seguito).
2. Collegarsi via web all'indirizzo http://192.168.169.170/cgi-bin/run?set_rpw=<i>BimBumBam</i><br>Ovviamente dovrete sostituire l'indirizzo IP del vostro dispostivo al posto di 192.168.169.170 e la vostra password di root al posto di <i>BimBumBam</i>.

La nuova password di root sarà ora BimBumBam e basterà collegarsi con "telnet  192.168.169.170  5116" per accedere con le credenziali root/BimBumBam.

<b>IMPORTANTE!!!</b>
<br>Questa modifica comporta che chiunque abbia accesso alla rete a cui è collegato il device possa modificare la password di root dello stesso semplicemente andando nella giusta pagina web.
<br>Ricordatevi dunque di ripristinare il file cgi-bin/run originale e di arrestare il servizio FTP una volta completata la modifica.
<br> Se condividete il computer con altri, ripulite la cache del del vostro browser, per evitare che altri possano leggere la password che avete usato semplicemente consultando la vostra history.
<br>Non abilitate sul vostro router port forward da internet verso il vostro Uebbi.
<br>
<br>Le tecniche descritte in "Patch per reboot.py", rimangono valide ed applicabili, ma hanno ora un significato principalmente divulgativo per coloro i quali fossero interessati ad aggiungere nuove funzionalità alla GUI.

***
## Patch per reboot.py

Per intenderci, è il comando che viene avviato dall’ultima icona in basso a destra del desktop di Uebbi.<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235412.jpg)<br>
Consente di attivare le seguenti opzioni, indispensabili per gli sviluppatori:<br>
– Telnet su porta 23 (quella standard)<br>
– FTP r/w su / (root)<br>
<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235425.jpg)<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235439.jpg)<br>
![](https://github.com/andreoidb64/img/blob/master/20160309_235452.jpg)<br>
<br>
Naturalmente è da usare con criterio, ma permette agli sviluppatori di effettuare modifiche senza dover impazzire per rimuovere i blocchi che ne blindano le configurazioni.<br>

Una volta abilitata, ad esempio, usando FTP sarai in grado di modificare la password di root o quella di webby, semplicemente modificando le informazioni presenti in /root/etc/shadow<br>

<u>Per farla semplice</u>:<br>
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
Il file shadow è terminato con fine riga = **LF**<br>
Controlla che l’editor utilizzato non modifichi la terminazione con **CR+LF**<br>
Altrimenti nessuno potrà più usare telnet!<br>
<br>
###Installazione della patch<br>
Per applicare questa patch, per prima cosa dovete estrarre dal file zip di aggiornamento di uebbi il file che si chiama "app.cramfs-milano" (si tratta di un file che contiene il filesystem delle applicazioni di uebbi).<br>
Le successive operazioni sono da eseguire su un **sistema Linux** con account root.<br><br>
Copiate il file nella vostra directory, ad esempio /root/uebbi e create una sottodirectory per il mount di "app.cramfs-milano".<br>

<br>`root@tnas:/tmp/uebbi#` **mkdir mountpoint**
<br>`root@tnas:/tmp/uebbi#` **ls -l**
<br>`total 19924`
<br>`-rw-r--r--    1 root     root      20402176 Oct 26 14:31 app.cramfs-milano`
<br>`drwxr-xr-x    2 root     root            40 Mar 10 00:20 mountpoint`
<br>`root@tnas:/tmp/uebbi#`
<br>`root@tnas:/tmp/uebbi#` **mount -o loop -t cramfs app.cramfs-milano mountpoint**

Spostatevi nella directory "mountpoint" e salvate i file presenti in un archivio TGZ con i seguenti comandi: <br>
<br>`root@tnas:/tmp/uebbi#` **cd mountpoint**
<br>`root@tnas:/tmp/uebbi/mountpoint#` **tar -czf ../app.cramfs-milano.tgz ./**
<br>
Create una nuova directory "myproject", spostatevi al suo interno e decomprimete qui l'archivio TGZ precedentemente creato.<br>

<br>`root@tnas:/tmp/uebbi/mountpoint/#` **cd ..**
<br>`root@tnas:/tmp/uebbi#` **mkdir myproject**
<br>`root@tnas:/tmp/uebbi#` **cd myproject**
<br>`root@tnas:/tmp/uebbi/myproject/#` **tar -xzf ../app.cramfs-milano.tgz ./**

Ora la directory "myproject" contiene una <u>copia scrivibile</u> del filesystem originale che potrete modificare a vostro piacimento :+1: <br>
Spostatevi nella directory "milano/app/reboot/" dove troverete il file "reboot.pyc" che è da sostituire con il file "reboot.py" presente in questo sito (https://github.com/andreoidb64/uebbi/archive/master.zip)<br>
NOTA: L'estensione del file nuovo è ".py" anzichè ".pyc" in quanto il file non è compilato, cosa che richiederebbe la stessa versione di Python 2.5.1 installata a bordo di uebbi e praticamente introvabile.<br> 
<br>`root@tnas:/tmp/uebbi/myproject#` **cd ./milano/app/reboot/**
<br>`root@tnas:/tmp/uebbi/myproject/milano/app/reboot#` **ls -l**
<br>`total 12`
<br>`-rw-r--r--    1 tnas     100            152 Jan  1  1970 __init__.pyc`
<br>`-rw-r--r--    1 tnas     100           5122 Jan  1  1970 reboot.pyc`
<br>`root@tnas:/tmp/uebbi/myproject/milano/app/reboot#` **rm reboot.pyc**
<br>`root@tnas:/tmp/uebbi/myproject/milano/app/reboot#` **cp /ZZZZ/YYYYreboot.py reboot.py**
<br>`root@tnas:/tmp/uebbi/myproject/milano/app/reboot#` **ls -l**
<br>`-rw-r--r--    1 tnas     100            152 Jan  1  1970 __init__.pyc`
<br>`-rwxr-xr-x    1 tnas     100           3709 Mar  9 01:32 reboot.py`

Dove "/ZZZZ/YYYYreboot.py" è il percorso in cui avete scaricato il file della patch.<br>
Ora dovete ricreare l'archivio del file "app.cramfs-milano" nel formato originale. Per farlo si usa il comando "mkfs.cramfs". Dovete ritornare alla radice del vostro progetto e dare i comandi:

<br>`root@tnas:/tmp/uebbi/myproject/milano/app/reboot#` **cd /tmp/uebbi**
<br>`root@tnas:/tmp/uebbi#` **umount /tmp/uebbi/app.cramfs-milano**
<br>`root@tnas:/tmp/uebbi#` **rm app.cramfs-milano**
<br>`root@tnas:/tmp/uebbi#` **mkfs.cramfs myproject/ app.cramfs-milano**

Infine non resta che sostituire il file "app.cramfs-milano" presente scheda SD che usate per l'aggiornamento del firmware, con il file che avete preparato e rifare l'aggiornamento del firmare procedendo nel solito modo.<br>
<br> The End