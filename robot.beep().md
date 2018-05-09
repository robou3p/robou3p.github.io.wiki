### Opis

Zapiska s podano frekvenco in trajanjem.

### Klic

`robot.beep(frequency, duration);`

### Vhodni parametri

`frequency` tipa `int`: Frekvenca v Hz.

`duration` tipa `int`: Trajanje v ms.

### Izhod

Zvok iz piskača.

### Primer kode

```c
#include <Robot.h>

void setup() {
  robot.beep(261, 2000); //Zaigra frekvenco 261 za 2000 miliseknud, zaigra c za 2 sekundi.
  delay(100); //Počaka 100 ms.
  robot.beep(294, 2000); //Zaigra d za 2 sekundi.
  delay(100); //Počaka 100 ms.
  robot.beep(329, 2000); //Zaigra e za 2 sekundi.
}

void loop() {
  
}
```

### Glej tudi

[`robot.buttonPressed()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.buttonPressed())

### Opombe
