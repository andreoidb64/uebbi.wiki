# Uebbi (Webby) Firmware update da USB

Questo progetto nasce per superare i noti problemi di compatibilità di lettura dei supporti SD usati per fare l'aggiornamento del firmware di Uebbi (Webby).

Il sistema di avvio originale è il file Vmlinux.gz presente nel firmware “SFR Hubster” depannage.zip.
Diversamente dai sistemi di avvio tradizionali di Linux, che si basano su un bootloder con parametri di avvio configurabili che indicano, tra l'altro, il nome file del kernel e quello del filesystem root iniziale (initrd), nel nostro caso il bootloader non è configurabile e il file Vmlinux.gz contiene sia il kernel che il filesystem initrd.

Attualmente, in mancanza del codice sorgente del kernel, il procedimento per realizzare il boot da USB rimane un poco laborioso. L’ideale, per completare il lavoro, sarebbe di ricompilare il file kernel+initrd in un unico file Vmlinux.gz come nel firmware originale “SFR Hubster” o, meglio ancora, riuscire a realizzare un sistema di avvio tradizionale con  kernel e initrd su file.

Il progetto introduce anche alcune funzionalità importanti, sia per gli sviluppatori che per gli utilizzatori, che non erano presenti nella versione originale, tra cui:

- Debug log del sistema che esegue l'aggiornamento (dmesg, mount, partitions, ps ...)
- Controllo checksum preliminare del firmware: Evita di importare file corrotti.
- Modalità DRYRUN: Simula il processo di aggiornamento senza modificare nulla.
- Migliorata la messaggistica e controllo errori del processo di aggiornamento.

Il processo che esegue l'aggiornamento (update.sh) è stato completamente riscritto ed è ora molto più semplice da modificare e da mantenere.

## Preparazione del supporto USB

Per prima cosa, bisogna creare due partizioni su una chiavetta USB. Per farlo, bisogna necessariamente utilizzare un sistema linux, dal momento che Windows non gestisce questo tipo di partizionamento.
La prima partizione dev'essere una normale partizione DOS, mentre una seconda partizione linux (id=83) va preparata per ospitare il filesystem ext2 del sistema operativo di avvio che occupa circa 50MB.

Il comando linux da usare per creare le partizioni è "fdisk /dev/sd**X**" dove, al posto della **X** dovete mettere la lettera con cui è stata riconosciuta la chiavetta.
ATTENZIONE: Il comando cancellerà i dati presenti sul supporto e, <u>se sbagliate lettera rischiate di perdere i dati dell'hard disk!</u>

Non sto a spiegare per filo e per segno come funziona il comando "fdisk". Per i meno esperti, mi limito a dire che, una volta avviato, propone una scelta dei comandi con cui procedere al partizionamento del dispositivo di storage.

I comandi principali sono:
- **m** per l'help
- **p** visualizza lo stato delle partizioni impostate
- **d** cancella una partizione
- **n** crea una partizione
- **t** modifica il tipo della partizione (id)
- **a** imposta la partizione attiva (bootable)
- **q** abbandona senza modificare
- **w** scrive le modifiche e chiude il programma

Alla fine del procedimento, e prima di confermare le modifiche con w, il comando **p** dovrebbe stampare un risultato tipo:
<br>`Command (m for help): p`
<br>`Disk /dev/sdb: 4009 MB, 4009754624 bytes`
<br>`124 heads, 62 sectors/track, 1018 cylinders`
<br>`Units = cylinders of 7688 * 512 = 3936256 bytes`
<br>`Device....Boot......Start.........End .... Blocks Id System`
<br>`/dev/sdb1 * ........... 1 ....... 916 ... 3521073 6 FAT16`
<br>`/dev/sdb2 ........... 917 ....... 932 ..... 61504 83 Linux`

I numeri di settori, tracce, cilindri e size ovviamente variano a seconda del dispositivo che state usando (4GB nel nostro caso) mentre il numero della partizione (/dev/sdX**N**), Id e boot flag **devono** corrispondere.

Ora che abbiamo creato le partizioni, dobbiamo formattarle in modo opportuno con il comando "mkfs".<br>
ATTENZIONE: Anche questo comando cancella i dati presenti sul supporto e, <u>se sbagliate lettera rischiate di perdere i dati dell'hard disk!</u>

Nel nostro caso, per la partizione 1 il comando è:
<br>`root@box:/home/tc#` **mkfs.vfat /dev/sdb1**

Mentre, per la partizione 2 il comando è:
<br>`root@box:/home/tc#` <b>mkfs.ext2 /dev/sdb1</b>

A questo punto potete procedere in due modi:

1. Se siete interessati a conoscere tutti i dettagli di come funziona il boot da USB per Uebbi, leggetevi il resto della guida e, eventualmente, provate anche voi ad eseguire tutti i passaggi.

2. Se invece non ve ne importa nulla di come funziona ma volete lo stesso fare l'aggiornamento del firmare da USB, allora dovete solamente scaricare il file USBFirmwareUpdate.zip (diviso in due parti [USBFirmwareUpdate.zip.001](https://raw.githubusercontent.com/andreoidb64/uebbi/master/USBFirmwareUpdate.zip.001) e [USBFirmwareUpdate.zip.002](https://raw.githubusercontent.com/andreoidb64/uebbi/master/USBFirmwareUpdate.zip.002)) da https://github.com/andreoidb64/uebbi/ e seguire le istruzioni presenti nel file SETUP.txt contenuto all'interno dello zip.


... continua