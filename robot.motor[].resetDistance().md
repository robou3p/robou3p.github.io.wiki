### Opis

Ponastavitev razdalje na 0.

### Klic

robot.motor[LEFT ali RIGHT].resetDistance();

### Parametri

/

### Primer kode

```C
#include <Robot.h>

float distance = 0;

void setup() {
}

void loop() {
  robot.drive(5, 0);
  distance = robot.motor[LEFT].getDistance();
  if(distance >= 0.1){
    robot.motor[LEFT].resetDistance();
    robot.beep(400, 200);
  }
}
```

### Glej tudi

`robot.drive()`

`robot.motor[].getDistance()`

### Opombe
