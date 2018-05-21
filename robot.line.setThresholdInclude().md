### Opis
Nastavitev vrednosti, ki jih robotek uporabi pri uteženem rečunanju povprečja.

### Klic

`robot.line.setThresholdInclude();`

### Vhodni parametri

`thresholdInclude` tipa `int`: Zaznana vrednost. 

### Izhod

Brez.

### Primer kode

```C
#include <Robot.h>


void setup() {
  robot.beep(440, 100); //postopek kalibracije je že opisan
  while(!robot.buttonPressed());
  robot.line.calibrate(5000);
  robot.beep(440, 100);
  while(!robot.buttonPressed());
}


void loop() {
  robot.line.setThresholdInclude(500); //nastavimo vrednost
}
```

### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

[`robot.buttonPressed()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.buttonPressed())

[`robot.line.calibrate()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.calibrate())


### Opombe

Osnovna vrednost, ki se uporabi, če vrednosti ne nastavimo ročno je 500.