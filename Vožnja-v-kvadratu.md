### Opis

Robot vozi v kvadratu.

V `void.loop()` je zapisana vožnja. Robot nekaj časa naravnost in nekaj časa rotira, kar se ponavlja v neskončni zanki.

### Koda

```C
#include <Robot.h>

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
}

void loop() {
  robot.go(0.25); //naravnost vozi 0,25 metra
  robot.turn(90); //rotacija za 90°
}
```

### Glej tudi

[robot.go()](https://github.com/robou3p/robou3p.github.io/wiki/robot.go())

[robot.turn()](https://github.com/robou3p/robou3p.github.io/wiki/robot.turn())

### Video

[![Everything Is AWESOME](img width="200" https://user-images.githubusercontent.com/37081661/39862694-c418fa1e-5444-11e8-8b29-a1b80048a49e.png)](https://youtu.be/StTqXEQ2l-Y?t=35s "Everything Is AWESOME")