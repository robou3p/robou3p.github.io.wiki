# 1. NAČIN

### Opis

Gre za najenostavnejši način sledenja črti. Kot vedno je potrebno pred vožnjo robota kalibrirati, kar storimo v void.setup(). V vodi.loop() pa je program za slednje črti. Pri tem načinu uporabljamo le 2 senzorja, enega na levi in enega na desni strani robota. Program deluje tako, da preverimo ali je kateri izmed senzorjev na črti. Če je na črti levi senzor, robot začne zavijati levo. Če je na črti desni senzor, robot začne zavijati desno. V primeru, da noben izmed senzorjev ni na črti, robot vozi naravnost.

### Koda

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
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[bitRead()]

[robot.drive()]

### Opombe

BlaBla


# 2. NAČIN

Delovanje tega programa je zelo podobno tistemu v 1. načinu. Namesto, da v if stavkih vsakič posebej uporabimo funkcijo drive, tu raje spreminjamo le spremenljivko rotate. Ta govori o zavijanju robota. V funkciji robot.drive() jo na koncu uporabimo, da začne robot zavijati v pravo smer. Spremenljivka rotate v vsakem loop-u postavljena na 0, saj ne želimo, da se v njej akumulirajo vrednosti iz prejšnjih loop-ov.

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
    rotate = rotate + 25; //povečanje spremenljivke rotate pomeni zavijanje v levo
  }
  else if(sensor_right_side == 1){ //če je desni senzor na črti
    rotate = rotate - 25; //zmanjšanje spremenljivke rotate pomeni zavijanje v desno
  }

  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[bitRead()]

[robot.drive()]

### Opombe

BlaBla


# 3. NAČIN

Pri tem načinu začnemo spremljati stanja vseh 8 senzorjev na robotu. Podobno kot pri 2. načinu spreminjamo spremenljivko rotate. Ta na koncu programa v funkciji robot.drive() določa, kakšno je zavijanje robota. Razlika od 2. načina je ta, da glede na to kateri senzor je na črti, prištevamo/odštevamo različne vrednosti. Ko je v stiku s črto eden izmed najbolj notranjih senzorjev na levi ali desni, spremenljivki rotate prištejemo/odštejemo le vrednost 5. Sredina robota v tem primeru ni daleč od črte, zato ni potrebno zaviti veliko. Če pa je v stiku s črto eden izmed najbolj zunanjih senzorjev na levi ali desni pa se prišteje/odšteje vrednost 35. Sredina robot je takrat namreč daleč od črte, zato je potrebno zaviti močno.

### Koda

```C
#include <Robot.h>

int sensor_left_side_1 = 0; //definicija spremenljivke, ki govori o stanju najbolj notranjega senzorja na levi strani
int sensor_left_side_2 = 0; //definicija spremenljivke, ki govori o stanju 2. najbolj notranjega senzorja na levi strani
int sensor_left_side_3 = 0; //definicija spremenljivke, ki govori o stanju 3. najbolj notranjega senzorja na levi strani
int sensor_left_side_4 = 0; //definicija spremenljivke, ki govori o stanju najbolj zunanjega senzorja na levi strani
int sensor_right_side_1 = 0; //definicija spremenljivke, ki govori o stanju najbolj notranjega senzorja na desni strani
int sensor_right_side_2 = 0; //definicija spremenljivke, ki govori o stanju 2. najbolj notranjega senzorja na desni strani
int sensor_right_side_3 = 0; //definicija spremenljivke, ki govori o stanju 3. najbolj notranjega senzorja na desni strani
int sensor_right_side_4 = 0; //definicija spremenljivke, ki govori o stanju najbolj zunanjega senzorja na desni strani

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

  sensor_left_side_1=bitRead(robot.line.getOnLine(),3); //shrani vrednost 1, če je najbolj notranji senzor na levi strani na črti in vrednost 0, če ta ni na črti
  sensor_right_side_1=bitRead(robot.line.getOnLine(),4); //shrani vrednost 1, če je najbolj notranji senzor na desni strani na črti in vrednost 0, če ta ni na črti
  
  sensor_left_side_2=bitRead(robot.line.getOnLine(),2); //shrani vrednost 1, če je 2. najbolj notranji senzor na levi strani na črti in vrednost 0, če ta ni na črti
  sensor_right_side_2=bitRead(robot.line.getOnLine(),5); //shrani vrednost 1, če je 2. najbolj notranji senzor na desni strani na črti in vrednost 0, če ta ni na črti

  sensor_left_side_3=bitRead(robot.line.getOnLine(),1); //shrani vrednost 1, če je 3. najbolj notranji senzor na levi strani na črti in vrednost 0, če ta ni na črti
  sensor_right_side_3=bitRead(robot.line.getOnLine(),6); //shrani vrednost 1, če je 3. najbolj notranji senzor na desni strani na črti in vrednost 0, če ta ni na črti

  sensor_left_side_4=bitRead(robot.line.getOnLine(),0); //shrani vrednost 1, če je najbolj zunanji senzor na levi strani na črti in vrednost 0, če ta ni na črti
  sensor_right_side_4=bitRead(robot.line.getOnLine(),7); //shrani vrednost 1, če je najbolj zunanji senzor na desni strani na črti in vrednost 0, če ta ni na črti
  
  rotate = 0;
  
  if(sensor_left_side_1 == 1){ //če je najbolj notranji senzor na levi strani na črti
    rotate = rotate + 5; //malo poveča spremenljivko rotate, kar pomeni malo zavijanja v levo
  }
  else if(sensor_right_side_1 == 1){ //če je najbolj notranji senzor na desni strani na črti
    rotate = rotate - 5; //malo zmanjša spremenljivko rotate, kar pomeni malo zavijanja v desno
  }
  
  else if(sensor_left_side_2 == 1){
    rotate = rotate + 15;
  }
  else if(sensor_right_side_2 == 1){
    rotate = rotate - 15;
  }
  
  else if(sensor_left_side_3 == 1){
    rotate = rotate + 25;
  }
  else if(sensor_right_side_3 == 1){
    rotate = rotate - 25;
  }
  
  else if(sensor_left_side_4 == 1){ //če je najbolj zunanji senzor na levi strani na črti
    rotate = rotate + 35; //močno poveča spremenljivko rotate, kar pomeni močno zavijanja v levo
  }
  else if(sensor_right_side_4 == 1){ //če je zunanji notranji senzor na desni strani na črti
    rotate = rotate - 35; //močno zmanjša spremenljivko rotate, kar pomeni močno zavijanja v desno
  }
  
  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[bitRead()]

[robot.drive()]

### Opombe

BlaBla


# 4. NAČIN

Temu načinu krmiljenja pravimo P krmiljenje. Koda spodaj je precej krajša od kode v 3. primeru, čeprav je njun pomen zelo podoben. Kot v prejšnjih primerih spreminjamo spremenljivko rotate tako, da če je robot preveč na levi zavije desno. Razlika pa je v tem, da pri tem načinu ne spremljamo stanja posameznih senzorjev. Raje uporabimo kar funkcijo `robot.line.getPosition()`, ki vrne odmik črte od sredine robota. Iz odmika lahko ugotovimo v katero smer in kako močno zaviti. Če je odmik od sredine velik mora robot močno zaviti. Vrednost odmika je pomnožena s konstanto -1 (označujemo jo tudi s kp). To pa zato, da robot zavije desno, ko je preveč na levi, in ne obratno. Konstanta kp določa, hitrost odziva na odmik robota. Prevelika vrednost povzroči nestabilno vožnjo (premočno zavijanje), premajhna pa prepočasen odziv in padec iz črte (premajhno zavijanje).

### Koda

```C
#include <Robot.h>

