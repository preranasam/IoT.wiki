# **Introduction:**
This practical session was about implementing a weather station using Arduino. Basically, we had to connect different sensors, read the data from them and push the data to ThinkSpeak cloud using ESP8266. The basics of the different sensors and the advantages of having a customized weather station were discussed.

# **Objectives:**
The objective was to interface the following sensors with Arduino. Read data from them and display it on LCD and also push the data separately on the thinkSpeak cloud.
1. Temperature and Humidity sensor
2. Barometer
3. UV Sensor
4. Dust Sensor
5. Light Sensor
After individual implementation, integrate all the sensors and plot graphs of all the fields in ThinkSpeak server.

# **Approaches/Methods:**
Our approach was to take one sensor at a time, interface it to Arduino and display the results on the LCD and WiFi module simultaneously. But, the WiFi module was getting disconnected multiple times hence we displayed results on LCD first. Then, we planned to integrate all the sensors in a single code and transmit data to the ThinkSpeak cloud.  

# **Workflow:**
1. First, we connected the temperature and humidity sensor DH22 with Arduino as per the connection diagram by connecting the VCC to 5V, GND and DATA to Pin 7 of Digital signals. We modified the code to display the results on the LCD. 
2. Then, we interfaced the Barometer by connecting the VCC to 5V, GND and SCL, SDA signals to the Arduino's SCL/SDA. Since the LCD also requires the SCL/SDA we connected the signals through bread board. Modified the code for LCD and recoreded the video of the results displayed on LCD.
3. Later, we connected the Light Sensor by  

# **Block Diagram:**
![Block Diagram-Weather Station](https://i.ibb.co/QbBkNX2/Block-diagram-ICP3.png)

# **Circuit Diagram:**


# **Video :**

# **Parameters :**

Temperature:
Humidity:
Pressure:
Altitude:

# **Evaluation and Discussion :**
1. We were facing difficulties for interfacing the WiFi module, even after successfully connecting with the Arduino in ICP2.
2. We changed the ESP8266 module but were still facing the issue.

# **Conclusion :**

# **Github Links :**
1. [Prerana](https://github.com/preranasam/IoT/wiki/ICP_2_Lesson_2)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)