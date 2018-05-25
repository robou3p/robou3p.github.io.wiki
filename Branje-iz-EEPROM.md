### Opis



### Koda

```C
#include <EEPROM.h> //pomembno je, da vključimo knjižnico za manipulacijo pomnilnika EEPROM
#include <Robot.h>

void setup() {
  int d = 0; //začasna spremenljivka za hranjenje podatkov, ki se izpisujejo
  int address = 0; //začetni EEPROM naslov
  while (!Serial); //nič se ne zgodi, dokler serijski monitor ni odprt

  for (int i = 0; i < 12; i++){
    EEPROM.get(address, d); //prebere spremenljivko tipa int na naslovu address in jo spravi v d
    Serial.println(d); //izpis prebranega na serijski monitor
    address += sizeof(int); //kazalec za mesto shranjevanja premaknemo naprej za velikost podatka
  }
}

void loop() {

}
```
### Glej tudi



### Opombe



