### Opis

Nastavi premer kolesa.

### Klic

`robot.motor[LEFT ali RIGHT].setDiameter(diameter);`

### Parametri

Vhodni:

`diameter` - `float` Premer kolesa na izbranem motorju v metrih.

### Primer kode

```C
#include <Robot.h>

void setup() {
  Serial.begin(9600);
}

void loop() {
  robot.motor[LEFT].setDiameter(0.03);
  robot.drive(5, 0);
  if(robot.motor[LEFT].getDistance() >= 5*robot.motor[LEFT].getDiameter()){
    robot.drive(0, 0);
    while (!robot.buttonPressed());
  }
}
```

### Glej tudi

`Serial.begin()`

`robot.drive()`

`robot.motor[LEFT].getDistance()`

`robot.motor[LEFT].getDiameter()`

### Opombe
