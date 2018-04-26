### Opis

Nastavi koeficiente PID krmiljenja za funkcijo `robot.motor[].setSpeed()`

### Klic

`robot.motor[LEFT ali RIGHT].setGains(kp, ki, kd);`

### Parametri

Vhodni:

`kp` - `float` Parameter Kp za PID krmiljenje.

`ki` - `float` Parameter Ki za PID krmiljenje.

`kd` - `float` Parameter Kd za PID krmiljenje.

### Primer kode

```C
#include <Robot.h>

void setup() {
  robot.motor[LEFT].setGains(0.1, 0.8, 0.0); //nastavi kp, ki in kd za levi motor
  robot.motor[RIGHT].setGains(0.1, 0.8, 0.0); //nastavi kp, ki in kd za desni motor
}

void loop() {
  robot.motor[LEFT].setSpeed(1.0); //nastavi hitrost levega motorja na 1.0 rad/s
  robot.motor[RIGHT].setSpeed(1.0); //nastavi hitrost desnega motorja na 1.0 rad/s
}
```

### Glej tudi

`robot.setSpeed()`

### Opombe