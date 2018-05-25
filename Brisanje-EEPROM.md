### Opis



### Koda

```C
#include <EEPROM.h>
#include <Robot.h>

void setup() {
  int od = 0; //naslov kjer se začne brisanje
  int do = EEPROM.length(); //naslov kjer se konča brisanje
  for (int i = od ; i <  do; i++) {
    EEPROM.write(i, 0); //podatke prepisujemo z 0
  }
  robot.beep(200,500); //pisk za konec izbrisa
}

void loop() {

}
```
### Glej tudi



### Opombe



