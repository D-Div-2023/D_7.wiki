
![image](https://github.com/D-Div-2023/D_7/assets/131358124/f9b64980-9df9-4d96-bcc8-8b09be121f8a)
![image](https://github.com/D-Div-2023/D_7/assets/131358124/b3558bf9-a5dd-4639-a205-0d77c446b572)
![image](https://github.com/D-Div-2023/D_7/assets/131358124/fca5ee5d-c1e5-46bb-bf43-4ab94e7c7bb0)
CODE
--


#include <AccelStepper.h>

// Define stepper motor connections and motor interface type. Motor interface type must be set to 1 when using a driver:
#define dirPin1 2
#define stepPin1 3
#define dirPin2 4
#define stepPin2 5
#define motorInterfaceType 1

// Create new instances of the AccelStepper class for each stepper motor:
AccelStepper stepper1(motorInterfaceType, stepPin1, dirPin1);
AccelStepper stepper2(motorInterfaceType, stepPin2, dirPin2);

unsigned long startTime;          // Start time of the current movement
unsigned long duration = 4000;   // Duration of each movement in milliseconds
bool isForward = true;            // Flag to indicate the direction of motion

void setup() {
  // Set the maximum speed for each stepper motor in steps per second:
  stepper1.setMaxSpeed(1000);
  stepper2.setMaxSpeed(1000);
  
  // Set the initial direction and speed
  stepper1.setSpeed(100);
  stepper2.setSpeed(100);
  stepper1.setPinsInverted(false, false, true); // Adjust pin inversion as needed
  stepper2.setPinsInverted(false, false, true); // Adjust pin inversion as needed

  // Set the start time
  startTime = millis();
}

void loop() {
  // Check if the movement duration has elapsed
  if (millis() - startTime >= duration) {
    // Toggle the direction flag
    isForward = !isForward;

    // Set the direction for each stepper motor

    stepper1.setSpeed(isForward ? 100 : -100);

    stepper2.setSpeed(isForward ? 100 : -100);

    // Set a new start time
    startTime = millis();
  }

  // Update the stepper motors


  stepper1.runSpeed();

  stepper2.runSpeed();
}