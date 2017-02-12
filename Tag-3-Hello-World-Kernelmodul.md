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

# Übung: Eigenes Kernelmodul

    cd ~/dev/lunix/hellokm

    Mal die Datei "Makefile" ansehen. Dieses Makefile hat eine spezielle (pragmatische, proprietäre) Syntax.

    make modules

    ls

-> Nun sollte lunix.ko zu sehen sein, das ist unser Kernelmodul

    scp lunix.ko udooer@192.168.7.2:/home/udooer/

Auf Target:

    sudo insmod ~/lunix.ko

-> Nun wurde unser Kernelmodul (hoffentlich) geladen. Prüfen mit:

    dmesg

Erwartet wird Meldung: module chardrv being loaded, darunter die major und minor nummer des Treibers.

    lsmod | grep lunix

# Übung für zuhause

Ein Blick auf dem Target auf "ls /lib/modules/3.14.56LUNIX-g45a88ad-dirty" offenbart, dass viel zu viele Treiber in "make menuconfig" aktiviert waren. Je mehr Treiber man dort ausschaltet, desto kleiner wird der Modules-Folder und auch der Kernel (je nachdem, ob der Treiber mit "*" oder mit "M" in menuconfig konfiguriert ist".

* Vorsichtig sukzessive immer mehr Treiber in "make menuconfig" abschalten, booten, abschalten, booten.

Das kann die Bootzeit bis auf < 1s reduzieren.

Tip: Das Kopieren mit scp ins home und dann vom home nach /boot /lib kann man beim udooneo umgehen, inden man die virtuelle USB-Emulation verwendet. Dann reicht ein "install.sh" Script, um alles in einem Rutsch zu installieren.
