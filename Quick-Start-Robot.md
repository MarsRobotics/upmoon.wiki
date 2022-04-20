## Safety Warning
If anything goes wrong, turn off the robot power.

## Initial Steps
1. Turn on the robot.
2. On the local computer, open two terminals by using the `CTRL+ALT+T` shortcut, twice.

## Start ROS on the Robot
1. In first terminal, connect to the RPi with the following command: `ssh ubuntu@upmoon-rpi.local` (press enter after typing the command). A password prompt should appear next. If not, the RPi is not fully booted so retry the command after 30 seconds to 1 minute.
2. Enter the password.
3. Then, run the command: `roslaunch upmoon_base base.launch`

## Start the Teleop Controls on the Local Computer
1. In the second terminal, run the following command: `export ROS_MASTER_URI=http://upmoon-rpi.local:11311`
2. Connect the USB Joystick controller and press its second button. There should be one red light on the controller.
3. Run the following command to start teleop operations: `roslaunch upmoon_teleop teleop_joy.launch`

## Cleaning Up the ROS Programs
In both terminals, use the shortcut `CTRL+C`.