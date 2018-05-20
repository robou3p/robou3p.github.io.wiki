### Opis

Robot vozi v trikotniku.

V `void.loop()` je zapisana vožnja. Robot nekaj časa naravnost in nekaj časa rotira, kar se ponavlja v neskončni zanki.

### Koda

```C
#include <Robot.h>

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
}

void loop() {
  robot.go(0.25); //naravnost vozi 0,25 metra
  robot.turn(120); //rotacija za 120°
}
```

### Glej tudi

[robot.go()](https://github.com/robou3p/robou3p.github.io/wiki/robot.go())

[robot.turn()](https://github.com/robou3p/robou3p.github.io/wiki/robot.turn())


### Video

[![Video: Vožnja v trikotniku](https://user-images.githubusercontent.com/37081661/40278018-a71b609a-5c29-11e8-884f-c164ec0186da.png)](https://www.youtube.com/watch?v=pbscu8PUqSs "Click to Watch!")