int rotate = 0; //definicija spremenljivke, ki govori o rotaciji robota
float error = 0; //definicija spremenljivke, ki govori o napaki (odstopanju sredine robota od črte)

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
  error = robot.line.getPosition()*1000;  //prebere stanje senzorjev in vrne lokacijo črte glede na robota [mm]
  
  rotate = - 1 * error; //odmik pomnožimo s konstanto -> večji odmik od sredine robota pomeni močnejše zavijanje
  
  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[robot.drive()]

### Opombe

BlaBla


# 5. NAČIN

Temu načinu krmiljenja pravimo PI krmiljenje. Koda je podobna tisti iz 4. načina, le da izračunamo še integral napake in ga uporabimo za izračun spremenljivke rotate. Integral izračunamo tako, da seštevamo vse prejšnje odmike. To povzroči, da sčasoma seštevek majhnih odmikov postane dovolj velik, s čimer se tudi majhne odmike popravi. Integral omejimo, saj bi v nasprotnem primeru njegova vrednost lahko preveč narasla. Pri izračunu spremenljivke rotate tudi integral pomnožimo s konstanto (ki). 

### Koda

```C
#include <Robot.h>

int rotate = 0; //definicija spremenljivke, ki govori o rotaciji robota
float error = 0; //definicija spremenljivke, ki govori o napaki (odstopanju sredine robota od črte)
float integral = 0;  //definicija spremenljivke, ki govori o integralu napake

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
  error = robot.line.getPosition()*1000;  //prebere stanje senzorjev in vrne lokacijo črte glede na robota [mm]
  integral = constrain(integral + error, - 5, 5); //integral  dobimo kot seštevek napak pri čemer ga omejimo med -5 in 5, da ne naraste preveč 

  rotate = - 1 * error - 0.5 * integral; //odmik in integral pomnožimo s svojima konstantama -> večja vrednost rotate pomeni močnejše zavijanje

  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[robot.drive()]

### Opombe

BlaBla


# 6. NAČIN

Temu načinu krmiljenja pravimo PID krmiljenje. Kodi iz 5. načina tu dodamo še spremembo odmika, ki je izračunana iz prejšnjega in zdajšnjega odmika od sredine robota. Kadar je sprememba odmika velika se bo precej spremenila tudi spremenljivka rotate. Tudi sprememba odmika je pomnožena s konstanto - 0.5 (kd). Z dodatkom tega faktorja h krmiljenju zmanjšamo nihanje robota. Prav tako to omogoči povečanje koeficienta kp, kar zagotovi hitrejši odziv. 

### Koda

```C
#include <Robot.h>

int rotate = 0; //definicija spremenljivke, ki govori o rotaciji robota
float error = 0; //definicija spremenljivke, ki govori o napaki (odstopanju sredine robota od črte)
float integral = 0;  //definicija spremenljivke, ki govori o integralu napake
float old_error = 0;
float difference = 0;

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
  error = robot.line.getPosition()*1000;  //prebere stanje senzorjev in vrne lokacijo črte glede na robota [mm]
  integral = constrain(integral + error, - 5, 5); //integral  dobimo kot seštevek napak pri čemer ga omejimo med -5 in 5, da ne naraste preveč 
  difference = error - old_error;
  old_error = error;

  rotate = - 1 * error - 0.5 * integral - 0.5 * difference; //odmik, integral in spremembo odmika pomnožimo s svojimi konstantami -> večja vrednost rotate pomeni močnejše zavijanje

  robot.drive(7, rotate); //vozi s hitrostjo 5 in izračunano rotacijo
}
```
### Poglej tudi

[robot.buttonPressed()]

[robot.motor[].setVoltage()]

[robot.line.calibrate()]

[robot.line.getPosition()]

[robot.drive()]

### Opombe

BlaBla
