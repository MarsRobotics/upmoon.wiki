Currently the most updated code is on dumping_actions. Make sure to push the code from the RPi on the rover. Computer 10 has most updated Teleop code, but this has also been pushed. 

Recommended to make new repository for next years competition.

Middle right motor is bad (the wrong firmware has been installed and control circuit does not work for motor).

One motor has soldered connections between circuit board and motor. This should be fixed or replaced, this is temporary solution.

One control wire for a motor is hot glued into the white connected (for the Trinamic motor). This needs to be fixed and wired in correctly.

WARNING: When you first turn on the robot, hitting an acceleration button will move the rover in the other direction. Quickly hit the other acceleration button (trigger buttons) to stop this and make the rover move normally

Using ROS software to align wheels when needed.

Most useful files are the Teleop script file (code responsible for controlling rover) and the upmoon_gpio file that contains all the information for motor initialization and other code.

Recommendations: For automation, try not to do full automation but rather have routines programmed in. For example, you drive the rover but have a routine for if the rover should go forward and start digging. Basically, full automation is a pain, make routines for more simple parts and build up from there. 

Recommendation: Try updating motors and circuit boards as the parts are getting old and it is getting difficult to buy replacements.

TIP: Turning on and off the rover can help reset motors and help the digging system.

IMPORTANT: If you have a broken motor that is causing you pain. Maybe try customer support. The Trinamic motor costumer support takes a day and they will give you a detailed solution or let you know that fixing a motor is impossible. DON'T BE AFRAID TO ASK FOR HELP!