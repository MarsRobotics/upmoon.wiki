# Prerequisites
- ROS Noetic on Ubuntu 20.04
- RPi.GPIO (for needed robot only)
- Understand how to use ROS and launch ROS nodes/launch files.

# Starting Robot
1. Run `roslaunch upmoon_base base.launch` on the RPi. This will launch four ROS nodes: upmoon_base's upmoon_node, upmoon_gpio's motor_drivers, controller_maanger, and robot_state_publisher. These nodes will will respond to control messages to move the robot's motors.

# Starting Remote Computer
1. Connect your gamepad and run `ls /dev/input/js*` to determine its device name.
2. Give the system read/write permissions to the gamepad: `sudo chmod a+rw /dev/input/jsX`, where X is the number of your controller.
3. Define the gamepad's device as the rosparam in `upmoon/upmoon_teleop/launch/teleop_joy.launch`. Modify the following line that appears next to your device number: `<rosparam param="joy_node/dev">/dev/input/jsX</rosparam>`.

4. Verify that you can resolve the robot by it's hostname: `ping upmoon-rpi`. If this fails, manually set the IP of the hostname in /etc/hosts. See http://wiki.ros.org/ROS/NetworkSetup for details. Example:
```
127.0.0.1       localhost
127.0.1.1       me10
10.42.0.235     upmoon-rpi  # <<< Newly added line of the robot's IP
```


4. Run `roslaunch upmoon_teleop teleop_joy.launch` on the remote computer.
5. Read the comments in `upmoon/upmoon_teleop/scripts/teleop_joy.py` to understand control bindings.
