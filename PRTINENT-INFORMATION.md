## 1. Ball color sorting machine

### 1.1 INTRODUCTION

As the name suggests, color sorting is simply to sort the things according to their color. It can be easily done by seeing it but when there are too many things to be sorted and it is a repetitive task then automatic color sorting machines are very useful. These machines have color sensor to sense the color of any objects and after detecting the color servo motor grab the thing and put it into respective box. They can be used in different application areas where color identification, color distinction and color sorting is important. Some of the application areas include Agriculture Industry (Grain Sorting on the basis of color), Food Industry, Diamond and Mining Industry, Recycling etc. The applications are not limited to this and can be further applied to different industries.

![COLOUR SORTING MACHINE](https://circuitdigest.com/sites/default/files/projectimage_mic/DIY-Arduino-based-Color-Sorter-Machine-using-TCS3200-Color-Sensor%20_0.jpg)

Most popular sensor for detecting the colors is TCS3200 color sensor. We previously used TCS3200 sensor with Arduino to get the RGB component (Red, Green, Blue) of any color and also interfaced it with Raspberry Pi for detecting the color of any object. Here in this tutorial we will make a color sorting machine using a color sensor TCS3200, some servo motors and Arduino board. This tutorial will include the sorting of colored balls and keeping them in the relevant color box. The box will be in the fixed position and the servo motor will be used to move the sorter hand to keep the ball in the relevant box.

### 1.2Components required

1.Arduino UNO

2.TCS3200 Color Sensor

3.Servo Motors

4.Jumpers

5.Breadboard


 Arduino UNO

The Arduino Uno is a microcontroller board based on the ATmega328 (datasheet). It has 14 digital input/output pins (of which 6 can be used as PWM outputs), 6 analog inputs, a 16 MHz crystal oscillator, a USB connection, a power jack, an ICSP header, and a reset button. It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with a AC-to-DC adapter or battery to get started. The Uno differs from all preceding boards in that it does not use the FTDI USB-to-serial driver chip. Instead, it features the Atmega8U2 programmed as a USB-to-serial converter. "Uno" means "One" in Italian and is named to mark the upcoming release of Arduino 1.0. The Uno and version 1.0 will be the reference versions of Arduino, moving forward. The Uno is the latest in a series of USB Arduino boards, and the reference model for the Arduino platform; for a comparison with previous versions, see the index of Arduino boards. Techinal Specifications Microcontroller ATmega328 Operating Voltage 5V Supply Voltage (recommended) 7-12V Maximum supply voltage (not recommended) 20V Digital I/O Pins 14 (of which 6 provide PWM output) Analog Input Pins 6 DC Current per I/O Pin 40 mA DC Current for 3.3V Pin 50 mA Flash Memory 32 KB (ATmega328) of which 0.5 KB used by bootloader SRAM 2 KB (ATmega328) EEPROM 1 KB (ATmega328) Clock Speed 16 MHz Tcs3200

![ARDINO UNO](https://a.pololu-files.com/picture/0J7808.1200.jpg?8a7bee07ca7ffbb11e11f74e99f5c3a9)


 TCS3200


This Arduino compatible TCS3200 color sensor module consist of a TAOS TCS3200 RGB sensor chip and 4 white LEDs. The main part of the module is the TCS3200 chip which is a Color Light-to-Frequency Converter. The white LEDs are used for providing proper lighting for the sensor to detect the object color correctly. This chip can sense a wide variety of colous and it gives the output in the form of corresponding frequency. This module can be used for making color sorting robots, test strip reading, color matching tests etc.

The TCS3200 chip consist of an 8 x 8 array of photodiodes. Each photodiode have either a red, green, or blue filter, or no filter. The filters of each color are distributed evenly throughout the array to eliminate location bias among the colors. Internal circuits includes an oscillator which produces a square-wave output whose frequency is proportional to the intensity of the chosen color.

![TCS 3200](https://www.electronicscomp.com/image/cache/catalog/tcs3200-tcs230-color-sensor-400x400.jpg)

 Servomotors

Servo implies an error sensing feedback control which is utilized to correct the performance of a system. It also requires a generally sophisticated controller, often a dedicated module designed particularly for use with servomotors. Servo motors are DC motors that allow for precise control of the angular position. They are DC motors whose speed is slowly lowered by the gears. The servo motors usually have a revolution cut off from 90° to 180°. A few servo motors also have a revolution cutoff of 360° or more. But servo motors do not rotate constantly. Their rotation is limited between the fixed angles.

The servo motor is an assembly of four things: a normal DC motor, a gear reduction unit, a position-sensing device, and a control circuit. The DC motor is connected with a gear mechanism that provides feedback to a position sensor which is mostly a potentiometer. From the gearbox, the output of the motor is delivered via servo spline to the servo arm. For standard servo motors, the gear is normally made up of plastic whereas, for high power servos, the gear is made up of metal.

![SERVO MOTOR](https://m.media-amazon.com/images/I/61yfIwAxe0L._SL1421_.jpg)

 Jumpers

Jump wire (also known as jumper, jumper wire, jumper cable, DuPont wire or cable) is an electrical wire, or group of them in a cable, with a connector or pin at each end (or sometimes without them – simply "tinned"), which is normally used to interconnect the components of a breadboard or other prototype or test circuit, internally or with other equipment or components, without soldering. Individual jump wires are fitted by inserting their "end connectors" into the slots provided in a breadboard, the header connector of a circuit board, or a piece of test equipment

![JUMPER WIRES](https://5.imimg.com/data5/HX/PY/MY-9380557/jumper-wire-40-core-male-to-female-500x500.jpg)

 Breadboard

Breadboard is a solderless device for temporary prototype with electronics and test circuit designs. Most electronic components in electronic circuits can be interconnected by inserting their leads or terminals into the holes and then making connections through wires where appropriate. The breadboard has strips of metal underneath the board and connect the holes on the top of the board. The metal strips are laid out as shown below. Note that the top and bottom rows of holes are connected horizontally and split in the middle while the remaining holes are connected vertically.

![BREAD BOARD](https://www.elecrow.com/pub/media/catalog/product/cache/f8158826193ba5faa8b862a9bd1eb9e9/1/3/13995365680_1_1.jpg)

### 1.3 Information Sources

1.Youtube

2.DIY projects

3.JournalS

4.Online sites

What are the existing solutions to the problem

|SL.NO|  ELECTRONIC COMPONENTS|  MEACHANICAL COMPONENTS | MECHANISM OR WORKING PRINCIPLE INVOLVED|
|-----|------------------------|-------------------------|---------------------------------------|
|1.  | SERVO METER      |        MECHANICAL         |     ROTATARY|
|2.|JUMPER WIRES | ELECTRICAL| CONNECTS THE COMPONENTS |
|3.|TCS3200 COLOUR SENSOR|ELECTRONIC| ON COLOUR BASIS |
|4.|ARDUNIO UNO R3|ELECTRONIC |
|5.|LED|   ELECTRONIC|

### 1.4 Links used

LINK USED
SERVO METER;

https://engineering.eckovation.com/servo-motor-types-working-principle-explained/#:~:text=Mechanism%20of%20servomotor%20%3A,its%20motion%20and%20final%20position.&text=The%20very%20simple%20servomotors%20can,always%20rotates%20at%20full%20speed

JUMPER WIRE 

http://blog.sparkfuneducation.com/what-is-jumper-wire

TCS 3200 COLOUR SENSOR
https://randomnerdtutorials.com/arduino-color-sensor-tcs230-tcs3200/


HOW TO  PREPARE ARDUIO UNO COLOUR SORTING MACHINE FROM YOUTUBE.

https://create.arduino.cc/projecthub/user421848217/how-to-make-color-sorting-machine-8278c9
 
### 1.5 Cost

COST PRICE OF COMPONENTS WE REQUIRED 

ARDUINO UNO-RS.770

TCS 3200 COLOUR SENSOR- RS.576

BREADBOARD -RS.105

JUMPER WIRE-Rs.170

 total budget:rs.1621


## 2 PLC Based Product Sorting Machine

### 2.1 Need statement
When they is two types size it is difficult to sort. find the machine to sort the objects.


### 2.2 Problem definition
Sorting systems are used to bridge between production and packaging machinery. Sorting systems are used to sort items based on various criteria so that they can be packaged accordingly. Manual sorting is a time and effort intensive process. Automatic sorting systems allow for fast and efficient sorting of products. To demonstrate the sorting system we develop a PLC based sorting system project that uses pistons with color sensing system powered by PLC control to achieve this functionality. The system consists of a conveyor belt to carry products from one end to collection baskets. It consists a color sensor to sense the type of products using color sense, the system now utilizes 3 pistons with piping and control valves to control their operations. The system is powered by a PLC to control the sorting system. 3 collection baskets are used to collect samples sorted by the pistons mounted parallel to each one. The PLC coordinates with sensors and piston valves in order to achieve the desired functionality and demonstrate the fully automated product sorting system.

![](https://nevonprojects.com/wp-content/uploads/2018/06/PLC-based-product-sorting-machine.jpg)
Sorting bot

![](https://nevonprojects.com/wp-content/uploads/2018/08/PLC-Based-Height-wise-Product-Sorting-Machine.jpg)
Diagram

### 2.3 Components

|Sl.no|components|
|-----|----------|
|1|Conveyor Belt |
|2|DC Motor |
|3|Pneumatic Actuator |
|4| Pneumatic Pipes |
 |5|  Pneumatic Fittings |
 |6| Pneumatic Valves |
 |7|  AB PLC Color|
 |8|  Sensor Brackets & Mounts| 
 |9 | Supporting Frame |
  |11| Joints & Fixtures |
  |12| Couplings Screws & Bolts |
 |13|  PLC Programming Ladder Logic|

## 3 Bead color sorting machine
 
### 3.1 NEED STATEMENT:

 Sorting machines are used to automate tasks that are time-consuming to do by hand (or might even be impossible)

### 3.2 PROBLEM DEFINITION: 

Sorting is the process of placing elements from a collection in some kind of order. Like searching,the efficiency of sorting algorithm is related to number of items being processed for a small collection.

### 3.3 INTRODUCTION:

Sorting machines can be found in a wide range of jobs and real-world processes. Different sorting machines tackle different kinds of sorting tasks, but what they share is a focus on sorting based on a "property" of the materials they sort. Sorting machines come in all shapes and sizes, ranging from tiny toy coin sorters to huge industrial sifting machines used in food processing or mining. Regardless of what exactly they sort, they all have something in common: they automate a task that would be very difficult, or even impossible, for humans to do.







![Sorting machine](https://cdn.sciencebuddies.org/Cp4kLlSopn8egWsKMo3m6qKUTII=/550x413/-/https/www.sciencebuddies.org/Files/7545/15/bead-sorting-machine-1.jpg)




Figure 1. An example of a gravity-powered marble machine. This machine is designed to separate spheres by diameter. Spheres are poured into the funnel at the top and then roll down the popsicle sticks. The smaller spheres fall through the gap between the popsicle sticks into the first cup, and the larger spheres continue rolling to the second cup. The video in the Procedure shows how the machine works.






![Sorting machine](https://cdn.sciencebuddies.org/NvfauwSmTCi6FWd67N5bJutTbH4=/550x557/-/https/www.sciencebuddies.org/Files/7546/15/bead-sorting-machine-2.jpg)





Figure 2. Another example of a gravity-powered marble machine. This machine uses a lever to separate larger, heavier spheres from smaller, lighter spheres. The spheres are poured into a funnel, and land on a lever when they fall out the bottom. The smaller, lighter spheres are not heavy enough to tilt the lever, so they roll to the right. The larger, heavier spheres weigh enough to tilt the lever, so they roll to the left. 

### 3.4 Terms and Concepts:

• Panning

• Screening

• Diameter

• Density

• Gravity



### 3.5 TABLE:

|Material|Maximum Quantity|Point cost (each)|
|--------|-----------------|----------------|
|16 oz paper or plastic cups|10|150|
|Popsicle sticks(approx 4.5 inch or 11.5 cm)|50|30|
|8.5x11 inch sheets of printer paper|	20|75|
|Piece of corrugated cardboard to use as a base, up to 2 ft by 2 ft|1|0|
|Roll of Scotch® tape|1|0|
|Bottle of craft glue|1|0|

## 4 Onion sorting machine

### 4.1 NEED STATEMENT;
ROLLING BAR TYPE ONION SORTING MACHINE
                    rolling bar type onion sorting machine is suitable for processing apple, orange, carrot, garlic, tomato, patoto etc. feature of roller type onion sorting machine.
 
### 4.2 INTRODUCTION;
              A robotic arm is a robot Manupulater usually programmable with similar Function to human arm the link such a Manupalater are connected by joints Allowing either rotational motion transitional DISPLACEMENT 
          

  ![onion sorting machine](https://5.imimg.com/data5/TS/SO/MY-4336431/garlic-grader-500x500.jpg)

### 4.3 FEATURE OF ROLLER TYPE ONION SORTING MACHINE;

1.the machine applys roller classfication quick and efficient
 
2.it will adjust the size of the vegetable and fruit that the customer wants to sort can do multi class sorting

3.it works fluently without stop and omiy output 2000kg to 4000kg/h

4.the wearing parts of the machine are all with international standard the conveyor chain bearings framework are made of stainless steel 304 all kinds of air cylinder equipped are general standard parts which can be purchased all over the world 

![Diagramatic representation](https://www.onionprocess.com/wp-content/uploads/2016/11/Automatic-Onion-Sorting-Machine-with-Brush-Cleaning-Function-2.jpg)

### 4.4 SPECIFICATION OF ONION SORTING MACHINE;
| model |RM SORT 2000 |
|-------|-------------|
|Capacity|2000-4000kg\h|
|power|2.2kw|
|Dimension|3500*1000*1400mm|
|weight|480kg|
|voltage|380v|
|onion diameter range|60 mm-120mm|

### 4.5 ELEVATOR SPEIFICATION

1. the hoist guard is made of SUS304,thickness 1.5mm
2.the stand is made of square tube 50*50*2.0mm equipped with wheels at the bottom

COMPANY PROFILE;

Adhering to the principle of managing scientifically and honesty and credit our factory has passed ISO9001-2000 quality system  certification now,our factory can provide onion dry cleaning machine, onion mesh bag , onion peeling machine , onion cutting  machine. onion cutting machine. onion dryer machine, onion powder , production line , onion powder bottle filling , sealing machine.
               our onion processing products have passed with CE ISO and SGS certificates and has been widely sold all over the world.


![company profine](https://tiimg.tistatic.com/fp/2/001/607/garlic-sorting-machine-222.jpg)

### 4.6 MATERIALS AND METHODS
Development of on-farm onion grader

A simple manually operated machine was designed and developed for grading onion bulbs. the grader was fabricated in the department of agricultural 
Grading Machine. A divergent roller type onion grader was designed and developed in the Department of Processing and Food Engineering, Junagadh Agricultural University, Junagadh.
The basic structure of the machine consisted of a frame, grading unit, feeding unit and collection unit.

 GRANDING UNIT-Grading unit

The grading unit consisted of a main frame and grading rollers. The main frame  was fabricated in rectangular shape with overall dimension of 2142mm 760mm x 457.2 mm on which all the accessories were mounted. The material of the frame was mild steel Channel (75 mm x 40 mm). Galvanized iron pipe (OD 50mm) was used as grading rollers. The overall length of grading rollers was 1828.8 mm. Three pairs of rollers were mounted on the shafts. The shafts were mounted side by side on the grading frame exactly below the feeding unit. The shafts were mounted on the main frame with the help of bearing pedestal at feed as well as at the rear end. The rollers were rotated using sprocket and chain arrangement. 

 Feeding unit

The feeding hopper was fabricated in trapezoidal shape The feeding unit was made of 20 gauge G.I. sheet.  The overall dimensions of the feeding unit were 815 mm x760 mm x 180 mm. Three chutes were provided to feed the onion bulbs over the three pairs of rollers. A bubble plastic was fixed over the hopper as cushioning material to avoid damage and bouncing of the bulbs.

 Testing
The machine was tested with onion bulbs (var. Talaja  Red).
Six different speeds of rollers combined with three different angle
 of inclination of the rollers were considered for the study. The grading machine was operated by keeping the angle of inclination of roller constant at a
time and changing the roller speed. This gave eighteen combinations of machine parameters. The time required for grading and weighing at each combination 
 was recorded, and the capacity was calculated. By comparing mean diameter of the bulbs collected in a grade to that grade gap range, size of bulbs under or over the gap range.

### 4.7 LINK

https://www.angelon.com.cn/optical-garlic-colour-sorting-machine_p24.html?gclid=Cj0KCQiAt8WOBhDbARIsANQLp95IiKVOLzM7DQ4gpc5bvu9SyKyFDc2tFwY-86dafVsryPr6nlPfqX8aAvLkEALw_wcB

https://www.heatandcontrol.com/products/sorters?utm_source=google&utm_medium=cpc&gclid=Cj0KCQiAt8WOBhDbARIsANQLp97ORokV4uF3GTuxHtsYVSHE5EBfIqTIWSOC7js7-2so-2HGnAu78wEaAgmDEALw_wcB
         





