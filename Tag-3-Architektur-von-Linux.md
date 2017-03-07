# Teil 1

Beamer-Präsentation der Architektur von Linux

# Teil 2: Kommunikation zwischen User- und Kernelspace

Ultraschallsensor aus dem Userspace abfragen.

## Quellen:

Ultraschallsensor: http://www.micropik.com/PDF/HCSR04.pdf

Tongeber aus Amazon: " Nach etwas Recherche zum Beseitigen der Zweifel an meinen Fähigkeiten, habe ich das Modul einfach mal "anders herum" gepolt: 1) "-" des Moduls an den Signalausgang des Arduinos (Lautstärkeregelung über Analg-Pin nicht möglich!!!) 2) mittleren Pin an Dauerplus "+5V" des Arduinos 3) und "S" des Moduls an "GND" des Arduinos ...und siehe da, auf einmal kam der Ton. "

Ref Link: http://falsinsoft.blogspot.de/2012/11/access-gpio-from-linux-user-space.html

Example Code: http://www.udoo.org/docs-neo/Hardware_&_Accessories/GPIO.html

shell commands für gpio25 (Pin 24):

Gpio25 definieren:

echo 25 >/sys/class/gpio/export

danach existiert Verzeichnis /sys/class/gpio/gpio25

Richtung festlegen:

echo out >/sys/class/gpio/gpio25/direction

Mit 1 ein- mit 0 ausschalten:

echo 1 >/sys/class/gpio/gpio25/value

echo 0 >/sys/class/gpio/gpio25/value

## Zusatzaufgabe:

Die Echo-Kommandos durch ein C-Programm ersetzen.

Auf dem Host:

> cd ~/dev/lunix/morse

Aufgabe: Im Quellcode von morse.c GPIO auf Nummer 25 anpassen, dann morsen ...

> arm-linux-gnueabihf-gcc morse.c

> scp a.out udooer@192.168.7.2:/home/udooer/

(Bei Fehler "host changed" oder so, einfach sudo für scp verwenden als override.)

(Bei Connection-Fehler, "ifconfig" auf target eingeben. Erscheint "127.0.0.1" ist noch der Testkernel aktiv. Mit auf Target "cd /boot" und "cp zImageBak zImage" kann man den Originalkernen wieder aktivieren. Danach noch mal die GPIO-Richtung initialisieren, wie ganz oben beschrieben.)

Dann auf Target starten:

> ./a.out
