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

    Serial.println("--- ZAČETEK TESTA BATERIJE ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.battery();
    Serial.println("--- KONEC TESTA BATERIJE ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    Serial.println("--- ZAČETEK TESTA LEVEGA MOTORJA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.motor(LEFT);
    Serial.println("--- KONEC TESTA LEVEGA MOTORJA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    Serial.println("--- ZAČETEK TESTA DESNEGA MOTORJA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.motor(RIGHT);
    Serial.println("--- KONEC TESTA DESNEGA MOTORJA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    Serial.println("--- ZAČETEK TESTA BRENČAČA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.buzzer();
    Serial.println("--- KONEC TESTA BRENČAČA ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    Serial.println("--- ZAČETEK TESTA SENZORJEV ZA RAZDALJO ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.distance();
    Serial.println("--- KONEC TESTA SENZORJEV ZA RAZDALJO ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    Serial.println("--- ZAČETEK TESTA SENZORJEV ZA SVETLOBO ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    test.line();
    Serial.println("--- KONEC TESTA SENZORJEV ZA SVETLOBO ---");
    Serial.println(); //izpis prazne vrstice na serijski monitor za lepši pregled
    delay(2000); //zakasnitev za zagotavljanje stabilnosti delovanja

    //To spodaj ne deluje na 2. verziji robota
    /*
    test.temp();
    test.mag();
    test.accel();
    test.gyro();
    */
  }

  delay(10); //zakasnitev za zagotavljanje stabilnosti delovanja
}

```
### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())



### Opombe



