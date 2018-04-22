### Opis

Vrne razdaljo, ki jo je opravilo kolo vezano na izbran motor.

### Klic

robot.motor[LEFT ali RIGHT].getDistance();

### Parametri

Izhodni:

`float` Opravljena razdalja kolesa (vezanega na izbran motor) v metrih.

### Primer kode

```C
#include <Robot.h>

void setup() {
  Serial.begin(9600);
}

void loop() {
  robot.drive(5, 0);
  Serial.println(robot.motor[LEFT].getDistance());
  Serial.println(robot.motor[RIGHT].getDistance());
}
```

### Glej tudi

`robot.drive()`

`Serial.begin()`

`Serial.println()`

### Opombe

Ujemanje razdalje, ki jo funkcija vrne in dejanske prevožene razdalje je močno odvisna od razmer vožnje (čistota podlage, čistota koles, hrapavost podlage, itd).