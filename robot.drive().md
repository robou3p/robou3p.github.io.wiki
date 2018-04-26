### Opis

Robot se lahko vozi naravnost ali pa kroži.

### Klic

`robot.drive(v, w);`

### Parametri

Vhodni:

`hitrost` - `v` - `float`

`hitrost kroženja` - `w` - `float`

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.drive(5, 5);    //Robot se bo s temi nastavitvami peljal po krožnici.

}
```

### Opombe

Če robotu nastavimo `hitrost kroženja` - `w` na 0, se bo ta peljal naravnost, če pa mu nastavimo `hitrost` - `v` na 0 pa bo krožil na mestu.