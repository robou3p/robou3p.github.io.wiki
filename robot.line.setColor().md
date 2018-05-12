### Opis

Funkcija, s katero nastavimo barvo črte po kateri se vozi robotek.

### Klic

`robot.line.setColor(color)`

### Vhodni parametri

`color` tipa `int`: Barva črte `WHITE` ali `BLACK`

### Izhod

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {                     
  robot.line.setColor(BLACK); //naravitev barve črte
}
```

### Glej tudi

### Opombe
Barvi, ki jih lahko nastavimo sta črna z `BLACK` in bela z `WHITE`. Če barve ne nastavimo robotrk uporabi nastavitev, ki jo ima že vnešeno v spomin, črno.