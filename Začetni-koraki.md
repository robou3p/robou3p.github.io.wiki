### 1 Nalaganje razvojnega okolja Arduino
#### Prenos inštalacijske datoteke
Najprej moramo obiskati spletno stran: https://www.arduino.cc/en/Main/Software in izbrati povezavo glede na naš operacijski sistem.
Če je to windows potem izberemo povezavo označeno na sliki:

![Download](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/download.png)

Izberemo možnost "JUST DOWNLOAD" in datoteka se začne prenašati.

#### Namestitev razvojnega okolja
Ko zaženemo program pritiskamo "next" dokler ne pridemo do naslednjega okna:

![instal1](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/instal1.png)

Tu obkljukamo vse in nato nadaljujemo.
Nato izberemo lokacijo na katero bomo namestili razvojno okolje

![instal2](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/instal2.png)

#### Omogočanje povezave med računalnikom in Arduinom:
Najprej moramo izbrati katero arduino ploščico uporabljamo (za robota je to `Arduino/Genuino Micro`).

![povezava1](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/povezava1.png)

Potem povežemo ploščico z računalnikom preko USB kabla in izberemo PORT na katerega se je povezala naša ploščica

![povezava2](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/povezava2.png)

### 2 Nalaganje programske knjižnice
Da naložimo novo knjižnico jo najprej prenesemo nato pa celotno mapo prenesemo v `This PC/Documents/Arduino/libraries`

![knjiznica](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/knjiznca.png)

### 3 Prvi program za Arduino

Tu se doda se slike kako se nalozi program na robota, odpre serijski monitor in izbere pravilno hitrost komunikacije.

### 4 Nalaganje razvojnega okolja Ardublockly

Najprej moramo obiskati spletno stran: https://github.com/robou3p/robou3p.github.io in naložiti datoteko Ardublockly na željen računalnik. 

Ko imamo naložene vse datoteke, moramo odpreti datoteko `ardublockly/ServerCompilerSettings.ini` s programom Beležnica, oziroma najboljše s programom WordPad. Spremeniti moramo naslov označenih datotek, da se ujemajo z lokacijo na našem računalniku:

![Naslovi datotek](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/Naslovi%20datotek.PNG)

Sepravi moramo datoteke `arduino_debug.exe` in `ardublockly` poiskati na svojem računalniku in zapisati pot do njih. Ko zapišemo potrebne podatke, shranimo spremembe in zapremo. 

Sedaj lahko z dvojnim klikom na  `ardublockly_run.bat ` ali `ardublockly.exe` zaženemo Ardublocly, ki je sedaj pripravljen na uporabo.

### 5 Prvi program za Ardublockly
Z metodo potegni in izpusti sestavimo željeno serijo blokov:

![OsnovniArdu](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/OsnovniArdu.PNG)

Potem moramo kodo naložiti na program Arduino, s klikom na gumb Odpri skico v IDE:

![SkicaIDE](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/SkicaIDE.png)

Ko se nam odpre program Arduino, ga moramo samo pognati, kakor je razloženo že v prejšnjih točkah. Ne smemo pozabiti v zavihku Orodja, preveriti če so bila izbrana pravilna vrata in plošča:

![zagnanovArduino](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/zagnanovArduino.PNG)

### 6 Sestavni deli robota

![Zgoraj](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/top.jpg)

![Spodaj](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/bottom.jpg)

![Tretja oseba](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/3rdPerson.jpg)
