### Opis

Premika robota naravnost.

### Klic

`robot.go(distance);`

### Vhodni parametri

`distance` tipa `float`: Razdalja, ki jo robot prevozi v metrih.

### Izhod

Brez.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.go(0.2); // prevozi 0.2 m naprej
  delay(500); // 0.5 sekunde
  robot.turn(180); // zavije za 180°
  delay(500); // 0.5 sekunde
}
```

### Glej tudi

[`delay`](https://www.arduino.cc/reference/en/language/functions/time/delay/)

[`robot.turn()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.turn())

### Opombe
Razdalja je lahko večja ali manjša od 0. Robot vozi naprej, če je razdalja pozitivna. Nazaj pa vozi, če je razdalja negativna.