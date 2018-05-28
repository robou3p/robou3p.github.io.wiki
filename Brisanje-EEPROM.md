### Opis

Spodaj napisana koda pobriše celoten EEPROM pomnilnik robota. Po želji se lahko spremeni spremenljivki "od" in "do". S tem določamo začetni in končni naslov brisanja.

### Koda

```C
#include <EEPROM.h> //pomembno je, da vključimo knjižnico za manipulacijo pomnilnika EEPROM
#include <Robot.h>

void setup() {
  int od = 0; //naslov kjer se začne brisanje
  int do = EEPROM.length(); //naslov kjer se konča brisanje (v tem primeru do konca pomnilnika)

  for (int i = od ; i <  do; i++) {
    EEPROM.write(i, 0); //podatke prepisujemo z 0
  }
  robot.beep(200,500); //opozorilo uporabnika o koncu brisanja
}

void loop() {

}
```
### Glej tudi

[EEPROMWrite](https://www.arduino.cc/en/Tutorial/EEPROMWrite)

### Opombe

EEPROM pomnilnik robota se ob izklopu napajanja ne izbriše.

