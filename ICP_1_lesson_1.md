# **Introduction:**
Our first session was about basics of the Arduino and how to use Arduino for flashing of LEDs. We had to setup the IDE for programming the Arduino and build basic LED circuit on the bread board. All the necessary hardware was available in the lab. First task was to flash the LEDs by the code provided to us. Second task was to modify the code and implement traffic light controller.

# **Objective:**
1. To implement hardware circuit for traffic light controller and interface it with the Arduino UNO board. 
2. Burn the modified source code into the Arduino to run the hardware. 
3. Understand the working of Arduino, its input/output configurations. 
4. Understand basic implementation of hardware circuit with discrete components like LEDs, resistors and switch.

# **Approaches/Methods:**
Our first approach was to first implement the circuit using LEDs, resistors and switch, then interface the output/input and power pins of Arduino to the circuit. Secondly, to incorporate the code in IDE and compile it, remove errors, then program the Arduino, check the functionality.
Modify/check the circuit if the functionality differs, correct it and then implement the traffic light controller.

# **Work Flow:**
1. First we installed the IDE for Arduino. 
2. Then we selected the required hardware: 220 ohm resistors, LEDs: red, green, yellow and tactile switch
3. We first implemented the circuit for connecting 3 LEDs to the pins configured as outputs on the Arduino board, switch connection was used as input to provide interrupt. We provided the power and ground to the bread board through Arduino.
4. At the beginning, we struggled with the implementation of the switch circuit on bread board. But eventually figured out the correct way to connect the switch. 
5. The Arduino was connected to laptop using USB 2.0 cable. We compiled the code and programmed the Arduino.
6. First task was to check the functionality of I/O port. When switch input is low (switch is OFF), the Green LED at pin 3 must glow and when switch input is 1 (switch is ON), the other 2 LEDs must flash alternately with the provided delay.
7. We implemented the second task by modifying the code to implement the traffic light controller. First Red LED must glow, then Green and later yellow sequentially in a loop.

# **Circuit Diagram:**
![](https://i.ibb.co/mCKC4p8/Circuit-connection.jpg)

# **Video:**
1. [Individual ICP1 video](https://youtu.be/lBDJrCBWxME)
2. [Team ICP video](https://www.youtube.com/watch?v=uC098Va-McA)

# **Parameters:**
1. The LEDs operated on the output provided by the Arduino as per the logic.
The tactile switch was provided with 5V and pull-up resistor of 10 Kohm. 220 ohm resistors were used as current limiting resistors.
2. Delay between the blinking of LEDs was provided as 1000ms.
3. Instruction mode programming: Only two blocks were used in programming: setup and loop.  

# **Evaluation and Discussion:**
1. First we connected the switch in active high state. So we were getting complimentary output. then we corrected the connections so that the switch is active low state. 
2. The logical sequence of the LEDs in traffic lights was correct but the physical location was not as expected so we corrected the physical sequence of the LEDs.
3. We discussed that the increase in delay value is required and was set to 1000ms.

# **Conclusion:**
Through the lab session we learnt how to program the Arduino, interface LEDs and switch with it, reading/writing digital values to the pins of Arduino, instruction mode of programming. This was also a learning experience to create Github account and create wiki page.

# **Github Links:**

1. [Prerana](https://github.com/preranasam/IoT/wiki/ICP_1_lesson_1)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki/ICP-1/)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki/ICP_1)
4. Shufeng Lee
