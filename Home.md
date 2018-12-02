Welcome to the ARI_V3 wiki!

# Come è fatto

ARI è composto da una parte HW e FW, il robot ARI. ARI è composto da una scheda Arduino ATMEGA e da uno shield ARI_V3 fatto da [StuffCube](stuffcube.wordpress.com). Lo shield porta il controllo dei due motori, un ESP8266 per l'interfaccia col WiFi e funzioni accessori, l'interfaccia elettrica e i connettori verso i sensori ottici degli encoder e alle altre periferiche.


ci sono quindi due FW. Uno per l'ATMega e uno per l'ESP8266 (Wemmos mini D1). Questi si compilano e scaricano con l'ambainte Arduino. Una serie di librerie deve essere installata.
elenco librerie ... da fare

Un software su pc è l'interfaccia con ARI. E' un server in python che offre una interfaccia web visualizzabile nel browser.
richiede l'installazione di Python3 e di alcune librerie.

# Installazione Python

## Librerie Python
i comandi segunti valgono per Windows e Linux.

utily pip
da shell di comando lanciare pip, se non risultasse installato fare

 apt-get install python3_pip

### modulo Tkinter (il 3.6 va sostituito dalla versione di python installata sul proprio computer, per conoscerla lanciare python3 da riga di comando)


 apt-get install python3.6-tk

### modulo Sympy

 pip3 install sympy

### modulo Numpy

 pip3 install numpy


### modulo Cherrypy

 pip3 install cherrypy






