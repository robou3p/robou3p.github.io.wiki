### Opis

Funkcija preko serijskega monitorja vodi uporabnika skozi postopek. Najprej se naredi kalibracija senzorjev, ki traja 5 sekund in se začne in konča s piskom (glej video o kalibraciji). Nato mora uporabnik premakniti črto na določeno mesto pod robotom. Ko je dosežena željena lokacija črte bo robot zapiskal. Če imate naprimer črto pod levim bokom robota in robot ne zapaiska in na zaslon izpiše OK, potem senzorji ne delujejo pravilno. Pri tem testu mora torej uporabnik sam ugotoviti ali senzorji pravilno delujejo. 

### Klic

`test.line();`

### Parametri

Vhodni:
brez

Izhodni:
brez

### Primer kode

```C
#include <Robot.h>
#include <Test.h>

void setup() {
  while (!Serial); //nic se ne zgodi, dokler serijski monitor ni odprt
  delay(100); //počaka 100 ms zaradi zagotavljanja stabilnosti delovanja
  test.line(); //zažene test senzorjev črte
}

void loop() {
  
}
```

### Glej tudi

[`robot.line.calibrate()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.calibrate())

[`robot.line.getPosition()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.getPosition())

### Opombe

Celoten test mora biti opravljen pri nespremenjenih svetlobnih pogojih, saj so senzorji občutljivi na okoliško svetlobo. Zato se vedno znova na začetku opravi kalibracijo. Kalibracija je opravljena pravilno, če uporabnik premika robota levo in desno dovolj hitro. Tako vsakemu izmed osmih senzorjev za svetlobo pokaže maksimalno (bela podlaga) in minimalno vrednost (črna podlaga).