### Opis

Robot se na mestu zasuka za kot, ki mu ga navedemo.

### Klic

`robot.rotate(angle, delay);`

### Vhodni parametri

`angle` tipa `float`: Kot zasuka robotka v stopinjah.

`delay` tipa `float`: Koliko časa (v sekundah) naj bo robot primru predno se izvede naslednji ukaz.

### Izhod

Zasuk robotka.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.rotate(90, 5); //Robot se zavrti za 90°, nato pa je 5s primiru.
  robot.go(0.5, 5); //Robot se premakne za 0.5m, nato pa je 5s primiru.

}
```

### Glej tudi

[`robot.go()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.go())

### Opombe

Možni koti zasuka so: 15°, 30°, 45°, 60°, 75°, 90°, 180°
