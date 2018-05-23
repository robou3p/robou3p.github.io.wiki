### Opis

Robot vozi po progi in z vsakim opravljenim krogom spremeni vrednosti parametrov tako, da bo vožnja naslednjič čim boljša. Parametri, ki jih spreminja so parametri PID krmiljenja (proporcionalni koeficient – kp , integracijski koeficient – ki in diferencialni koeficient – kd) ter hitrost vožnje. Spreminjanje parametrov poteka na podlagi informacij o odvodu časa, potrebnega za krog po posameznem parametru. Vsak krog je spremenjen le en parameter.

Robotu definiramo parametre vožnje prvih 6 krogov, ki jih ta prevozi s pomočjo funkcije `robot.drive()`.  Za prvi krog se šteje že del kroga od koder robot začne vožnjo pa do ciljne črte. Drugi krog se ponovi z enakimi parametri. Tretji krog nekoliko spremeni kp v poljubno smer. Četrti krog spremeni ki, peti krog kd in šesti krog hitrost. 

Na podlagi časov prvih 6 krogov se izračunajo odvodi časa po posameznih parametrih. Prvi odvodi nam govorijo o tem, v katero smer je naslednjič smiselno spremeniti posamezne parametre. 

Sedmi krog algoritem kp poveča ali zmanjša na podlagi informacije o odvodu časa, potrebnega za krog po kp. Osmi krog se na podlagi odvoda časa, potrebnega za krog po ki odloči ali naj ki poveča ali zmanjša. To se nato ponovi še za kd in hitrost. Vse skupaj se v zanki ponavlja dokler robot ne pade iz proge.

Spreminjanje posameznih parametrov je omejeno z minimalno in maksimalno spremembo. S tem zagotovimo dve stvari. Približamo se hitrost konvergence algoritma, ki  deluje le na podlagi gradientnega spusta in pa zanesljivosti algoritma, ki parametre spreminja s konstantnimi koraki.

Ko robot pade iz proge začne z vožnjo nazaj dokler proge ponovno najde. Če eden od senzorjev zazna progo, se robot ustavi in ponovno začne voziti po progi. Parametri nadaljnje vožnje so parametri, s katerimi je robot še nazadnje uspešno prepeljal krog. V primeru, da proge ne najde se ustavi in čaka na pritisk funkcijskega gumba.

### Koda

