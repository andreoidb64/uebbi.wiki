# Uebbi (Webby) Firmware update da USB

Questo progetto nasce per superare i noti problemi di compatibilità di lettura dei supporti SD usati per fare l'aggiornamento del firmware di Uebbi (Webby).

Il sistema di avvio originale è il file Vmlinux.gz presente nel firmware “SFR Hubster” depannage.zip.
Diversamente dai sistemi di avvio tradizionali di Linux, che si basano su un bootloder con dei parametri di avvio configurabili che indicano, tra l'altro, il nome file del kernel e quello del filesystem root iniziale (initrd), nel nostro caso il bootloader non è configurabile e il file Vmlinux.gz contiene sia il kernel che il filesystem initrd.

Attualmente, in mancanza del codice sorgente del kernel, il procedimento per realizzare il boot da USB rimane un poco laborioso. L’ideale, per completare il lavoro, sarebbe di ricompilare il file kernel+initrd in un unico file Vmlinux.gz come nel firmware originale “SFR Hubster” o, meglio ancora, riuscire a realizzare un sistema di avvio tradizionale con  kernel e initrd su file.

Il progetto introduce anche alcune funzionalità importanti, sia per gli sviluppatori che per gli utilizzatori, non erano presenti nella versione originale, tra cui:

- Debug log del sistema che esegue l'aggiornamento (dmesg, mount, partitions, ps ...)
- Controllo checksum preliminare del firmware: Evita di importare file corrotti.
- Modalità DRYRUN: Simula il processo di aggiornamento senza modificare nulla.
- Migliorata la messaggistica e controllo errori del processo di aggiornamento.

Il processo che esegue l'aggiornamento (update.sh) è stato completamente riscritto ed è ora molto più semplice da modificare e da mantenere.

## Preparazione del supporto USB

Per prima cosa, bisogna creare due partizioni su una chiavetta USB. Per farlo, bisogna necessariamente utilizzare un sistema linux, dal momento che Windows non gestisce questo tipo di partizionamento.
La prima partizione dev'essere una normale partizione DOS, mentre una seconda partizione linux (id=83) va preparata per ospitare il filesystem ext2 del sistema operativo di avvio che occupa circa 50MB.

Il comando linux da usare per creare le partizioni è "fdisk /dev/sd*X*" dove, al posto della *X* dovete mettere la lettera con cui è stata riconosciuta la chiavetta. Credo sia superfluo dire che il comando cancellerà i dati presenti sul supporto e che se sbagliate lettera rischiate di fumarvi i dati dell'hard disk!

... Continua




