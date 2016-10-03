Volevo sostituire una vecchia radio-cd con un Uebbi ma proprio non voglio rinunciare alla funzione di lettore CDROM e allora mi sono chiesto: Ma se usassi un lettore cd USB, funzionerebbe?

La prima prova che ho fatto, ispirandomi a Homer Simpson, è stata quella di attaccare il lettore alla presa USB e di schiacciare tutti i tasti della GUI per vedere se, da qualche parte, comparisse qualcosa con su scritto CDROM.
<br>Niente. Evidentemente, gli sviluppatori di Uebbi non hanno pensato a Homer quando lo hanno progettato (sigh!).

Cerchiamo di capire qualcosa di più collegandoci con una sessione telnet per vedere cosa succede quando si collega un CDROM.<br>
<pre>
# dmesg
.
..
...
usb 1-1: new high speed USB device using au1xxx-ehci and address 4
usb 1-1: configuration #1 chosen from 1 choice
scsi2 : SCSI emulation for USB Mass Storage devices
usb-storage: device found at 4
usb-storage: waiting for device to settle before scanning
usb-storage: device scan complete
scsi 2:0:0:0: CD-ROM            HL-DT-ST DVDRAM GU40N     RR01 PQ: 0 ANSI: 0
scsi 2:0:0:0: Attached scsi generic sg0 type 5
</pre>
Con il comando "dmesg" vediamo che il riconoscimento automatico dei dispositivi ha fatto il suo dovere riconoscendo la nuova risorsa tra i dispositivi di storage. Infatti:
<pre>
# cat  /proc/scsi/scsi
Attached devices:
Host: scsi2 Channel: 00 Id: 00 Lun: 00
  Vendor: HL-DT-ST Model: DVDRAM GU40N     Rev: RR01
  Type:   CD-ROM                           ANSI  SCSI revision: 00
</pre>
Eccolo qui nell'elenco dei dispositivi SCSI.
<pre>
# ls -altr /dev
..
...
crw-rw----    1 root     root     253,   5 Sep 24 00:19 usbdev1.4_ep81
crw-rw----    1 root     root     253,   6 Sep 24 00:19 usbdev1.4_ep02
crw-rw----    1 root     root     253,   4 Sep 24 00:19 usbdev1.4_ep00
crw-rw----    1 root     root     189,   3 Sep 24 00:19 usbdev1.4
crw-rw----    1 root     root     189,   3 Sep 24 00:19 1-1
crw-rw----    1 root     root      21,   0 Sep 24 00:20 sg0
...
..
</pre>
... e anche come "sg0" nel filesystem /dev.

Ora però, se guardiamo nell'elenco dei filesystems supportati:
<pre>
# cat /proc/filesystems
nodev	sysfs
nodev	rootfs
nodev	bdev
nodev	proc
nodev	binfmt_misc
nodev	sockfs
nodev	usbfs
nodev	pipefs
nodev	anon_inodefs
nodev	futexfs
nodev	tmpfs
nodev	configfs
nodev	devpts
		ext3
		ext2
		cramfs
nodev	ramfs
		msdos
		vfat
nodev	nfs
nodev	jffs2
		yaffs
		yaffs2
nodev	rpc_pipefs
</pre>
vediamo che manca "iso9660".

Se andiamo a guardare nelle opzioni con cui è stato compilato il kernel, circa alla riga 1000, troviamo:
<pre>
#
# CD-ROM/DVD Filesystems
#
CONFIG_ISO9660_FS=m
CONFIG_JOLIET=y
CONFIG_ZISOFS=y
CONFIG_UDF_FS=m
CONFIG_UDF_NLS=y

#
# DOS/FAT/NT Filesystems
#
CONFIG_FAT_FS=y
CONFIG_MSDOS_FS=y
CONFIG_VFAT_FS=y
CONFIG_FAT_DEFAULT_CODEPAGE=949
CONFIG_FAT_DEFAULT_IOCHARSET="utf8"
# CONFIG_NTFS_FS is not set
</pre>

Dovrebbe dunque essere possibile aggiungere come modulo iso9660 ma, purtroppo, non esiste traccia di un file "isofs.ko" nel filesystem da aggiungere con insmod.
<pre>
# find / |grep \.ko$
/lib/modules/2.6.24/8711.ko
/lib/modules/2.6.24/sdio_au1xxxhcd.ko
/lib/modules/2.6.24/sdio_busdriver.ko
/lib/modules/2.6.24/sdio_lib.ko
/root/DEBUG/milano/locale/ko
</pre>

Non sono un esperto in materia ma immagino che si potrebbe provare a compilare il modulo da aggiungere.<br>
Come noto, i sorgenti del kernel linux di uebbi non si trovano, ma ho visto che si trovano quelli per architettura MIPS in  https://www.linux-mips.org/pub/linux/mips/kernel/v2.6/

... io per ora mi fermo qui ...





