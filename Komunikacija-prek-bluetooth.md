### Opis

Robot komunicira s PC preko bluetooth povezave. 

Spodnji primer deluje kot ura. Vsako sekundo robot zapiska in na serijskem monitorju PC-ja izpiše, koliko sekund je preteklo od pritiska funkcijskega gumba.

V `void.setup()` se nastavi hitrost komunikacije prek bluetooth. Temu sledi vrstica, ki povzroči čakanje na pritisk funkcijskega gumba.

V `void.loop()` se spremenljivka `t` izpiše na serijske monitorju z uporabo funkcije `Serial1.println()`. Nato robot zapiska, čaka 1 sekundo in spremenljivko t poveča za 1. To se ponavlja v neskončni zanki.

### Koda

```C
#include <Robot.h>

int t = 0; //deklaracija spremenljivke t

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
  Serial1.begin(115200); //nastavi hitrost prenosa podatkov
}

void loop() {
  Serial1.println(t); //izpiše t na serijskem monitorju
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
Za razliko od [komunikacije preko USB](https://github.com/robou3p/robou3p.github.io/wiki/Komunikacija-prek-USB), se vse funkcije `Serial` spremenijo v `Serial1`. Tako uporabimo namesto `Serial.begin()` kar `Serial1.begin()` in namesto `Serial.println()` kar `Serial1.println()`.

Preden lahko uporabimo zgornji program mora biti robot z računalnikom povezan. Na operacijskem sistemu Windows 10 ga povežemo pod Bluetooth & other devices/Add Bluetooth or other device.


### Video

[![Video: Komunikacija prek bluetooth](https://user-images.githubusercontent.com/37081661/40278463-a3fffd00-5c31-11e8-8e42-652bc7927ef1.png)](https://www.youtube.com/watch?v=WHSrVs9ognU "Click to Watch!")
