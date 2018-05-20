### Opis

Robot zaigra melodijo Harry Potter filmov. Piska s pomočjo piezo brenčala, ki je na sliki obkrožen z rdečo.

<img width="200" alt="robot_buzzer_button" src="https://user-images.githubusercontent.com/37081661/39998125-67c2319c-5785-11e8-85f2-f870df6ee568.png">

Na začetku programa so definirani vektorji, ki vsebujejo frekvence not v različnih oktavah. Zapis c[4] pomeni, c nota v četrti oktavi. Pod vektorji sta definirani izbrana oktava in tempo melodije.

V `void.setup()` program čaka na pritisk funkcijskega gumba, ki je na sliki obkrožen z zeleno.

V `void.loop()` je del programa, ki povzroča piskanje. V ta namen je uporabljena funkcija `robot.beep()`, kjer definiramo frekvenco in trajanje piska. Za premore med piski pa je uporabljena funkcija `delay()`.

### Koda

```C
#include <Robot.h>

//note od 0. do 8. oktave
int c[9] = {16, 33, 65, 131, 262, 523, 1047, 2093, 4186}; //c nota
int c_s[9] = {17, 35, 69, 139, 277, 554, 1109, 2217, 4435}; //c# nota
int d[9] = {18, 37, 73, 147, 294, 588, 1175, 2349, 4699}; //d nota
int d_s[9] = {20, 39, 78, 156, 311, 622, 1245, 2489, 4978}; //d# nota
int e[9] = {21, 41, 82, 165, 330, 659, 1319, 2637, 5274}; //e nota
int f[9] = {22, 44, 87, 175, 349, 699, 1397, 2794, 5588}; //f nota
int f_s[9] = {23, 46, 93, 185, 370, 740, 1480, 2960, 5920}; //f# nota
int g[9] = {25, 49, 98, 196, 392, 784, 1568, 3136, 6272}; //g nota
int g_s[9] = {26, 52, 104, 208, 415, 831, 1661, 3322, 6645}; //g# nota
int a[9] = {28, 55, 110, 220, 440, 880, 1760, 3520, 7040}; //a nota
int a_s[9] = {29, 58, 117, 233, 466, 932, 1965, 3729, 7459}; // a# nota
int b[9] = {31, 62, 124, 247, 494, 988, 1976, 3951, 7902}; //b (oziroma h) nota

int octave = 5; //definira izbrano oktavo
int tempo = 1500; //definira tempo

void setup() {
  while(!robot.buttonPressed()); //čaka na pritisk tipke
  delay(250);
}

void loop() {
  robot.beep(b[octave-1], tempo/4);
  robot.beep(e[octave], 3*tempo/8);
  robot.beep(g[octave], tempo/8);
  robot.beep(f_s[octave], tempo/4);
  robot.beep(e[octave], tempo/2);
  robot.beep(b[octave], tempo/4);
  robot.beep(a[octave], 3*tempo/4);
  robot.beep(f_s[octave], 3*tempo/4);
  robot.beep(e[octave], 3*tempo/8);
  robot.beep(g[octave], tempo/8);
  robot.beep(f_s[octave], tempo/4);
  robot.beep(d_s[octave], tempo/2);
  robot.beep(f[octave], tempo/4);
  robot.beep(b[octave-1], 3*tempo/4);
  delay(tempo/2);
  robot.beep(b[octave-1], tempo/4);
  robot.beep(e[octave], 3*tempo/8);
  robot.beep(g[octave], tempo/8);
  robot.beep(f_s[octave], tempo/4);
  robot.beep(e[octave], tempo/2);
  robot.beep(b[octave], tempo/4);
  robot.beep(d[octave+1], tempo/2);
  robot.beep(c_s[octave+1], tempo/4);
  robot.beep(c[octave+1], tempo/2);
  robot.beep(g_s[octave], tempo/4);
  robot.beep(c[octave+1], 3*tempo/8);
  robot.beep(a[octave], tempo/8);
  robot.beep(g_s[octave], tempo/4);
  robot.beep(b[octave-1], tempo/2);
  robot.beep(g[octave], tempo/4);
  robot.beep(e[octave], 3*tempo/4);
  delay(5000);
}
```
### Glej tudi

[`robot.beep()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.beep())

[`delay()`](https://www.arduino.cc/reference/en/language/functions/time/delay/)

### Opombe


### Video

[![Video: Melodija: Harry Potter](https://user-images.githubusercontent.com/37081661/40278456-98e372c6-5c31-11e8-8266-454a8b383559.png)](https://www.youtube.com/watch?v=X2lhlzNQxB4 "Click to Watch!")
