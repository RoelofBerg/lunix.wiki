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

* Auf Target 'uname -r' eingeben
* Wir wollen den Kernel anpassen, zur Übung eine andere Ausgabe mit 'uname -r'. (Das ist außerdem guter Stil, wenn man den Kernel verändert.)

## Übungsschritte
* Eigenen kernel kompilieren (auf dem Host)

    cd ~/dev/linux_kernel

    ARCH=arm make udoo_neo_defconfig

    ARCH=arm make menuconfig

* Im Schritt "make menuconfig" verändern von CONFIG_LOCALVERSION unter General Setup -> Local version das Suffix "LUNIX" hinzufügen.

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make zImage -j4

Last line of output will be something like: Kernel: arch/arm/boot/zImage is ready

* Copy the new kernel (and modules and .dtb) onto the target

    scp ~/dev/linux_kernel/arch/arm/boot/zImage udooer@192.168.7.2:/home/udooer/

* On the TARGET (putty) execute: (HINT: Use the middle mouse button for pasting in Linux, and esp. in putty.)

    sudo mv /boot/zImage /boot/zImageBak

    sudo mv ~/zImage /boot/zImage

(Man kann alternativ per File Explorer kopieren, weil UdooNEO die Bootpartition als virtuellen USB-Stick anzeigt. Sync nicht vergessen)

* Reboot (Zum rebooten "sudo reboot" auf TARTET-Console eingeben, alternativ der Reset-Taster bei den LEDs)

* Nach dem Booten auf dem Target 'uname -r' eingeben -> Da müsste nun "LUNIX" auftauchen.

## Übung: Neuer Kernel bootet nicht

Angenommen der brandneue Kernel funktioniert gar nicht richtig, was macht man dann ? Schlimmstenfalls kann man im neuen Kernel mit scp (oder virtuellem USB-Stick) ja nicht mehr auf das Target bringen, z.B. wenn der Boot abstürzt und das Gerät nie mehr wieder erreichbar gemacht werden kann. (SD-Karte tauschen geht bei vielen Targets nicht, die den Speicher im Chip haben.)

* Verwendet den Bootloader, um den alten Kernel wieder zu booten. Prüft mit 'uname -r' dass nicht mehr "LUNIX" im Kernelnamen auftaucht.

Nun mit dem alten Kernel geht das Kommando "scp" auf jeden fall wieder und man kann einen reparierten Kernel aufspielen, ggf. Logfiles ansehen etc.

# Kernelmodule

Ein Linux-System besteht nicht nur aus dem Kernel, sondern auch aus zugehörigen Kernelmodulen und einem Device Tree. Neben dem Kernel (zImage) müssen wir die auch bauen. (Module nur, wenn man Module verwendet, man kann auch alles in zImage einkompillieren).

Bevor Ihr mit der Übung beginnt, "sudo reboot"ed Euer target und stellt mit "uname -r" sicher, dass LUNIX im Namen auftaucht. Falls nicht, habt Ihr eben "saveenv" verwendet, dann müsstet Ihr wieder den "/zImage" Kernel einstellen und noch mal "saveenv" aufrufen.

Auf dem Host:

    cd ~/dev/linux_kernel

* Step 1 (after zImage): Device Tree 

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make dtbs -j4

    scp ~/dev/linux_kernel/arch/arm/boot/dts/*.dtb udooer@192.168.7.2:/home/udooer/

* On the target (putty):

    sudo mkdir /boot/dtsBak

    sudo mv /boot/dts/*.dtb /boot/dtsBak/

    sudo mv ~/*.dtb /boot/dts/

    (Ignore "failed to preserver ownership" errors, we want this files to belong to root anyway.)

* Step 2 (after zImage): Kernel modules

    rm -rf ~/tmp

    mkdir ~/tmp

    ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- make firmware_install modules_install INSTALL_MOD_PATH=~/tmp

Remove unnecessary source code (on the target we won't need it, adjust the path if your name differs)
    
    cd ~/tmp/lib

    rm -rf /modules/3.14.56LUNIX-g45a88ad-dirty/source /modules/3.14.56LUNIX-g45a88ad-dirty/build

    scp -r ~/tmp/lib/* udooer@192.168.7.2:/home/udooer/

* On the target (putty):

    sudo mkdir /lib/firmware/3.14.56LUNIX-g45a88ad-dirty
    
    sudo mv ~/firmware/* /lib/firmware/3.14.56LUNIX-g45a88ad-dirty

    sudo mv ~/modules/* /lib/modules/

# Übung für zuhause

Ein Blick auf dem Target auf "ls /lib/modules/3.14.56LUNIX-g45a88ad-dirty" offenbart, dass viel zu viele Treiber in "make menuconfig" aktiviert waren. Je mehr Treiber man dort ausschaltet, desto kleiner wird der Modules-Folder und auch der Kernel (je nachdem, ob der Treiber mit "*" oder mit "M" in menuconfig konfiguriert ist".

* Vorsichtig sukzessive immer mehr Treiber in "make menuconfig" abschalten, booten, abschalten, booten.

Das kann die Bootzeit bis auf < 1s reduzieren.

Tip: Das Kopieren mit scp ins home und dann vom home nach /boot /lib kann man beim udooneo umgehen, inden man die virtuelle USB-Emulation verwendet. Dann reicht ein "install.sh" Script, um alles in einem Rutsch zu installieren.
