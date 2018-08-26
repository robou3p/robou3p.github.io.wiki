### Opis

Robot komunicira s PC preko USB povezave. 

Spodnji primer deluje kot ura. Vsako sekundo robot zapiska in na serijskem monitorju PC-ja izpiše, koliko sekund je preteklo od pritiska funkcijskega gumba.

V `void.setup()` se nastavi hitrost komunikacije prek USB. Temu sledi vrstica, ki povzroči čakanje na pritisk funkcijskega gumba.

V `void.loop()` se spremenljivka `t` izpiše na serijske monitorju z uporabo funkcije `Serial.println()`. Nato robot zapiska, čaka 1 sekundo in spremenljivko t poveča za 1. To se ponavlja v neskončni zanki.

### Koda

```C
#include <Robot.h>

int t = 0; //deklaracija spremenljivke t

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
  Serial.begin(115200); //nastavi hitrost prenosa podatkov
}

void loop() {
  Serial.println(t); //izpiše t na serijskem monitorju
  robot.beep(600, 100); //pisk 600Hz 100ms
  delay(1000); //čaka 1 sekundo
  t = t + 1; //poveča t za 1
}
```
### Glej tudi

[`Serial.begin()`](https://www.arduino.cc/en/serial/begin)

[`Serial.println()`](https://www.arduino.cc/en/Serial/Println)

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

[`delay()`](https://www.arduino.cc/reference/en/language/functions/time/delay/)

### Opombe


### Video

[![Video: Komunikacija prek USB](https://user-images.githubusercontent.com/37081661/40278458-9f1438f6-5c31-11e8-8b94-54544d407f1e.png)](https://www.youtube.com/watch?v=YHa7TCUt8Bs "Click to Watch!")
