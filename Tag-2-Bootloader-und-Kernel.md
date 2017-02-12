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

    cd ~/dev/linux_kernel

    ARCH=arm make udoo_neo_defconfig

    ARCH=arm make menuconfig

* Im Schritt "make menuconfig" verändern von CONFIG_LOCALVERSION unter General Setup -> Local version das Suffix "LUNIX" hinzufügen.

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make zImage -j4

Last line of output will be something like: Kernel: arch/arm/boot/zImage is ready

We also need to build compatible device tree and module files

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make dtbs -j4

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make modules -j4

* Copy the new kernel (and modules and .dtb) onto the target

    scp ~/dev/linux_kernel/arch/arm/boot/zImage root@192.168.7.2:/boot/zImage

    Passwort: ubuntu

    (Man kann alternativ die SD-Karte an den PC anschließen und per File Explorer kopieren)

    sync

    (Zum rebooten "sudo reboot" auf TARTET-Console eingeben, alternativ der Reset-Taster bei den LEDs)

* Nach dem Booten auf dem Target 'uname' eingeben -> Da müsste nun "LUNIX" auftauchen.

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
