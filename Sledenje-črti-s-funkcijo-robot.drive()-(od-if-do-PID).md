### 1. NAČIN


## Opis

Blablalba

## Koda

```C
#include <Robot.h>

int sensor_left_side = 0; //definicija spremenljivke, ki govori o stanju levega senzorja
int sensor_right_side = 0; //definicija spremenljivke, ki govori o stanju levega senzorja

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
  
  if(sensor_left_side == 1){ //če je levi senzor na črti
    robot.drive(7, 25); //ob vožnji zavijaj levo
  }
  else if(sensor_right_side == 1){ //če je desni senzor na črti
    robot.drive(7, -25); //ob vožnji zavijaj desno
  }
  else{
    robot.drive(7, 0); //vozi naravnost
  }
}
```
## Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[bitRead()]

[robot.drive()]

##Opombe

BlaBla


#### 2. NAČIN


## Opis

Blablalba

## Koda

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
    rotate = rotate + 25; //povečanje spremenljivke rotate pomeni zavijanje v levo
  }
  else if(sensor_right_side == 1){ //če je desni senzor na črti
    rotate = rotate - 25; //zmanjšanje spremenljivke rotate pomeni zavijanje v desno
  }

  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
## Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[bitRead()]

[robot.drive()]

##Opombe

BlaBla

