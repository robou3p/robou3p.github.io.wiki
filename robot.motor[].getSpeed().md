### Opis

Vrne hitrost na izbranem motorju.

### Klic

`robot.motor[motor].getSpeed();`

### Vhodni parametri

`motor`: LEFT ali RIGHT (oznaka motorja, ki ga opazujemo)

### Izhod

Tipa `float`: Hitrost za motor v rad/s.

### Primer kode

```C
#include <Robot.h>

void setup() {
Serial.begin(9600); //nastavi hitrost prenosa podatkov
}

void loop() {
  robot.drive(5, 5); //vozi po krožnici
  Serial.println(robot.motor[LEFT].getSpeed()); //izpiše hitost na levem motorju
  Serial.println(robot.motor[RIGHT].getSpeed()); //izpiše hitost na desnem motorju
}
```

### Glej tudi

[`robot.drive()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())

[`robot.setSpeed()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.motor%5B%5D.setSpeed())

[`Serial.begin()`](https://www.arduino.cc/en/serial/begin)

[`Serial.println()`](https://www.arduino.cc/en/Serial/Println)

### Opombe
