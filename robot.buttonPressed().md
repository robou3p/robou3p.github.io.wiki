### Opis

Vrne stanje tipke 2.

### Klic

`robot.buttonPressed();`

### Vhodni parametri

Brez.

### Izhod

`button state` tipa `int`: 1 (true), ko je pritisnjena in 0 (false), ko ni.

### Primer kode

```c
#include <Robot.h>

void setup() {
}

void loop() {
  if(robot.buttonPressed() == 1){ //Če je gumb 2 na robotku pritisnjen,
    robot.beep(261, 200); //bo robot zapiskal s frekvenco 261 Hz za 200 milisekun,
    delay(200); //nato pa bo počakal 200 milisekund.
  }
 }
```

### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

### Opombe