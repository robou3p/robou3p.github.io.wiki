### Opis

Robot se lahko vozi naravnost ali pa kroži.

### Klic

`robot.drive(v, w);`

### Parametri

Vhodni:

`linear speed` - `float` Hitrost motorjev v m/s.
`rotational speed` - `float` Krožna hitrost robota v rad/s.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.drive(5, 5);
}
```

### Opombe
