### Opis

sensorsRaw[] je javna spremenljivka knjižnice Distance v katero se shranjujejo vrednosti senzorjev za zaznavanje oddaljenosti od ovire.

### Klic

`senzor1 = robot.distance.sensorsRaw[0];`  <br/>Prikazan je klic za en senzor medtem ko jih je na robotu 6.

### Parametri

### Vhodni parametri

Brez.

### Izhodi

`int16_t` V spremenljivki je shranjenih 6 vrednosti [0-1023]

### Primer kode

```C
#include <Distance.h>
#include <Robot.h>
float senzor[6];
void setup() {
}

void loop() {
  robot.distance.readRaw();//Robot prebere vrednosti na senzorjih.
  for (int i = 0; i < 6; i++)
  {
      senzor[i] = robot.distance.sensorsRaw[i];//Iz javne spremenljivke knjižnice prepišemo vrednosti v našo spremenljivko.
  }
  for (int i = 0; i < 6; i++)
  {
      Serial.print("senzor ");  //Izpis vrednosti na senzorjih
      Serial.print(i);          //
      Serial.print(": ");       //
      Serial.println(senzor[i]);//
  }
  Serial.print("\n");
  delay(1000);//Počakamo 1 sekundo za lažje branje izpisanih podatkov.
}
```

### Glej tudi

[`robot.distance.readRaw()`](https://github.com/robou3p/robou3p.github.io/wiki/readRaw())


### Opombe
Za pregled vrednosti vseh senzorjev je v primeru kode uporabljena for zanka