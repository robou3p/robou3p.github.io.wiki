```c
#include <Robot.h>

void setup() {
  Serial.begin(9600);
}

void loop() {
    if(robot.buttonPressed() == 1){
      Serial.println(robot.battery());
      delay(300);
  }
 }
```