### Opis

Funkcija na serijski monitor izpiše temperaturo okolice. Če senzor za temperaturo ne deluje pravilno, se opozorilo o napaki izpiše uporabniku.

### Klic

`test.temp();`

### Vhodni parametri

Brez.

### Izhod 

Brez.

### Primer kode

```C
#include <Robot.h>
#include <Test.h>

void setup() {
  robot.imu.begin();
  while (!Serial); //nic se ne zgodi, dokler serijski monitor ni odprt
  delay(100); //počaka 100 ms zaradi zagotavljanja stabilnosti delovanja
  test.temp(); //enkrat izpiše temperaturo
}

void loop() {
  
}
```

### Glej tudi

[`robot.imu.begin()`]()

[`robot.imu.readSensor()`]()

[`robot.imu.getTemperature_C()`]()

### Opombe

