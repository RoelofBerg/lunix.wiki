 # Eigener Kerneltreiber

Wir verbinden den M4-Kern (Arduino) über eine Drahtbrücke mit dem ARM9-Kern (Linux). Auf Arduino geben wir ein Rechtecksignal aus, das ist unser Test-Stimulus. Nun können wir auf Linux einen Treiber schreiben, der auf diesen Test-Stimulus reagiert.

## Arbeitsschritte:

1. Schaltpläne ansehen und zwei Pins an den Steckerleisten identifizieren, die den M4 Kern mit dem ARM9 Kern verbinden. Ein Arduino-Progrämmchen schreiben, dass an dem Arduino-Pin "wackelt".

2. PinMux konfigurieren. Den in Schritt 1 gefundenen Pin beim Booten auf GPIO-Betrieb stellen und auf "Eingang" konfigurieren. Idealerweise per Linux-Devicetree.

3. Einen Interrupthandler in unserem Treiber erstellen, der auf Flanken am GPIO-Port reagiert. Erster Schritt: Ins Kernellog schreiben.

4. Den Treiber in das /dev/ Dateisystem einbinden, um ein Interface zum Userspace zu schaffen

## Quellen

Datenblatt des Chipherstellers für den "i.mx6 Solo":

**Recent Datasheet**
http://cache.freescale.com/files/32bit/doc/ref_manual/IMX6SXRM.pdf?fpsp=1&WT_TYPE=Reference%20Manuals&WT_VENDOR=FREESCALE&WT_FILE_FORMAT=pdf&WT_ASSET=Documentation&fileExt=.pdf

## Ergebnisse

### Schritt 1
* GPIO_7 ist eine Bank, die vom Kernel nicht für andere Dinge benutzt wird.
* Also GPIO_7 via DTB deaktiveren und Pin 34 des Boards benutzen, das ist intern Pin 10 in GPIO_7.
* Leitung von Pin 13 zu Pin 34 ziehen und das Arduino-Blinkprogramm starten führt zur Einspeisung des Testsignals. 

* Das Standard-Beispiel-Arduino-Script für LED-Blinken reicht hier aus, um den Teststimulus zu setzen. Man kann es per Webseite auf dem Target einschalten.
 * M4: GPIO_102, Pin 13 an J6, (das ist gleichzeitig mit LED0 verbunden)

### Schritt 2
Tatsächlich gibt es einen super duper GUI klicki bunti Konfigurator direkt auf unserem Target, der den DeviceTree konfigurieren kann. Darüberhinaus sind die Steckerleisten per Default auf GPIO/IN konfiguriert, also schon passend für uns.

Auf dem Taget wird beim Booten folgendes DT Binary geladen

…
reading dts/**imx6sx-udoo-neo-basic-hdmi-m4.dtb**
…

Der Quellcode dafür ist auf dem Host zu finden:

..\arch\arm\boot\dts\**imx6sx-udoo-neo-basic-hdmi-m4.dts**

Dieses includiert u. a.

**imx6sx-udoo-neo-externalpins.dtsi**

Hier gibt es schon eine Abbildung der Pins. Beispiel: Pin18 (hier jetzt mit "...SD4_DATA6..." benannt): 

…
MX6SX_PAD_SD4_DATA6__GPIO6_IO_20         0x80000000  // {{external-gpio-18}}
…

Enabled-Flag in Little-Endian (0x00000080) sein (s. Datenblatt Bit 4). Man kann diesen Weg weiter verfolgen, also 0x82000000 (oder so, s. Datenblatt) dort reinschreiben.

### Schritt 3
Ansatz:
* via ioremap auf das Register zugreifen
* Interrupt-Handler anmelden

Hinweise:
* Hinweis: Der Prozessor lässt den Interrupt auf High, bis man ihn im ISR-Register aktiv zurücksetzt.
 * Deswegen: Im Interrupt-Handler das ISR-Register zurücksetzen (d.h. Pin 10 im ISR auf 1 setzen) und beim Registrieren als Flag angeben, dass nur eine Änderung auf High den Callback aufrufen soll, statt bei High permanent den Interrupt-Callback aufzrufen.
* Übrigens: Im Interrupt-Handler darf man weder printk noch ioremap usw. benutzen
 * Deswegen: Tasklet benutzen, das ist so eine Art Thread innerhalb des Kernels.

Code im Repository: `blinkding'.

Test: Arduino-Signal einschalten, wie in Tag 1 gelernt, dann periodische Ausgabe unseres Moduls im Kernel-Log (siehe dmesg).

### Schritt 4

Wir haben für /dev/luna - ein character device implementiert, das man auslesen kann. Z.Z. wird der feste Text "Hello World" ausgegeben, wenn man ein cat /dev/luna eingibt.

Intern wird die Methode int copy_to_user(void *dst, const void *src, unsigned int size); eingesetzt, um den String in den Userspace zu übertragen. Hier muß das Auslesen des Zählers eingebaut werden.

Code im Repository: 'hellokm'.

# Zusatzaufgabe 1: Treiber integrieren

Projekte 'hellokm', 'blinkding' und 'morse' vereinen.
* echo /dev/luna
Soll die Anzahl der gezählten Flanken ausgeben.

# Zusatzaufgabe 2: Treiber integrieren

Userspace Programm schreiben, dass periodisch /dev/luna ausliest und nach 5 Sekunden einen GPIO zur Soundausgabe zieht.