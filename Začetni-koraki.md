# 1 Nalaganje razvojnega okolja Arduino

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




# 2 Nalaganje programske knjižnice
Da naložimo novo knjižnico, jo najprej prenesemo na naš računalnik kot datoteko. Nato pa celotno mapo prenesemo v `This PC/Documents/Arduino/libraries`.

![knjiznica](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/knjiznca.png)

Če smo si na računalnik prenesli .zip verzijo datoteke knjižnice, jo lahko v ArduinoIDE okolje dodamo postopku prikazanem na spodnji sliki.

![add zip library](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/add%20zip%20library.png)




# 3 Prvi program za Arduino

Spodnjo kodo kopirajte v okno programskega okolja Arduino. Preverite, da imate izbrano pravilno razvojno ploščico (Tools -> Board -> Arduino/Genuino Micro) in pravilna vrata za komunikacijo (Tools -> Port -> COMx (Arduino/Genuino Micro)). Številka COM vrat se razlikuje od računalnika do računalnika. Za nalaganje programa na robota kliknite drugi gumb iz leve (gumb s puščico v desno). Ko se nalaganje uspešno konča, bo levo spodaj prikazano "Done uploading". Robot bo sam od sebe začel piskati. Za orientacijo si lahko ogledate videoposnetek na [https://www.youtube.com/watch?v=7dchR_Cmrfg](https://www.youtube.com/watch?v=7dchR_Cmrfg).

```c
#include <Robot.h>

void setup() {

}

void loop() {
  robot.beep(400, 2000); //Zaigra frekvenco 400 Hz za 500 miliseknud.
  delay(3000); //Počaka 3 sekunde.
}
```

Pri programih, ki jih boste na robota nalagali kasneje, bo potrebno določiti še hitrost prejemanja podatkov (Baud rate). To storite tako, da v desnem zgornjem kotu kliknete na znak povečevalnega stekla z znakom +. Odpre se vam serijski monitor, kjer boste prejemali podatke iz robota. V desnem spodnjem kotu serijskega monitorja nastavite "115200 baud". Za orientacijo si lahko ogledate videoposnetek na [https://www.youtube.com/watch?v=e4aV9DVAlpU](https://www.youtube.com/watch?v=e4aV9DVAlpU).




# 4 Nalaganje razvojnega okolja Ardublockly

Najprej moramo obiskati spletno stran: https://github.com/robou3p/robou3p.github.io in naložiti datoteko Ardublockly na željen računalnik. 

Ko imamo naložene vse datoteke, moramo odpreti datoteko `ardublockly/ServerCompilerSettings.ini` s programom Beležnica, oziroma najboljše s programom WordPad. Spremeniti moramo naslov označenih datotek, da se ujemajo z lokacijo na našem računalniku:

![Naslovi datotek](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/Naslovi%20datotek.PNG)

Sepravi moramo datoteke `arduino_debug.exe` in `ardublockly` poiskati na svojem računalniku in zapisati pot do njih. Ko zapišemo potrebne podatke, shranimo spremembe in zapremo. 

Sedaj lahko z dvojnim klikom na  `ardublockly_run.bat ` ali `ardublockly.exe` zaženemo Ardublocly, ki je sedaj pripravljen na uporabo.




# 5 Prvi program za Ardublockly
Z metodo potegni in izpusti sestavimo željeno serijo blokov:

![OsnovniArdu](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/OsnovniArdu.PNG)

Potem moramo kodo naložiti na program Arduino, s klikom na gumb Odpri skico v IDE:

![SkicaIDE](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/SkicaIDE.png)

Ko se nam odpre program Arduino, ga moramo samo pognati, kakor je razloženo že v prejšnjih točkah. Ne smemo pozabiti v zavihku Orodja, preveriti če so bila izbrana pravilna vrata in plošča:

![zagnanovArduino](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/zagnanovArduino.PNG)




# 6 Sestavni deli robota

![Zgoraj](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/top.jpg)

![Spodaj](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/bottom.jpg)

![Tretja oseba](https://github.com/robou3p/robou3p.github.io/blob/master/Wiki_images/3rdPerson.jpg)
