### Opis

Funkcija vrne `float` vrednost kotne hitrosti na izbranem kolesu v rad/s.

### Klic

`robot.motor[LEFT ali RIGHT].getSpeed(v);`

### Parametri

Vhodni: /

Definirati je potrebno le ali gre za levo ali desno kolo.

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
