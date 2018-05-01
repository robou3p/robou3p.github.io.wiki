### Opis

Nastavitev širine med robotkovimi kolesi.

### Klic

`robot.setWidth();`

### Parametri

Vhodni:

`float` Širina med robotkovimi kolesi v m.

### Primer kode

```c
#include <Robot.h>

void setup() {
  // put your setup code here, to run once:
  robot.setWidth(0.086);      //nastavimo širino med kolesi na 0.086m
}

void loop() { 
  // put your main code here, to run repeatedly:
  robot.drive(0.25, 3.14);    //robotek se bo s temi nastavitvami peljal po krožnici
}
```

### Glej tudi

`robot.drive()`

### Opombe
Če robotku zamenjamo kolesa s širšimi, mu je potrebno ponovno nastaviti pravilno širino, saj tako zagotovimo, da se bo res peljal z nastavitvami, ki mu jih predpišemo, čeuporabimo funkcijo `robot.drive()`.