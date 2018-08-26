### Opis

Robot v morsejevi abecedi zapiska SOS. Piska s pomočjo piezo brenčala, ki je na sliki obkrožen z rdečo.

<img width="200" alt="robot_buzzer_button" src="https://user-images.githubusercontent.com/37081661/39998125-67c2319c-5785-11e8-85f2-f870df6ee568.png">

V `void.setup()` program čaka na pritisk funkcijskega gumba, ki je na sliki obkrožen z zeleno.

V `void.loop()` je del programa, ki povzroča piskanje. V ta namen je uporabljena funkcija `robot.beep()`, kjer definiramo frekvenco in trajanje piska. Za premore med piski pa je uporabljena funkcija `delay()`.

### Koda

```C
#include <Robot.h>

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
  delay(250); 
}

void loop() {
  //črka S
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(300); //čaka 300ms (presledek po črki)
  
  //črka O
  robot.beep(600, 300); //pisk 600Hz 300ms (črta)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 300); //pisk 600Hz 300ms (črta)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 300); //pisk 600Hz 300ms (črta)
  delay(300); //čaka 300ms (presledek po črki)
  
  //črka S
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(100); //čaka 100ms (presledek znotraj črke)
  robot.beep(600, 100); //pisk 600Hz 100ms (pika)
  delay(700); //čaka 700ms (presledek po besedi)
}
```
### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

[`delay()`](https://www.arduino.cc/reference/en/language/functions/time/delay/)

### Opombe


### Video

[![Video: SOS - morsejeva abeceda](https://user-images.githubusercontent.com/37081661/40278434-424dcd08-5c31-11e8-8ed9-f118ba0770d8.png)](https://www.youtube.com/watch?v=JOHv9wyeZqY "Click to Watch!")

