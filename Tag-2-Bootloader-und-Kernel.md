Zu Beginn ein Foliensatz über Linux.

# Bootloader

Übung: Beim Start mit Tastendruck auf RS-232 das Booten unterbrechen
* help
* printenv
* setenv
* saveenv

Übung: Baudrate der RS-232 Konsole ändern.

# Filesystem

http://www.tldp.org/LDP/Linux-Filesystem-Hierarchy/html/

* Übung: Wo sind die Kernelmodule ?
* Übung: Wo sind die Konfigurationsdateien ?
* Übung: Was ist so besonders an den Ordnern /proc und /sys ?

# Kernel

* Auf Target 'uname' eingeben
* Wir wollen den Kernel anpassen, zur Übung eine andere Ausgabe mit 'uname'. (Das ist außerdem guter Stil, wenn man den Kernel verändert.)

## Übungsschritte
* Eigenen kernel kompilieren
* Im Schritt "make menuconfig" verändern von CONFIG_LOCALVERSION unter General Setup -> Local version das Suffix "LUNIX" hinzufügen.
* Dann diesen Kernel auf's Target installieren und nochmal booten
* Nach dem Booten auf dem Target 'uname' eingeben -> Da müsste nun "LUNIX" auftauchen.

## Quellen:

The sources are already present on your VMWare image in ~/kernel/udooneo-dev/linux-kernel.
(In case you don't use the VMWare image, install Ubuntu 14.04 or 15.4 and follow http://www.udoo.org/docs-neo/Kernel_Hacking/Get_the_sources.html)

Then to build the kernel and the kernel-modules follow the instructions from:
* http://www.udoo.org/docs-neo/Advanced_Topics/Compile_Linux_Kernel.html

Last line of output will be something like:
* Kernel: arch/arm/boot/zImage is ready

Afterwards rename the file zImage to zImage2 

* cd arch/arm/boot
* mv zImage zImage2

and copy the file zImage to the UDOO board. You can do this by connecting the UDOO board by USB, then the file-explorer shows the UDOOs filesystem, as if it was an USB-stick, then just DragNDrop the file to the target :) (Linux has allredy all drivers, Windows not, see elsewhere in this wiki). Don't forget the 'sync' command to flush the filesystem buffers.

Connect the UART-Converter and open a serial console. Interrupt booting by pressing a key, the U-Boot console shows up, there enter:
* setenv image /zImage2
* boot

Now you new kernel boots. If there's an error, don't worry, just reboot and the original image zImage will boot up, allowing you to access the file-explorer again. However, when the kernel is ok, I suggest to use the command 'saveenv' to define the new kernel as the permanent boot default.

Check on the target that your new kernel is active:

* uname -r

Don't forget to also copy the modules, but this is part of a future exercise :)
