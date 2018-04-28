### Opis

Robot vozi v kvadratu tako, da se vozi nekaj časa naravnost in nekaj časa rotira. To potem ponavlja v neskončni zanki `loop`. Uporabljeni so naslednji klici funkcij.

`robot.go(FORWARD);` - ukaz za vožnjo naravnost: robot se bo vozil naravnost, dokler ne zamenjamo ukaza

`delay(2000);` - čakanje dve sekundi, med katerima se vozi naravnost

`robot.rotate(TORIGHT);` - ukaz za rotiranje v desno

`delay(600);` - čakanje 0.6 sekunde: v tem času robot rotira desno

#### Koda
### Koda
## Koda
# Koda

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.go(FORWARD); // vozi naravnost
  delay(2000); // dve sekundi
  robot.rotate(TORIGHT); // zavijaj desno
  delay(600); // 0.6 sekunde
}
```
### Poglej tudi

[robot.go()](https://github.com/robou3p/robou3p.github.io/wiki/robot.go())