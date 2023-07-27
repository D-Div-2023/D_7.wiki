
![image](https://github.com/D-Div-2023/D_7/assets/131358124/f9b64980-9df9-4d96-bcc8-8b09be121f8a)
![image](https://github.com/D-Div-2023/D_7/assets/131358124/b3558bf9-a5dd-4639-a205-0d77c446b572)
![image](https://github.com/D-Div-2023/D_7/assets/131358124/fca5ee5d-c1e5-46bb-bf43-4ab94e7c7bb0)


CODE


#include <AccelStepper.h>

#define dirPin1 2
#define stepPin1 3
#define dirPin2 4
#define stepPin2 5
#define motorInterfaceType 1

AccelStepper stepper1(motorInterfaceType, stepPin1, dirPin1);
AccelStepper stepper2(motorInterfaceType, stepPin2, dirPin2);

unsigned long startTime;
unsigned long duration = 4000;
bool isForward = true;

void setup() {
  stepper1.setMaxSpeed(1000);
  stepper2.setMaxSpeed(1000);

  stepper1.setSpeed(100);
  stepper2.setSpeed(100);
  stepper1.setPinsInverted(false, false, true);
  stepper2.setPinsInverted(false, false, true);

  startTime = millis();
}

void loop() {
  if (millis() - startTime >= duration) {
    isForward = !isForward;
    stepper1.setSpeed(isForward ? 100 : -100);
    stepper2.setSpeed(isForward ? 100 : -100);
    startTime = millis();
  }

  stepper1.runSpeed();
  stepper2.runSpeed();
}
