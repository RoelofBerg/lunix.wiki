Arduino mit Linux Verbinden:
ARM9: GPIO_180, Pin 18 an J4, Datenblatt: SDA4_DAT6
M4: GPIO_102, Pin 13 an J6, (gleichzeitig mit LED0 verbunden)

Links:
http://www.makelinux.net/kernel_map/

Linux from Scratch mit Busybox:
    mkdir busybox

    cd busybox/

    git clone http://git.busybox.net/busybox/

    cd busybox/

    make CROSS_COMPILE=/usr/bin/arm-linux-gnueabi- defconfig

    make CROSS_COMPILE=/usr/bin/arm-linux-gnueabi-

    ls busybox busybox_unstripped

Uart-Adapter Treiber für Windows: http://www.prolific.com.tw/US/ShowProduct.aspx?p_id=225&pcid=41
