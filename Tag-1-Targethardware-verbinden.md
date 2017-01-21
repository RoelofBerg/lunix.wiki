# Kontakt zum Target aufnehmen

Wir installieren die SD-Karte und verbinden das USB-Kabel: Target Bootet. Eine virtuelle USB-Netzwerkkarte installiert sich selber, an dieser ist das Target erreichbar. Aber welche IP-Adresse hat das Target ?

Seriellen UART RS232 Adapter verbinden:
http://gmacario.github.io/howto/udoo/neo/embedded/software/development/2015/11/08/connecting-to-udoo-neo-serial-console.html

Dann mit ifconfig die IP-Adresse ermitteln

Danach mit ssh an diese IP-Adresse verbinden

Es gibt auch einen Webserver an dieser IP-Adresse

Daran kann man z.B. das Arduino-Script modifizieren
