### Opis



### Koda

```C
#include <Robot.h>
#include <Test.h>

void setup() {
  while (!Serial); //nic se ne zgodi dokler serijski monitor ni odprt
  Serial.println("Zapuscas setup!");
}

void loop() {

  if(robot.buttonPressed()){ //ob pritisku gumba se zacnejo izvajati testi po vrsti
    delay(1000); //zakasnitev za debouncing

    Serial.println("--- ZAČETEK TESTA LEVEGA MOTORJA ---");
    Serial.println();
    test.motor(LEFT);
    Serial.println("--- KONEC TESTA LEVEGA MOTORJA ---");
    Serial.println();
    delay(2000);

    Serial.println("--- ZAČETEK TESTA DESNEGA MOTORJA ---");
    Serial.println();
    test.motor(RIGHT);
    Serial.println("--- KONEC TESTA DESNEGA MOTORJA ---");
    Serial.println();
    delay(2000);

    Serial.println("--- ZAČETEK TESTA SENZORJEV ZA RAZDALJO ---");
    Serial.println();
    test.distance();
    Serial.println("--- KONEC TESTA SENZORJEV ZA RAZDALJO ---");
    Serial.println();
    delay(2000);

    Serial.println("--- ZAČETEK TESTA SENZORJEV ZA SVETLOBO ---");
    Serial.println();
    test.line();
    Serial.println("--- KONEC TESTA SENZORJEV ZA SVETLOBO ---");
    Serial.println();
    delay(2000);

    Serial.println("--- ZAČETEK TESTA BRENČAČA ---");
    Serial.println();
    test.buzzer();
    Serial.println("--- KONEC TESTA BRENČAČA ---");
    Serial.println();
    delay(2000);

    Serial.println("--- ZAČETEK TESTA BATERIJE ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.battery();
    Serial.println("--- KONEC TESTA BATERIJE ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja  
  }

  delay(10); //zakasnitev za zagotavljanje stabilnosti delovanja
}
```
### Glej tudi

[`test.motor()`](https://github.com/robou3p/robou3p.github.io/wiki/test.motor())

[`test.distance()`](https://github.com/robou3p/robou3p.github.io/wiki/test.distance())

[`test.line()`](https://github.com/robou3p/robou3p.github.io/wiki/test.line())

[`test.buzzer()`](https://github.com/robou3p/robou3p.github.io/wiki/test.buzzer())

[`test.battery()`](https://github.com/robou3p/robou3p.github.io/wiki/test.battery())

### Opombe



