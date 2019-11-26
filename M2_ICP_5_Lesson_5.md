# Introduction:
This ICP was about using Robo Chassis to create a moving robot to detect obstacles. We decided to use the Rasberry Pi along with ultrasonic sensors and camera to implement the obstacle detection part.

# Objectives:
1. Use Robot Chassis along with raspberry Pi to create obstacle detecting robot.
2. Use Ultrasonic sensors to detect obstacles and change direction after detecting an obstacle.
3. Use the MIT app inventor to control the directions of the robot.
4. Click images through camera and save it local folder. Access images through the MIT app.

# Approaches/Methods:
We first proceeded ahead with the raspberry pi Python script. Then, we connected the ultrasonic sensor and the motors of the robot chassis to Raspberry Pi. Tested the motion of the chassis. We then created the .apk file for the app to move the robot forward, backward, right and left. at the end, we tested the robot chassis with the app.

# Workflow:
1. Write a Python script that will move the robot chassis based on inputs received from MIT app.
2. It will take input from ultrasonic sensors to detect obstacles and change direction accordingly.
3. Connect to Raspberry Pi through SSH using putty. Install paho-mqtt by "sudo pip install paho-mqtt".
4. In the Python script, set the GPIO pins to take input from ultrasonics sensors on pin number 38 (trigger output) and 40 (Echo input).
5. Set wheel directions pins rb= pin8; rf= pin10; lb=pin12; lf=pin16.
6. To calculate the distance, measure the start time and stop time.
7. Based on the distance, Raspberry Pi will decide if it is an obstacle and accordingly change the direction.
8. 

and install apk

# Output:

# Parameters:

# Video:
# Evaluation and Discussion:
# Conclusion:

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_5_Lesson_5)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)
