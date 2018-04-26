### Opis

Vrne premer kolesa.

### Klic

robot.motor[LEFT ali RIGHT].getDiameter();

### Parametri

Izhodni:

`float` Premer kolesa na izbranem motorju v metrih.

### Primer kode

```C
#include <Robot.h>

void setup() {
  Serial.begin(9600); //nastavi hitrost prenosa podatkov
}

void loop() {
  Serial.println(robot.motor[LEFT].getDiameter()); //izpiše premer levega kolesa
}
```

### Glej tudi

`Serial.begin()`

`Serial.println()`


### Opombe