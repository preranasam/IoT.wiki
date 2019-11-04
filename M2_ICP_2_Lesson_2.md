# Introduction:
This ICP is called Tweet Bot. We basically had to connect the Arduino and Rapberry Pi through WiFi. Arduino will send the text to Raspberry Pi through WiFi and Raspberry Pi will Tweet it on Twitter. Also, after Tweet is successfully uploaded, Raspberry PI will send Acknowledgement to the Arduino and the Arduino will blink a LED.
Here, the main task was to communicate Arduino and Raspberry Pi with each other on WiFi.

# Objectives:
1. Setup WiFi communication between Arduino and Rapberry Pi
2. Send Tweet from Arduino to Raspberry Pi (using TCP or UDP).
3. Raspberry Pi must post the Tweet from Arduino on Twitter. It must also click an image through camera and post on Twitter.
4. Arduino must receive text from Raspberry Pi after successful upload on Twitter and glow a LED.

# Approaches/Methods:
Our first approach was to send text to Raspberry Pi from Arduino through WiFi. We chose to send the text using UDP. Then, we proceeded to read text from Raspberry Pi. Reading was complicated as Arduino UNO doesn't support the WiFiClient.h and ESP8266WiFi.h libraries. We studied the AT commands for receive. 
Simultaneously, other team member worked on Raspberry Pi Python Script to send and receive data on UDP.
Later, we did integration testing of both to successfully implement the Tweet Bot.

# Workflow:
1. We started with the Arduino sketch to connect Arduino UNO to ESP8266 on WiFi. We wrote function to send data using UDP (TCP and UDP commands are amost same. We used AT commands to transmit data on UDP.
2. We tested the transmission using an external app.

# Output:

# Parameters:

# Video:

# Evaluation and Discussion:

# Conclusion:

# Github Links:
1. [Prerana](https://github.com/preranasam/IoT/wiki/M2_ICP_1_Lesson_1)
2. [Zeal](https://github.com/zealpatel1990/iot_fall_2019/wiki)
3. [Ashish](https://github.com/akkipant/IoT-Fall-2019/wiki)
4. [Lee](https://github.com/sflcoder/IoT/wiki)