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
Če robotku zamenjamo kolesa s širšimi ali ožjimi, mu je potrebno v `void setup`ponovno nastaviti pravilno širino s funkcijo `robot.setWidth()`, saj tako zagotovimo, da bo res krožil s hitrostjo, ki mu jih predpišemo. Funkcijo se lahko uporabi le, če na robotka namestimo druga kolesa, saj je v knjižnici že zapisana osnovna širina 0.086m, ki bo uporabljena, če širine ne spremenimo ročno.