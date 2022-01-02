# * Coin sorting machine using arduino 
## Need Statement
### Problem Definition 

  
 


We previously built an Arduino based paper currency counting machine using a color sensor. Now in this project we are building an Arduino counting machine using IR sensors. This machine counts and sorts the coins in different sections with the help of an Infrared sensor. Here, an arrangement is made where IR sensors are placed to sense different coins, and Arduino UNO is used for processing the data and showing the total count value on 16x2 LCD.

Required Components
Arduino UNO
IR sensor
Breadboard
16*2 Alphanumeric LCD
I2C Module for 16x2 (1602) Alphanumeric LCD
Connecting Wires
Making Structure for Arduino Coin Sorter



Step 1: Take a cardboard sheet and mark for different coin sizes as shown in the below figure. Then carefully cut the marked portions. Cutting of these portions must be done accurately; otherwise, the project may not work perfectly.


![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Structure-of-Coin-Sorter.jpg)

![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Arduino-Coin-Sorter.jpg)

Step 2: Place the above arrangement in a slope structure as per the image shown below. After making the arrangement, check it by inserting different coins on the slope to ensure that the arrangement is perfectly working. If the coin is not inserting properly, then slightly increase the size of the hole according to coin and recheck until successful operation.

![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Arduino-Coin-Sorter-Structure.jpg)

![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Home-Made-Coin-Sorter.jpg)

Step 3: Place the IR sensors near the output path of individual coins. It is very important to correctly place the sensors and calibrate them using their potentiometer. Then again insert the coins to check the sensor operation. Learn more about the IR sensor circuit here.

![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/IR-Sensor-Coin-Sorter.jpg)


# Circuit diagram

Below is the Circuit diagram for Arduino counting machine:

![Coin](https://circuitdigest.com/sites/default/files/circuitdiagram_mic/Arduino-based-Coin-Sorting-Machine-Circuit-Diagram.png)


Here, IR sensors are placed at different output paths of the coin sorting machine to sense the coins. When a coin is inserted into this Arduino coin counter, it enters the dedicated path as per the mechanical design and the respective IR sensor senses the coin and gives HIGH output value to the Arduino which can be read by the analog pins of Arduino. The IR sensor which is giving HIGH value, decides the coin value like Rupees 2/5/10.

Here a 16x2 Alphanumeric LCD is interfaced with Arduino using an I2C module, to display the number of coins inserted into the box. This LCD can also be connected to Arduino directly without using the I2C module, but this requires more number of connections. So to make it simpler, an I2C module is used along with LCD, which only uses 2 pins, i.e. SCL, SDA for connecting LCD with Arduino. For powering the Arduino, a 12VDC, 1 AMP AC-DC adapter is used, which can be directly connected to the power jack of Arduino.

After a little touch-up, the complete setup for Arduino Based Coin Sorter will look like below:

![coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Coin-Sorting-Machine-Working.jpg)



## Programming the Arduino

After successful hardware connections, now it’s time to program the Arduino. The complete code for Arduino is given at the bottom part of this tutorial. The stepwise explanation of the code is given below

The first thing to do in the program is to include all the required libraries. Here in my case, I have included “LiquidCrystal_I2C.h” library for using the I2C interface of an LCD and “Wire.h” for using I2C functionality on Arduino

## Operation of Arduino Coin Counter
After the complete setup and uploading the code, switch ON the 12V DC power supply. First, a welcome message will be displayed on the LCD and after a few seconds, a screen with the number of all the available coins will be displayed on LCD. In the beginning, it will show zero as we haven’t inserted any coins yet.

Next, insert any coin (Rs. 2/5/10) at the top of the machine where “Insert Coin” is written. Now you will see the value of the coin count must be updated on LCD. Then Insert multiple coins of different values and check the count of the respective coins on LCD.

![Coin](https://circuitdigest.com/sites/default/files/inlineimages/u2/Coin-Sorting-Machine-using-Arduino.jpg)