### Opis



### Koda

```C
#include <EEPROM.h>
#include <Robot.h>

void setup() {
  while (!Serial);
  //izbris celotnega EEPROM
  for (int i = 0 ; i < EEPROM.length() ; i++) {
    EEPROM.write(i, 0);
  }
}

void loop() {

}
```
### Glej tudi



### Opombe



