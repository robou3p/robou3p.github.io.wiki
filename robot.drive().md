### Opis

Robot se lahko vozi naravnost ali pa kroži.

### Klic

`robot.drive(v, w);`

### Parametri

Vhodni:

`linear speed` - `v` - `float` Hitrost motorjev v m/s.

`rotational speed` - `w` - `float` Krožna hitrost robota v rad/s.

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

Če robotu nastavimo `kotno hitrost` - `w` na 0, se bo ta peljal naravnost, če pa mu nastavimo `hitrost` - `v` na 0 pa bo krožil na mestu. Če pa sta obe spremenljivki večji od nič, pa se bo peljal po krožnici.