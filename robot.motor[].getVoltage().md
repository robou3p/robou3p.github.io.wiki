### Opis

Funkcija vrne `float` vrednost napetosti na izbranem motorju.

### Klic

robot.motor[LEFT ali RIGHT].getVoltage();

### Parametri

Vhodni: /

Definirati je potrebno le ali gre za levi ali desni motor.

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