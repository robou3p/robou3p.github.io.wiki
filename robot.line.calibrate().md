### Opis

Naredi kalibracijo senzorja za črto. Med kalibracijo moramo vsakega izmed senzorjev zapeljati čez črto in čet okoliško podlago, da si zapomni minimalne in maksimalne vrednosti signala intenzitete odbite svetlobe.

### Klic

`robot.line.calibrate(duration);`

### Parametri

Vhodni:

`duration` - `int` Trajanje kalibracije v ms.

### Primer kode

```C
#include <Robot.h>

void setup() {
  robot.beep(440, 100);
  while(!robot.buttonPressed());
  robot.line.calibrate(5000); // kalibiramo 5 sekund
  robot.beep(440, 100);
  while(!robot.buttonPressed());
}

void loop() {
  float crta = robot.line.getPosition();
  Serial.println(crta);
}
```

### Glej tudi

### Opombe
