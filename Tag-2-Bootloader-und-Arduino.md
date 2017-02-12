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

# Arduino

Die Targethardware hat zwei Kerne. Einen 1 GHz Cortex A9 und einen 200 MHz Cortex M4. Auf dem A9 läuft Linux, auf dem M4 läuft Arduino. A9/Linux ist an die äußeren PINs der Pinleisten verbunden, M4/Arduino auf die Inneren.

Taken from: http://www.udoo.org/docs-neo/Arduino_M4_Processor/Programming_Arduino_M4_from_External_PC.html

Currently "sudo apt-get install arduino" installs a version below 1.6.9, but >= 1.6.9 is needed.

Therefore, download manually from: https://www.arduino.cc/en/Main/Software
Then extract, enter folder and "./install.sh" (press y when asked to override mode 0644)

Execute: ./arduino

Enter "yes" to be added to the dialout group

Open preferences and add the link to "Additional Boards Manager URLs":

https://udooboard.github.io/arduino-board-package/package_udoo_index.json

Open tools/boards/board manager

Wait, then install "UDOO NEO (iMX6 SoloX) by UDOO Team", wait until finished

Click on tools/board/udoo neo

Open File/Examples/Basics/Blink

Add the line "#define LED_BUILTIN 13" between comment section and source code.

Execute "Sketch/Upload"

Extension: You may want to try out other examples (file/examples)
