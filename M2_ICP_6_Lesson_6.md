# Introduction:
This ICP was about designing a robot arm for pick-up items using Arduino and Node-red. 

# Objectives:
1. Assemble the robotic arm.
2. Write an Arduino code to move the robot arm and pick-up light objects.
3. Use Node-Red to control the directions through the MQTT protocol.

# Approaches/Methods:
Our first approach was to assemble the robot arm. We referred the installation guide: [Robot_arm_installtion](https://smallhammer.cc/docs/4dof/). Then we proceeded ahead with the Arduino code for the arm. We later implemented the Node-Red flow for controlling the robot arm.

# Workflow:
1. Assemble the Robot arm as per the following steps:
* Install the base plate
* Install pivot servo
* Install servo on base plate
* Install the bottom acrylic plate to pivot servo
* Install left arm servo
* Install right Arm Servo on right plate
* Install center base plate join
* Connect the hull
* Install main arm
* Install small arm
* Install Grap
* Connect the claw
2. Write an Arduino code to drive the robot arm. Include the servo.h file to use the servo motor functions.
3. Declare the servo_rotate, servo_grabber, servo_height, and servo_extender functions. 
4. Read instructions from Node-red through Software Serial and operate the appropriate rotate, grab and extend functions.
5. 

# Block Diagram:

# Output:
[Robotic_Arm](https://youtu.be/POyIQk-PR-k )

# Parameters:


# Evaluation and Discussion:

# Conclusion:

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_6_Lesson_6)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)