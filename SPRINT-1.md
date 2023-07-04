# Virtual Implementation (3D MODEL)
![image](https://github.com/D-Div-2023/D_7/assets/131358061/4bf04bc0-7e7f-4f9f-b894-9642c940c971)
# Circuit Diagram
![image](https://github.com/D-Div-2023/D_7/assets/131358061/5d817089-5400-4d43-831f-d672a6dc8534)

# Motor Calculation


Volume of cylindrical brush(V):

radius of the brush (r)=3 cm.

height of the brush (h)=24 cm.
 
V=pi*(r^2)*h

V=3.14 * 9 * 24

Volume of cylindrical brush=678.5 cm^3.

### Mass calculation of the Brush.

density of brush made of (nylon6,6)=1.14 g/cm^3.

Mass=volume * density

Mass=678.5 * 1.14

Mass=773.49 gram =0.77349 kg.

Force=friction  coefficient * mass * gravity

Gravity is considered to be 9.8 m/s^2.

Force=0.2 * 0.77349 * 9.8.

Force=1.5160N

### Calculation of Torque 

Torque=force * radius.

Torque=6.644*0.03

Torque=0.04548 Nm.

Factor of Safety=2.25

Total Torque= Torque * Factor of Safety

Total Torque =0.04548 * 2.25

Total Torque=0.10233 Nm.

As per our calculations we do not need controlled movement for brush.

Hence DC motor is used.

# Calculations for Assembly Movement.
 
1)Calculation for support for the base

volume=length * breadth * height

Volume =26 * 4 * 0.5 

Volume= 52 cm^3.

mass=volume * density

density of acrylic sheet=1.19 g/cm^3.

mass=52 * 1.19

mass=61.88 grams

Total Mass=support mass + Mass of Brush Assembly + Motor Support Mass +  ( motor mass * 2 )

Total Mass=61.88 + 773.49 + 40 + ( 2 * 200 )

Total Mass= 1275.37 gram=1.27537 kg.

We are using 2 motors 

Therefore 

Weight on each Motor = Total mass / 2

Total mass = 1275.37 / 2

Total mass =637.685 grams =0.637685 kg

Force=friction  coefficient * mass * gravity

Force=0.4 * 0.637685 * 9.8

Force= 2.499N

### Calculation of Torque 

Torque=Force*radius
 
Torque= 2.499 * 0.02

Torque=0.04998 Nm

Torque of each Motor is 0.04998 Nm

Factor of Safety=2.25

Torque=0.04998 * factor of safety

Torque=0.04998 * 2.25

Torque=0.112455 Nm

Total Torque on each motor = 0.112455 Nm


As per our calculations we need a movement controlled motors to move the rack and pinion.

Hence we go for the Stepper Motor.

## Adapter Calculations
DC motor -300 mA

2 Stepper motor-2 A

Aurdino mega 2560 - 5 Volt ,1 Ampere

Total Adaptor needed

5V - 1 ampere

9V - 2 ampere




