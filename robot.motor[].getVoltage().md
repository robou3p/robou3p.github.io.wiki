### Opis

Vrne napetost na izbranem motorju.

### Klic

robot.motor[LEFT ali RIGHT].getVoltage();

### Parametri

Izhodni:

`float` Napetost na motorju v voltih.

### Primer kode

```C
#include <Robot.h>

void setup() {
Serial.begin(9600);
}

void loop() {
  robot.drive(5, 5);
  Serial.println(robot.motor[LEFT].getVoltage());
  Serial.println(robot.motor[RIGHT].getVoltage());
}
```

### Glej tudi

`robot.drive()`

`robot.setVoltage()`

`Serial.begin()`

`Serial.println()`


### Opombe