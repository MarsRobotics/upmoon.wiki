Stepper motors are special, brushless DC motors. Inside they have coils which pull the rotor along. They are called stepper motors because every time the next coil turns on, one step is performed which turns the rotor a consistent distance. To control these directly would be quite challenging, so instead we use [G213V Digital Step Drives](https://www.geckodrive.com/g213v-digital-stepper-drive.html).

# Pulse Frequency Modulation
So how do we control the stepper motor controllers? The main part is Pulse Frequency Modulation. Big words aside, we need to tell the motor controller when to turn the motor, so we do that by sending it a pulse (just setting the "STEP" pin to HIGH). But now what? It turned one step which we couldn't even see because it's so tiny and then it stopped! So we have to set it back to LOW and then we can set it to HIGH again to get another step. Just keep doing that HIGH LOW HIGH LOW and you've got it turning! Except we can't send those pulses too fast or else the motor controller won't even know what to do, so we need to add some delay. It depends on the way the motor controller is setup, but I tend to have good luck with a 300 μs delay. If you want to go slower, make the delay longer. If you want to go faster, make the delay shorter, but do note that if you start with to high of a frequency, the motor can sleep and make the worst sound you've ever heard. Trust me, I've only heard it about a hundred times ☹️. If you want to go faster but you can't manage it without the motor slipping, ramp up the speed. Start out with a long delay and every few pulses decrement the delay until you reach the desired speed.

# Enable and Direction
The rest of the control of the stepper motor controller is the disable pin and the direction pin. Basically, the enable pin just lets the controller know whether we want it to actively hold its position (can waste energy and make the motors heat up though). The direction pin is there because the pulse pin can't tell the controller which way we want to turn, just when and how quickly. Therefore, we set the direction pin to HIGH to make it go one way and LOW to make it go the other way (you'll have to figure out which is CW and which is CCW through trial and error).

With the G213V, there is a slight delay when the motors are initially enabled (~1 second). Thus, any stepper being turned on needs to wait/sleep for one second before stepping. To prevent the whole program from being blocked, all motors are ran on individual threads.

# Example Stepping
Basically it looks like this:
```python
GPIO.output(self.dir_pin, 1)
GPIO.output(self.dis_pin, 0)

for i in range(3000): #run for 3000 steps
    GPIO.output(self.step_pin, 1)
    sleep(self.delay/1000)
    GPIO.output(self.step_pin, 0)
    sleep(self.delay/1000)
```

# Extra Notes
It is also worth noting: since steppers step very precisely with each pulse, we can also accurately track the position of the rotor of the stepper motor. For instance, we are using steppers to rotate our wheels. These wheels need to go to very specific angles to drive effectively. As such, the robot must always know where the wheels are. This is possible because we know how many steps it takes to rotate the rotor 360 degrees. (In our case, 200 steps per revolution). There is also a gearbox that is 60:1, so it takes 60 rotor revolutions to turn the wheels 360 degrees. As such, it takes 200*60 = 12000 steps per wheel revolution. With this knowledge, we can determine the precise angle that the wheel is away from its starting angle (down to 0.03 degrees!) The only problem then is determining the starting angle. There are many solutions to this. In our case, we use limit switches or hall-effect sensors which basically tell the robot when the robot has reached a particular angle.