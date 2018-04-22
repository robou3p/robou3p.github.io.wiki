### Opis

Nastavi hitrost v rad/s na izbranem motorju. Gre za PID krmiljenje hitrosti.

### Klic

`robot.motor[LEFT ali RIGHT].setSpeed(v);`

### Parametri

Vhodni:

`v` - `float` Hitrost za motor v rad/s.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.motor[LEFT].setSpeed(6.28);
  robot.motor[RIGHT].setSpeed(6.28);
}
```

### Glej tudi

### Opombe
