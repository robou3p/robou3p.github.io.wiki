### Opis

### Klic

### Parametri

Vhodni:

### Primer kode

```C
#include <Robot.h>

void setup() {
  Serial.begin(9600);
}

void loop() {
  robot.drive(5, 0);
  Serial.println(robot.motor[LEFT].getVoltage());
  Serial.println(robot.motor[RIGHT].getVoltage());
}
```

### Glej tudi

`robot.motor[].setVoltage()`

### Opombe