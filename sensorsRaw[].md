### Opis

sensorsRaw[] je javna spremenljivka knjižnice Distance v katero se shranjujejo vrednosti senzorjev za zaznavanje oddaljenosti od ovire.

### Klic

senzor1 = robot.distance.sensorsRaw[0];
Prikazan je klic za en senzor

### Parametri

Izhodni:

`float` Napetost na motorju v voltih.

### Primer kode

```C
#include <Robot.h>

void setup() {
Serial.begin(9600); //nastavi hitrost prenosa podatkov
}

void loop() {
  robot.drive(5, 5); //vozi po krožnici
  Serial.println(robot.motor[LEFT].getVoltage()); //izpiše napetost na levem motorju
  Serial.println(robot.motor[RIGHT].getVoltage()); //izpiše napetost na desnem motorju
}
```

### Glej tudi

`robot.drive()`

`robot.setVoltage()`

`Serial.begin()`

`Serial.println()`


### Opombe