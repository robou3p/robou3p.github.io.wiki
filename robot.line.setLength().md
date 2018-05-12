### Opis

S to funkcijo nastavimo razdaljo od središča rotacije robotka do senzorjev za črto. 

### Klic

`robot.line.setLength(length);`

### Vhodni parametri

`length` tipa `float`: Razdalja od središča rotacije robotka do senzorjev za črto v metrih.

### Izhod

Brez.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {                     
  robot.line.setLength(0.082); //nastavitev dolžine
}
```

### Glej tudi


### Opombe
Če dolžine ne nastavimo, robotek uporabi dolžino 0.082m, ki je že vnešena v spomin robotka. 