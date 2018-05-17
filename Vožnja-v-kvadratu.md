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

<figure class="video_container">
  <iframe src="https://www.youtube.com/embed/enMumwvLAug" frameborder="0" allowfullscreen="true"> </iframe>
</figure>