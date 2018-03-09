### Opis

Funkcija premika robota naravnost. Pri tem nastavi napetosti na obeh motorjih na isto vrednost, ki jo podamo s parametrom funkcije.

### Klic

`robot.go(voltage);`

### Parametri

Vhodni:

`voltage` - `float` Napetost za motorja.

### Primer kode

```C
#include <Robot.h>

void setup() {
}

void loop() {
  robot.go(FORWARD); // vozi naravnost
  delay(2000); // dve sekundi
  robot.rotate(TORIGHT); // zavijaj desno
  delay(600); // 0.6 sekunde
}
```

### Glej tudi

`robot.motor[].setVoltage()`

`robot.rotate()`

### Opombe

V primeru je uporabljena konstanta `FORWARD`. Za napetost na motorjih je sicer možno uporabiti katerokoli vrednost med -5.0 in 5.0.

Poleg `FORWARD` za naprej so vnaprej predvidene možnosti še `BACKWARD` za nazaj, `TOLEFT` za rotacijo levo in `TORIGHT` za rotacijo desno.