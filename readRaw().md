### Opis

readRaw() je funkcija knjižnice Distance, ki prebere vrednost na senzorjih za zaznavanje oddaljenosti robota od ovire.
Vrednosti nato shrani v javno (public) spremenljivko sensorsRaw[]
Možne vrednosti: [0-1023].

### Klic

`robot.distance.readRaw();`

### Vhodni parametri

Brez.

### Izhod

Brez.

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

[`robot.distance.sensorsRaw[];`](https://github.com/robou3p/robou3p.github.io/wiki/sensorsRaw%5B%5D)

###Opombe