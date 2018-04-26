### Opis

Nastavi hitrost na izbranem motorju. Gre za PID krmiljenje hitrosti.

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
  robot.motor[LEFT].setSpeed(6.28); //nastavi hitrost levega motorja na 6.28 rad/s
  robot.motor[RIGHT].setSpeed(6.28); //nastavi hitrost desnega motorja na 6.28 rad/s
}
```

### Glej tudi

### Opombe
