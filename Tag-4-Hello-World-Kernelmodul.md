# Kernelmodule

Ein Linux-System besteht nicht nur aus dem Kernel, sondern auch aus zugehörigen Kernelmodulen und einem Device Tree. Neben dem Kernel (zImage) müssen wir die auch bauen. (Module nur, wenn man Module verwendet, man kann auch alles in zImage einkompillieren).

Bevor Ihr mit der Übung beginnt, "sudo reboot"ed Euer target und stellt mit "uname -r" sicher, dass LUNIX im Namen auftaucht. Falls nicht, habt Ihr am Vortag "saveenv" verwendet, dann müsstet Ihr wieder den "/zImage" Kernel einstellen und noch mal "saveenv" aufrufen.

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

    sudo rm -f modules/3.14.56Lunix-g45a88ad-dirty/source modules/3.14.56Lunix-g45a88ad-dirty/build

    scp -r ~/tmp/lib/* udooer@192.168.7.2:/home/udooer/

* On the target (putty):

    sudo mkdir /lib/firmware/3.14.56LUNIX-g45a88ad-dirty
    
    sudo mv ~/firmware/* /lib/firmware/3.14.56LUNIX-g45a88ad-dirty

    sudo mv ~/modules/* /lib/modules/

Dann "sudo reboot" und man hat sauber Kernel (zImage), Device Tree (.dtb) und die Module aus dem eigenen Kompilat verwendet. Den Namen vom Kernel (zImage) und vom Device Tree (.dtb File) kann man übrigens im Bootloader anpassen. Insbesondere die Anpassbarkeit des .dtb Files (das u.A. hardwareadressen/-layouts und Konstanten, wie z.B. die CPU-Clockspeed enthält) ist praktisch, wenn man mehrere Hardwareversionen mit derselben Firmware betreiben möchte.

# Eigenes Kernelmodul

    cd ~/dev/lunix/hellokm

    Mal die Datei "Makefile" ansehen. Dieses Makefile hat eine spezielle (pragmatische, proprietäre) Syntax.

    make modules

    ls

-> Nun sollte lunix.ko zu sehen sein, das ist unser Kernelmodul

    scp lunix.ko udooer@192.168.7.2:/home/udooer/

Auf dem Target (putty):

    sudo insmod ~/lunix.ko

-> Nun wurde unser Kernelmodul (hoffentlich) geladen. Prüfen mit:

    dmesg

Erwartet wird Meldung: "module chardrv being loaded" (siehe Quellcode), darunter die major und minor Nummer der Treiberinstanz. Man sieht den Treiber auch mit:

    lsmod | grep lunix

Nun haben wir ein Character-Device als Treiber angelegt, doch können nichts dorthin senden.

    ls -l /dev

Man sieht die major/minor Nummern der geladenen Treiber :) Aber unser Treiber fehlt :( Angenommen, dmesg hatte uns die major 247 gezeigt (man kann Nummern auch statisch einkompilieren, aber dynamisch ist sauberer):

    ls -l /dev | grep 247

Dafür müssen wir es ins Filesystem einhängen, das geht mit dem Befehl "mknod". BITTE DIE IN DMESG GEFUNDENE NUMMER VERWENDEN. 

    sudo mknod -m 666 /dev/lunix c 247 0

Mit -m werden die Zugriffsrechte definiert (wie bei chmod, sichtbar mit ls -l /dev), c bedeutet character device (statt block device) und 247 ist die Major, 0 die Minor number

Den Namen "lunix" haben wir hier frei gewählt, man kann den Treiber unter beliebigem Namen anlagen. Hinweis: Man kann einen Treiber auch gleich so programmieren, dass mknod entfällt (automatisches sich-selber-einhängen).

    ls /dev/

Nun sieht man den lunix-Treiber und kann davon Daten abrufen:

    cat /dev/lunix

Ta da -> Wir sehen "Hello World"

Diese Zeile bewirkt, dass die Funktion my_read() aufgerufen wird (bitte Quellcode noch mal ansehen) und darin ist der Code, der "Hello World" vom Treiber an die Shell zurückgibt. Mit 'dmesg' sieht man dann die Ausgaben "In chardrv read routine." etc. (wie im Quellcode geschrieben).

## Bonus-Übung

Den String "Hello World" ändern.

* Aufräumen

    sudo rmmod ~/lunix-ko
    sudo rm /dev/lunix

* Ändert den String in output[] von "Hello World", auf "Lunix Rocks", kompilliert und übertragt das .ko File. Dann wieder insmod und mknod wie oben aufrufen.

    cat /dev/lunix

Nun müsstet Ihr "Lunix Rocks" sehen :)

So kommuniziert Userland mit Kernel. Man kann auch my_write(), my_seek() etc. anlegen, um in beide Richtungen kommunizieren zu können. 

# Übungen für zuhause

## Übung 1: Modul in Linux Sourctee und "make menuconfig" einhängen

Man kann das eigene Modul auch in den Standard Sourcetree einfügen und über "make menuconfig" konfigurierbar machen. Das nennt sich dann "kernel patch". Wird ein "kernel patch" contributed und von Linus Torwalds akzeptiert, hat man Linux (also den Linux-Kernel) erweitert.

* Schritt 1: Das Hello-Modul in /dev/linux_kernel an der richtigen Stelle einfügen und verbinden.

* Schritt 2: "make menuconfig" ist sehr einfach erweiterbar, als Ergebnis bekommt man eine Kompilezeitkonstante, die man in der eigenen Software später verwenden kann.

## Übung 2: Bootzeit beschleunigen

Ein Blick auf dem Target auf "ls /lib/modules/3.14.56LUNIX-g45a88ad-dirty" offenbart, dass viel zu viele Treiber in "make menuconfig" aktiviert waren. Je mehr Treiber man dort ausschaltet, desto kleiner wird der Modules-Folder und auch der Kernel (je nachdem, ob der Treiber mit "*" oder mit "M" in menuconfig konfiguriert ist".

* Vorsichtig sukzessive immer mehr Treiber in "make menuconfig" abschalten, booten, abschalten, booten.

Das kann die Bootzeit bis auf < 1s reduzieren.

Tip: Das Kopieren mit scp ins home und dann vom home nach /boot /lib kann man beim udooneo umgehen, inden man die virtuelle USB-Emulation verwendet. Dann reicht ein "install.sh" Script, um alles in einem Rutsch zu installieren.
