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

### Glej tudi

[robot.drive()](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())


### Video

[![Video: Vožnja v krogu](https://user-images.githubusercontent.com/37081661/40278304-e7c08c06-5c2e-11e8-9e84-af90b2ff497a.png)](https://www.youtube.com/watch?v=x45MIacGF2o "Click to Watch!")