```C
#include <Robot.h>

//-----PID-----
float err = 0; 
float integral = 0;
float dif = 0;
float old__err = 0;

float kp; //proportional coefficient
float ki; //integral coefficient
float kd; //derivative coefficient
float v; //speed
float kb = 0.01; //break coefficient

int integral_constrain = 5; //constrains the integral between - and + this variable

//-----TIME STUFF-----
float vs_duration; //duration of void_setup() execution
float vl_time; //time startig at the beginning of void_loop()

float lap_timestamp; //contains time of crossing the start/finish line
float timestamp_old = 0;
float timestamp_new = 0;
float lap_time = 0; //lap time in [ms]

float lap_time_now = 0; //lap time of this lap
float lap_time_before_1 = 0; //lap time of the lap before this one
float lap_time_before_2 = 0; //lap time of the lap before 2 laps

float warning_timestamp; //timestamp of when the robot almost went of the track

//-----DRIVE PARAMETERS AND DERIVATIVES-----
float parameters[8][10]; //2D array containing values of parameters kp, ki, kd, v and their derivatives
float deriv_kp = 0; //derivative of parameter kp
float deriv_ki = 0; //derivative of parameter ki
float deriv_kd = 0; //derivative of parameter kd
float deriv_v=0; //derivative of parameter v
float delta_kp; //change of parameter kp
float delta_ki; //change of parameter ki
float delta_kd; //change of parameter kd
float delta_v; //change of parameter v

float kp_min_step = 0.005; //minimal step of parameter kp
float kp_max_step = 0.02; //maximal step of parameter kp
float lr_kp = 0.002; //learning rate for parameter kp
int alpha_kp = 2; //reduction of steps and learning rate during learning (1-minimal reduction, 5-maximal advised reduction)

float ki_min_step = 0.001; //minimal step of parameter ki
float ki_max_step = 0.006; //maximal step of parameter ki
float lr_ki = 0.004; //learning rate for parameter ki
int alpha_ki = 2; //reduction of steps and learning rate during learning (1-minimal reduction, 5-maximal advised reduction)

float kd_min_step = 0.005; //minimal step of parameter kd
float kd_max_step = 0.01; //maximal step of parameter kd
float lr_kd = 0.001; //learning rate for parameter kd
int alpha_kd = 2; //reduction of steps and learning rate during learning (1-minimal reduction, 5-maximal advised reduction)

float v_min_step = 0.005; //minimal step of parameter v
float v_max_step = 0.1; //maximal step of parameter v
float lr_v = 0.5; //learning rate for parameter v
int alpha_v = 2; //reduction of steps and learning rate during learning (1-minimal reduction, 5-maximal advised reduction)

//-----OTHER-----
int out = 0; //indicates weather the robot has not fallen off the track (out=0) or it has fallen of the track (out=1)

int i = 0;
int j = 0;
int k = 0;

int sensors[7]; //array telling us weather each of the 8 sensors is on the line or not
int sensors_sum; //tells us the number of sensors on the line

int lap_id = 1; //laps are numbered with sequential nuberes in order to identify them
int lap_number = 0; //number of lap the robot is driving 
int crossed_line = 0; //is 1 only in the loop when the start/finish line is crossed

int off_track_threshold=40; //determines how fast the robot is considered off the track (larger integer -> longer of the track)
int warning =0; //is 1 when the robot almost went of the track
int out_number=0; //number of time the robot went of the track

int initial_laps = 1; //is 1 for the initial laps with predetermined parameters, later it is 0

void print_lap_data(int lap_number, float lap_time_now, float kp, float ki, float kd, float v){
  Serial1.print("Across the line! Lap ");Serial1.print(lap_number);Serial1.print(" data:");
  Serial1.print("   lap_time = ");Serial1.print(lap_time_now);
  Serial1.print("   kp = ");Serial1.print(kp);
  Serial1.print("   ki = ");Serial1.print(ki);
  Serial1.print("   kd = ");Serial1.print(kd);
  Serial1.print("   v = ");Serial1.println(v);
}


void setup() {
  
  Serial1.begin(115200); //sets data transmission rate for bluetooth
  
//__________________________________________________
//CALIBRATING
  while (!robot.buttonPressed()); //wait until the button is pressed
  delay(250);
  robot.motor[LEFT].setVoltage(1.25);  //this and the next line: spin the wheels in the opposite direction for sensors to cross the line multiple times
  robot.motor[RIGHT].setVoltage(-1.25);
  robot.line.calibrate(1800); //calibrate for 1800ms
  robot.motor[LEFT].setVoltage(0); //this and the next line: stop both wheels
  robot.motor[RIGHT].setVoltage(0);
  while (!robot.buttonPressed()); //wait until the button is pressed
  delay(250);
//__________________________________________________

//__________________________________________________
//INITIAL VALUES
  parameters[0][1]=0.15; parameters[1][1]=0.03; parameters[2][1]=0.01; parameters[3][1]=0.5; //defining parameters for the 1st lap
  parameters[0][2]=0.15; parameters[1][2]=0.03; parameters[2][2]=0.01; parameters[3][2]=0.5; //defining parameters for the 2nd lap
  parameters[0][3]=0.20; parameters[1][3]=0.03; parameters[2][3]=0.01; parameters[3][3]=0.5; //defining parameters for the 3rd lap
  parameters[0][4]=0.20; parameters[1][4]=0.01; parameters[2][4]=0.01; parameters[3][4]=0.5; //defining parameters for the 4th lap
  parameters[0][5]=0.20; parameters[1][5]=0.01; parameters[2][5]=0.02; parameters[3][5]=0.5; //defining parameters for the 5th lap
  parameters[0][6]=0.20; parameters[1][6]=0.01; parameters[2][6]=0.02; parameters[3][6]=0.65; //defining parameters for the 6th lap

  kp=parameters[0][1];
  ki=parameters[1][1];
  kd=parameters[2][1];
  v=parameters[3][1];
//__________________________________________________

  vs_duration=millis(); //time it took to execute void setup()
}


void loop() {
  vl_time=millis()-vs_duration; //time spent in the void loop()

//__________________________________________________
//SENSORS ON THE LINE
  for(int i=0; i<=7; i++){
    sensors[i]=bitRead(robot.line.getOnLine(),i); //reads weather the sensor i is on the line
  }
  sensors_sum=sensors[0]+sensors[1]+sensors[2]+sensors[3]+sensors[4]+sensors[5]+sensors[6]+sensors[7]; //number of sensors on the line
//__________________________________________________

//__________________________________________________
//PID DRIVING
  if (sensors_sum<=5){  //this is usually when the robot is on the track
    err = robot.line.getPosition()*1000; //distance from the middle of the robot to the line [mm]
    integral = constrain(integral + err, - integral_constrain, + integral_constrain); //constrain integral between min in max value
    dif = err - old__err;
    robot.drive(v - kb * abs(err), -(kp * err + ki * integral + kd * dif)); //define PID controlling
    old__err = err;
  }
  
  else if (sensors_sum>5){ //this happens usually when the robot crosses the start/finish line
    robot.line.getPosition(); //distance from the middle of the robot to the line [mm] ->in order for robot.drive to work
    robot.drive(v,0); //robot drives straight with the last defined speed
    lap_timestamp=vl_time; //stores the time when the robot drives off the start/finish line
  }   
//__________________________________________________



//__________________________________________________
//CALCULATING LAP TIME
  timestamp_old=timestamp_new; //stores the time when the robot drives off the start/finish line for the previous lap
  timestamp_new=lap_timestamp; //stores the time when the robot drives off the start/finish line
  lap_time=timestamp_new - timestamp_old; //calculates lap time

  if (lap_time>500){ //filtering lap times when the robot is driving over the start/finish line
    crossed_line = 1;
    lap_number += 1;
    lap_time_before_2 = lap_time_before_1; //lap time of the lap before 2 laps
    lap_time_before_1 = lap_time_now; //lap time of the previous lap
    lap_time_now = lap_time; //lap time of the this lap
  }
  
  if(lap_time_now==lap_time_before_1){ //if two consecutive lap times are identical, this causes problems -> we add a small constant to new lap time
    lap_time_now=lap_time_before_1+10;  
  }
//__________________________________________________

//__________________________________________________
//GRADIENT DESCENT / ADJUSTING DRIVING PARAMETERS
  if (crossed_line == 1 && out == 0){ 
      print_lap_data(lap_number, lap_time_now, kp, ki, kd, v);
      lap_id=lap_id + 1;
      
        if(lap_id == 2){ //parameters for second lap are defined here (1st lap is the one before the robot crosses the start/finish line for the first time)
            kp=parameters[0][2]; //reads predetermined parameter values from 2d array
            ki=parameters[1][2];
            kd=parameters[2][2];
            v=parameters[3][2];
            Serial1.println(" ");
        }

        else if(initial_laps==0){ //after the laps with predetermined parameters are over this section of code starts
          if(lap_id%4 == 3){
            delta_kp=-(lr_kp*parameters[4][lap_id-3]); //gradient descant for kp 
            if(abs(delta_kp)<=kp_min_step){
                delta_kp=(delta_kp/abs(delta_kp))*kp_min_step;
            }            
            if(abs(delta_kp)>kp_max_step){
                delta_kp=(delta_kp/abs(delta_kp))*kp_max_step;
            }

            kp=kp+delta_kp;
            
            ki=parameters[1][lap_id-1];
            kd=parameters[2][lap_id-1];
            v=parameters[3][lap_id-1];
            deriv_kp=0;
            deriv_ki=0;
            deriv_kd=0;
            deriv_v=(lap_time_now-lap_time_before_1)/(parameters[3][lap_id-1]-parameters[3][lap_id-2]); //calculating the derivative of v

            Serial1.print("   delta_kp = ");Serial1.println(delta_kp);
          }
          else if(lap_id%4 == 0){
            kp=parameters[0][lap_id-1];
            delta_ki=-(lr_ki*parameters[5][lap_id-3]); //gradient descant for ki
            if(abs(delta_ki)<=ki_min_step){
                delta_ki=(delta_ki/abs(delta_ki))*ki_min_step;
            }
            if(abs(delta_ki)>ki_max_step){
                delta_ki=(delta_ki/abs(delta_ki))*ki_max_step;
            }
            ki=ki+delta_ki;
            
            kd=parameters[2][lap_id-1];
            v=parameters[3][lap_id-1];
            deriv_kp=(lap_time_now-lap_time_before_1)/(parameters[0][lap_id-1]-parameters[0][lap_id-2]); //calculating the derivative of kp
            deriv_ki=0;
            deriv_kd=0;
            deriv_v=0;

            Serial1.print("   delta_ki = ");Serial1.println(delta_ki);
          }
          else if(lap_id%4 == 1){
            kp=parameters[0][lap_id-1];
            ki=parameters[1][lap_id-1];
            delta_kd=-(lr_kd*parameters[6][lap_id-3]); //gradient descant for kd 
            if(abs(delta_kd)<=kd_min_step){
                delta_kd=(delta_kd/abs(delta_kd))*kd_min_step;
            }
            if(abs(delta_kd)>kd_max_step){
                delta_kd=(delta_kd/abs(delta_kd))*kd_max_step;
            }
            kd=kd+delta_kd;
            
            v=parameters[3][lap_id-1];
            deriv_kp=0;
            deriv_ki=(lap_time_now-lap_time_before_1)/(parameters[1][lap_id-1]-parameters[1][lap_id-2]); //calculating the derivative of ki
            deriv_kd=0;
            deriv_v=0;

            Serial1.print("   delta_kd = ");Serial1.println(delta_kd);
          }
          else if(lap_id%4 == 2){
            kp=parameters[0][lap_id-1];
            ki=parameters[1][lap_id-1];
            kd=parameters[2][lap_id-1];
            delta_v=-(lr_v*parameters[7][lap_id-3]); //gradient descant for v 
            if(abs(delta_v)<=v_min_step){
                delta_v=(delta_v/abs(delta_v))*v_min_step;
            }
            if(abs(delta_v)>v_max_step){
                delta_v=(delta_v/abs(delta_v))*v_max_step;
            }
            v=v+delta_v;

            deriv_kp=0;
            deriv_ki=0;
            deriv_kd=(lap_time_now-lap_time_before_1)/(parameters[2][lap_id-1]-parameters[2][lap_id-2]); //calculating the derivative of kd
            deriv_v=0;
            Serial1.print("   delta_v = ");Serial1.println(delta_v);
          }
        }
        else if(initial_laps==1 && lap_id!=2){ //initial laps with predetermined parameters 
             if(lap_id%4 == 3){
                kp=parameters[0][3]; //reads predetermined parameter values from 2d array
                ki=parameters[1][3];
                kd=parameters[2][3];
                v=parameters[3][3];
                Serial1.print("   delta_kp = ");Serial1.println(parameters[0][3]-parameters[0][2]);
            }
            else if(lap_id%4 == 0){
                kp=parameters[0][4]; //reads predetermined parameter values from 2d array
                ki=parameters[1][4];
                kd=parameters[2][4];
                v=parameters[3][4];

                deriv_kp=(lap_time_now-lap_time_before_1)/(parameters[0][lap_id-1]-parameters[0][lap_id-2]); //calculating the derivative of kp
                deriv_ki=0;
                deriv_kd=0;
                deriv_v=0;
                Serial1.print("   delta_ki = ");Serial1.println(parameters[1][4]-parameters[1][3]);
            }
            else if(lap_id%4 == 1){
                kp=parameters[0][5]; //reads predetermined parameter values from 2d array
                ki=parameters[1][5];
                kd=parameters[2][5];
                v=parameters[3][5];
                deriv_kp=0;
                deriv_ki=(lap_time_now-lap_time_before_1)/(parameters[1][lap_id-1]-parameters[1][lap_id-2]); //calculating the derivative of ki
                deriv_kd=0;
                deriv_v=0;
                Serial1.print("   delta_kd = ");Serial1.println(parameters[2][5]-parameters[2][4]);
            }
            else if(lap_id%4 == 2){
                kp=parameters[0][6]; //reads predetermined parameter values from 2d array
                ki=parameters[1][6];
                kd=parameters[2][6];
                v=parameters[3][6];
                deriv_kp=0;
                deriv_ki=0;
                deriv_kd=(lap_time_now-lap_time_before_1)/(parameters[2][lap_id-1]-parameters[2][lap_id-2]); //calculating the derivative of kd
                deriv_v=0;
                Serial1.print("   delta_v = ");Serial1.println(parameters[3][6]-parameters[3][5]);
                initial_laps=0; //initial laps with predetermined parameter values are finished
            }
        }

      parameters[0][lap_id]=kp; //updating the 2d array with new values
      parameters[1][lap_id]=ki;
      parameters[2][lap_id]=kd;
      parameters[3][lap_id]=v;
      parameters[4][lap_id]=deriv_kp;
      parameters[5][lap_id]=deriv_ki;
      parameters[6][lap_id]=deriv_kd;
      parameters[7][lap_id]=deriv_v;
      
      lr_kp=lr_kp*(1-(float(alpha_kp)/100)); //reducing learning rate, min step and max step during learning to insure better predictability
      kp_min_step=kp_min_step*(1-(float(alpha_kp)/100)); 
      kp_max_step=kp_max_step*(1-(float(alpha_kp)/100)); 
      lr_ki=lr_ki*(1-(float(alpha_ki)/100)); 
      ki_min_step=ki_min_step*(1-(float(alpha_ki)/100));  
      ki_max_step=ki_max_step*(1-(float(alpha_ki)/100));
      lr_kd=lr_kd*(1-(float(alpha_kd)/100)); 
      kd_min_step=kd_min_step*(1-(float(alpha_kd)/100)); 
      kd_max_step=kd_max_step*(1-(float(alpha_kd)/100));
      lr_v=lr_v*(1-(float(alpha_v)/100)); 
      v_min_step=v_min_step*(1-(float(alpha_v)/100)); 
      v_max_step=v_max_step*(1-(float(alpha_v)/100));
      crossed_line=0; 
  }
//__________________________________________________

//__________________________________________________
//DRIVING WITH LAST GOOD PARAMETERS AFTER GOING OUT OF TRACK
  else if(out==1){
      kp=parameters[0][lap_id-1]; //read last good parameters from 2d array
      ki=parameters[1][lap_id-1];
      kd=parameters[2][lap_id-1];
      v=parameters[3][lap_id-1];
      if(crossed_line==1){
        print_lap_data(lap_number, lap_time_now, kp, ki, kd, v);
      }
  }
  crossed_line=0;
//__________________________________________________

//__________________________________________________
//OVERWRITE OLD VALUES IN 2D ARRAY
  if (lap_id == 10){ //due to limited memory the 2d array is limited in size -> we overwrite the old data we don't need any more
    for(int i=0; i<=7; i++){
      parameters[i][3]=parameters[i][7];
      parameters[i][4]=parameters[i][8];
      parameters[i][5]=parameters[i][9];
      parameters[i][6]=parameters[i][10]; 
    }
    lap_id=6; 
  }   
//__________________________________________________
 
//__________________________________________________
//ROBOT OUT OF TRACK
  if(sensors[0]==0 && sensors[1]==0 && sensors[2]==0 && sensors[3]==0 && sensors[4]==0 && sensors[5]==0 && sensors[6]==0 && sensors[7]==0){ //out of track if every sensor is off the track
    j=j+1;
    if(j==12 && kb<0.015){ //if the robot is of the track for 12 loops increase kb (break coefficient)
      kb=1.05*kb;
      if(kb>0.015){ //limit maximum value ofs break coefficent
        kb=0.015;
      }
      Serial1.print("nearly went off track -> kb=");Serial1.println(kb);
      warning=1;
      warning_timestamp=millis();
    }
    if(j>off_track_threshold){ //if the robot is of the track for __ loops stop the robot and find the track again
      robot.motor[LEFT].setVoltage(0); //stop left wheel
      robot.motor[RIGHT].setVoltage(0); //stop right wheel
      Serial1.println("ROBOT IS OFF TRACK!");
      robot.beep(1600,200); //make sound effect to warn about being off track
      delay(100);
      robot.beep(1300,200);
      delay(100);
      robot.beep(1000,500);
      
      out=1;
      j=0;
      off_track_threshold=off_track_threshold*3; //after going off track increase the threshold in order to keep robot driving without (or with fewer) interuptions later on
      out_number=out_number+1;
      
      for(int k=0; k<=10; k++){
        
        robot.line.getPosition();
        for(int i=0; i<=7; i++){
          sensors[i]=bitRead(robot.line.getOnLine(),i);
        }
        sensors_sum=sensors[0]+sensors[1]+sensors[2]+sensors[3]+sensors[4]+sensors[5]+sensors[6]+sensors[7]; //the number of sensors on the line

        if(sensors_sum>=1){ //if 1 sensor is on the line, the line is found
          robot.beep(1600,200);
          Serial1.println("FOUND THE LINE!");
          delay(250);
          break;
        }
        else{
          robot.motor[LEFT].setVoltage(-1.1); //drive backwards
          robot.motor[RIGHT].setVoltage(-1.1);
          delay(100);
          robot.motor[LEFT].setVoltage(0); //stop
          robot.motor[RIGHT].setVoltage(0);
        }
        if(k==10){
          robot.beep(1600,500);
          Serial1.println("CAN'T FIND THE LINE!");
          while (!robot.buttonPressed()); //wait until the button is pressed
        }
      }

      if(out_number>=2){ //if the robot went of track again decrease speed by cetrain percentage
        parameters[3][lap_id-1]=0.98*parameters[3][lap_id-1];
      }
  }
  }
//__________________________________________________

  if(millis()-warning_timestamp>=250 && warning == 1){ //reseting the warning after enough time passed
    warning_timestamp=0;
    warning=0;
    j=0;
  }
}
```
### Glej tudi

[`Serial.Begin()`](https://www.arduino.cc/en/serial/begin)

[`millis()`](https://www.arduino.cc/reference/en/language/functions/time/millis/)

[`bitRead()`](https://www.arduino.cc/reference/en/language/functions/bits-and-bytes/bitread/)

[`constrain()`](https://www.arduino.cc/reference/en/language/functions/math/constrain/)

[`Serial1.print()`](https://www.arduino.cc/en/Serial/Print)

[`Serial1.println()`](https://www.arduino.cc/en/Serial/Print)

[`Abs()`](https://www.arduino.cc/reference/en/language/functions/math/abs/)

[`Break`](https://www.arduino.cc/reference/en/language/structure/control-structure/break/)

[`robot.line.calibrate()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.calibrate())

[`robot.motor[].setVoltage()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.motor%5B%5D.setVoltage())

[`robot.line.getOnLine()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.getOnLine())

[`robot.line.getPosition()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.line.getPosition())

[`robot.drive()`](https://github.com/robou3p/robou3p.github.io/wiki/robot.drive())

