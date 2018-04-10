### Opis

Funkcija rotacije robota.

### Klic

`robot.rotate(voltage);`

### Parametri

Vhodni:

`voltage` - `float` Napetost za motorja.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.rotate(TORIGHT); // zavijaj desno
  delay(600); // 0.6 sekunde
  robot.rotate(TOLEFT); //zavijaj desno
  delay(600); // 0.6 sekunde
}
```

### Glej tudi

### Opombe

`TOLEFT` za rotacijo levo in `TORIGHT` za rotacijo desno.