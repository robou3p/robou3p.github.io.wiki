### Opis

Funkcija vrne kotno hitrost na izbranem motorju.

### Klic

`robot.motor[LEFT ali RIGHT].getSpeed(v);`

### Parametri

Izhodni: /

`float` Kotna hitrost v rad/s.

### Primer kode

```C
#include <Robot.h>

void setup() {
Serial.begin(9600);
}

void loop() {
  robot.drive(5, 5);
  Serial.println(robot.motor[LEFT].getSpeed());
  Serial.println(robot.motor[RIGHT].getSpeed());
}
```

### Glej tudi

`robot.drive()`

`robot.setSpeed()`

`Serial.begin()`

`Serial.println()`

### Opombe
