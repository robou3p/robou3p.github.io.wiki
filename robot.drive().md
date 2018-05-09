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

unsigned long time_now = 0; //Definiramo začetni čas in ga postavimo na 0.

void setup() {
}

void loop() {
  time_now = millis(); //V spremelnjivko time_now zapišemo trenutno vrednost časa.
  while(millis() <= time_now + 5000){ //Robotek se vozi 5000ms (5s)
      robot.drive(0.2, 0);  //S hitrostjo 0.2m/s.
  }
  while(millis() <= time_now + 6000){ //Nato 1000ms zavija,
      robot.drive(0, 1.57); //s kotno hitrostjo 1.57rad/s.
  }
  while(millis() <= time_now + 11000){ //Nato pa spet 5000ms vozi naravnost,
      robot.drive(0.2, 0);  //s hitrostjo 0.2m/s.
  }
}
```
### Glej tudi

  [`robot.setWidth()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.setWidth())

  [`robot.motor[].setDiameter()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.motor%5B%5D.setDiameter())

### Opombe

Če robotu nastavimo `hitrost kroženja` - `w` na 0, se bo ta peljal naravnost, če pa mu nastavimo `hitrost` - `v` na 0 pa bo krožil na mestu.