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

[![Video: Vožnja v kvadratu](https://user-images.githubusercontent.com/37081661/40273164-af48b268-5bbb-11e8-96f0-2ea9ae834ca0.png)](https://www.youtube.com/watch?v=rxShdAbOBXI "Click to Watch!")
