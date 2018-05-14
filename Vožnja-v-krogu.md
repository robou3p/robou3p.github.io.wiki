### Opis

Robot vozi v krogu.

V `void.loop()` je zapisana vožnja. Z uporabo funkcije `robot.drive()` robot ob vožnji nekoliko zavija.

### Koda

```C
#include <Robot.h>

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
}

void loop() {
  robot.drive(0.1,0.75); //vožnja po krožnici
}
```

### Poglej tudi

[robot.drive()](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())
