### Opis

Funkcija vrne float vrednost kotne hitrosti na izbranem motorju v rad/s.

### Klic

`robot.motor[LEFT ali RIGHT].getSpeed(v);`

### Parametri

Vhodni: /

Definirati je potrebno le ali gre za levi ali desni motor.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.motor[LEFT].setSpeed(6.28);
  robot.motor[RIGHT].setSpeed(6.28);
}
```

### Glej tudi

### Opombe
