A Raspberry Pi 4B (RPi) is used as the main computer for the robot. No other microcontrollers are used; however, motor controllers and communication protocol converter boards are utilized. The following explains the relationships of all motors and motor controllers to the RPi.

# Drive Motors
A Trinamic PD42-3-1670 motors (BLDC) operates each wheel. These motors communicate on the CAN bus. Because the RPi doesn't have a built in CAN transceiver, a PiCAN2 hat links the RPi to the CAN bus. See [[Trinamic (Drive) Motors]] for more details.

# Articulation Motors
A Nema 17 stepper motor articulates each drive motor. To control stepper motors, dedicated stepper motor drivers are required. In our case, 6x [Gecko G213V](https://www.geckodrive.com/g213v-digital-stepper-drive.html) are used. See [[Stepper Motors]] for more details.

# Bucket Chain
Two [10" Stroke: 115 lb Thrust Linear Servos](https://www.servocity.com/10-stroke-115-lb-thrust-linear-servo/) from Servocity were used to raise and lower the bucket chain, while a single brushed DC motor was used to drive the chain. 

The Servocity motors are different from normal PWM motors. They talk on a 50Hz frequency, where their maximum extension is at 5% duty cycle and minimum extension is at 10% duty cycle.

See [[Linear Actuators and Servos]] and [[Brushed DC Motors]] for details.

# Deposition
Two Actuonix [L12-I Micro Linear Actuators](https://www.actuonix.com/L12-I-Micro-Linear-Actuator-Internal-Controller-p/l12-i.htm) are used to extend and retract the deposition system. These PWM motors must receive a 5V signal to be fully extended. Because the RPi has a 3.3V signal, a 3.3V to 5V level shifter is used to utilize the full range.

See [[Linear Actuators and Servos]] for more details.

