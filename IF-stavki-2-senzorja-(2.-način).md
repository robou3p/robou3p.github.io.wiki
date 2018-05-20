### Opis

Enostaven način sledenja črti z uporabo if stavkov. Uporabljena sta 2 senzorja, ki sta na spodnji sliki obkrožena z rdečo.

<img width="200" alt="robot_2_sensors" src="https://user-images.githubusercontent.com/37081661/39862694-c418fa1e-5444-11e8-8b29-a1b80048a49e.png">

Znotraj `void.setup()` poteka kalibracija senzorjev za črto. Vedno pred sledenjem črti je potrebno te senzorje kalibrirati (bolj podroben opis kalibracije najdemo v primeru [kalibracija](https://github.com/robou3p/robou3p.github.io/wiki/Kalibracija)). 

Znotraj `void.loop()` pa je del programa za sledenje črti. Deluje tako, da preveri ali je kateri izmed senzorjev na črti. Na podlagi te informacije spreminja vrednost spremenljivke `rotate`, ki opisuje zavijanje robota in je na koncu uporabljena v funkciji `robot.drive()`. Če je na črti levi senzor, spremenljivko `rotate` povečamo in robot posledično začne zavijati levo. Če je na črti desni senzor, spremenljivko `rotate` zmanjšamo in robot posledično začne zavijati desno. V primeru, da noben izmed senzorjev ni na črti, spremenljivko `rotate` pustimo na vrednosti 0 in robot vozi naravnost.

### Koda

```C
#include <Robot.h>

int sensor_left_side = 0; //definicija spremenljivke, ki govori o stanju levega senzorja
int sensor_right_side = 0; //definicija spremenljivke, ki govori o stanju levega senzorja
int rotate = 0; //definicija spremenljivke, ki govori o rotaciji robota

void setup() {
  while (!robot.buttonPressed()); //čaka na pritisk tipke
  delay(250); //250 ms
  robot.motor[LEFT].setVoltage(1); //na levem motorju nastavi napetost 1 V
  robot.motor[RIGHT].setVoltage(-1); //na desnem motorju nastavi napetost -1 V
  robot.line.calibrate(2000); //kalibrira 2000ms
  robot.motor[LEFT].setVoltage(0); //na levem motorju nastavi napetost 0 V
  robot.motor[RIGHT].setVoltage(0); //na desnem motorju nastavi napetost 0 V
  while (!robot.buttonPressed()); //čaka na pritisk tipke
  delay(250);
}

void loop() {
  robot.line.getPosition(); //prebere stanje senzorjev in vrne lokacijo črte glede na robota
  sensor_left_side=bitRead(robot.line.getOnLine(),2); //shrani vrednost 1, če je levi senzor na črti in vrednost 0, če levi senzor ni na črti
  sensor_right_side=bitRead(robot.line.getOnLine(),5); //shrani vrednost 1, če je desni senzor na črti in vrednost 0, če desni senzor ni na črti

  rotate = 0;
  
  if(sensor_left_side == 1){ //če je levi senzor na črti
    rotate = rotate + 3.5; //povečanje spremenljivke rotate pomeni zavijanje v levo
  }
  else if(sensor_right_side == 1){ //če je desni senzor na črti
    rotate = rotate - 3.5; //zmanjšanje spremenljivke rotate pomeni zavijanje v desno
  }

  robot.drive(0.2, rotate); //vozi s hitrostjo 0.2 in izračunano rotacijo
}
```
### Glej tudi

[`robot.buttonPressed()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.buttonPressed())

[`robot.motor[].setVoltage()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.motor%5B%5D.setVoltage())

[`robot.line.calibrate()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.calibrate())

[`robot.line.getPosition()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.getPosition())

[`bitRead()`](https://www.arduino.cc/reference/en/language/functions/bits-and-bytes/bitread/)

[`robot.drive()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())

### Opombe
Delovanje tega programa je zelo podobno tistemu v [IF stavki 2 senzorja (1. način)](https://github.com/robou3p/robou3p.github.io/wiki/IF-stavki---2-senzorja-(1.-na%C4%8Din)). Namesto, da v if stavkih vsakič posebej uporabimo funkcijo `robot.drive()`, tu spreminjamo spremenljivko `rotate`. Ta govori o zavijanju robota.

### Video

[![Video: Sledenje črti z if stavki in 2 senzorjema (2. način)](https://user-images.githubusercontent.com/37081661/40278360-4b59396a-5c30-11e8-8e2c-556286b583d8.png)](https://www.youtube.com/watch?v=3ACIwUQuNQk "Click to Watch!")

