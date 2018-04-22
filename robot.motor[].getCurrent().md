### Opis

Vrne tok na izbranem motorju.

### Klic

robot.motor[LEFT ali RIGHT].getCurrent();

### Parametri

Izhodni:

`float` Tok na motorju v amperih.

### Primer kode

```C
#include <Robot.h>
void setup() {
Serial.begin(9600);
}
void loop() {
  robot.drive(5, 5);
  Serial.println(robot.motor[LEFT].getCurrent());
  Serial.println(robot.motor[RIGHT].getCurrent());
}
```
### Glej tudi

`robot.drive()`

`Serial.begin()`

`Serial.println()`

### Opombe

