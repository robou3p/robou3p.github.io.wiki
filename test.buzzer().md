### Opis

Funkcija preko serijskega monitorja vodi uporabnika skozi postopek. Ob pravilnem delovanju brenčač 5 sekund oddaja zvoke. Izvajanje funkcije lahko med delovanjem prekinemo s pritiskom gumba na robotu. V primeru, da piskanja ne slišite, to pomeni, da brenčač ne deluje pravilno.

### Klic

`test.buzzer();`

### Vhodni parametri

Brez.

### Izhod 

Brez.

### Primer kode

```C
#include <Robot.h>
#include <Test.h>

void setup() {
  while (!Serial); //nic se ne zgodi, dokler serijski monitor ni odprt
  delay(100); //počaka 100 ms zaradi zagotavljanja stabilnosti delovanja
  test.buzzer(); //zažene test brenčača
}

void loop() {
  
}
```

### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

### Opombe

