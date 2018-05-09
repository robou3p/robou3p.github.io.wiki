### Opis

Robot se lahko vozi naravnost ali pa kroži.

### Klic

`robot.drive(v, w);`

### Parametri

Vhodni:

`hitrost` - `v` - `float`

`hitrost kroženja` - `w` - `float`

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.setWidth(0.086);  //Nastavi razdaljo med kolesi robota na 0.086m oz. 8.6cm.
  robot.motor[LEFT].setDiameter(0.03);  //Nastavi premer levega kolesa na 0.03m oz. 3cm.
  robot.motor[RIGHT].setDiameter(0.03); //Nastavi premer desnega kolesa na 0.03m oz. 3cm.
  robot.drive(0.5, 3.14);   //Robot se bo s temi nastavitvami peljal po krožnici.

}
```
### Glej tudi

  [`robot.setWidth()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.setWidth())

  [`robot.motor[].setDiameter()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.motor%5B%5D.setDiameter())

### Opombe

Če robotu nastavimo `hitrost kroženja` - `w` na 0, se bo ta peljal naravnost, če pa mu nastavimo `hitrost` - `v` na 0 pa bo krožil na mestu.