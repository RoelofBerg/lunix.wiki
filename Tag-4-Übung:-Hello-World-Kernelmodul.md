git clone https://github.com/RoelofBerg/lunix.git
(@Roelof Ggf. selber schreiben lassen.)

cd lunix/hellokm

Ggf 'nano Makefile' und dann die Pfade anpassen

make modules

ls

-> Nun sollte lunix.ko zu sehen sein, das auf's Target kopieren (irgendwo)

Auf Target:

sudo insmod /pfad/auf/target/lunix.ko

-> Nun wurde unser Kernelmodul (hoffentlich) geladen. Prüfen mit:

dmesg

lsmod

@Roelof: Dann ggf. mit Stoff vom nächsten Tag beginnen, das ist viel.
