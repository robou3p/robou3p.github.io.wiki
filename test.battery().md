### Opis

Funkcija na serijski monitor izpiše napetost baterije v [V]. Če baterija ni vstavljena, funkcija izpiše opozorilo o napaki.

### Klic

`test.battery();`

### Parametri

Vhodni:
brez

Izhodni:
brez

### Primer kode

```C
#include <Robot.h>
#include <Test.h>

void setup() {
  test.battery(); //enkrat preveri napetost baterije
}

void loop() {
  
}
```

### Glej tudi

[`robot.battery()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.battery())

### Opombe

