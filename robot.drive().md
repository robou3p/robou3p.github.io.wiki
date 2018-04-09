### Opis

Robot se lahko vozi naravnost ali pa kroži.

### Klic

`robot.drive(v, w);`

### Parametri

Vhodni:

`linear speed` - `v` - `float` Hitrost motorjev v m/s./n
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

Če robotu nastavimo `kotno hitrost` - `w` na 0, se bo ta peljal naravnost, če pa mu nastavimo `hitrost` - `v` na 0 pa bo rkožil na mestu, drugače pa se bo peljal po krožnici.