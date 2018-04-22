### Opis

Nastavi napetost na izbranem motorju.

### Klic

`robot.motor[LEFT ali RIGHT].setVoltage(voltage);`

### Parametri

Vhodni:

`voltage` - `float` Napetost za motor, med -5.0 in 5.0 volti.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.motor[LEFT].setVoltage(1.0);
  robot.motor[RIGHT].setVoltage(1.0);
  delay(2000);
  robot.motor[LEFT].setVoltage(1.0);
  robot.motor[RIGHT].setVoltage(-1.0);
  delay(600);
}
```

### Glej tudi

`delay()`

### Opombe
