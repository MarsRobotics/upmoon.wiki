The motors which drive the wheels of the robot are the [Trinamic PD42-x-1670](https://www.trinamic.com/products/drives/details/pd42-x-1670/).
These motors are [Brushless DC](Brushless-DC-Motors) [Servo](Servo-Motors) motors with a plethora of sensors and control schemes.
You can set the torque, velocity, and position of the motor as well as read them back. The position control is absolute.

# First-time Set-up
Now, let's talk about how to control one.
First, you should set up 
You need to set up the RPi with the [PiCan](https://copperhilltech.com/pican2-controller-area-network-can-interface-for-raspberry-pi/) hat. This involves installing the standoffs to the RPi and then installing the PiCan.
From here, you will use the screw terminal and install the CAN_H and CAN_L wires from your CAN bus. This should be a rail on a breadboard or the like. The CAN_H and CAN_L rails will also connect to the motor's CAN_H(pin 3) and CAN_L(pin 4) pins, respectively.

Software also needs to be configured on the RPi. See the software installation process on their website. Their guide assumes an image of Raspbian is installed on the RPi, which was not the OS used in this project. For Ubuntu systems, modify `/boot/firmware/syscfg.txt` and insert the following lines:

```
dtparam=spi=on
dtoverlay=mcp2515-can0,oscillator=16000000,interrupt=25
dtoverlay=spi-bcm2835
```

Also, install can-utils and reboot the RPi.

```
sudo apt install can-utils
sudo reboot
```

# Controlling a Set-up Pi
If you are using a Pi that is already set up and connected, then you just need to run this command to initialize the can interface:

```
sudo /sbin/ip link set can0 up type can bitrate 1000000
```

This command needs to be ran on startup. Thus, if the RPi was rebooted, this command needs to be ran again. From here, everything is controlled by our library in `upmoon/upmoon_gpio/src/upmoon_gpio/TrinamicsMotor.py`. Trinamic provides a Python API called [PyTrinamic](https://github.com/trinamic/PyTrinamic) to interface with their motors. Specially, the motors we use are the TMCL version of the PD42-x-1670, and PyTrinamic can only interface with TMCL motors.