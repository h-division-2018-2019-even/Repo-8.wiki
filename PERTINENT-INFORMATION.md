# SEED SOWING BOT

### University of Agriculture Science has given a project to KLETech University for a seed sowing machine which can be controlled remotely.
---
## SOME EXISTING SOLUTIONS - 
Common solutions include sowing by hand, using tractors/harvesters or sowing by man powered machines

   
   ![](https://5.imimg.com/data5/GX/JV/MY-3960948/seed-sowing-machine-500x500.jpg)   
 
                                                  A MAN POWERED RICE SOWING MACHINE[4]

    

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Sowing_machine_Nordsten.jpg/300px-Sowing_machine_Nordsten.jpg)
                                                  
                                     SOWING BY TRACTORS IS DONE BY ADDING A PLANTER ATTACHMENT[5]


## SOME DIY PROJECTS -
Some seed sowing bots developed by other institutes and commercial companies are given as follows 

### Automated seed sowing robot
Mass produced by nevon projects to help provide prototype to other institutes

   ![Nevon's bot](https://nevonprojects.com/wp-content/uploads/2017/11/seed-sowing-robot.jpg )
     

                                               NEVON'S STANDARD SEED SOWING BOT[6]


But this bot has a major disadvantage that it does not actually sow the seeds, but instead lays them on the ground.
### Bluetooth connected multipurpose autonomous agricultural robot
![](https://camo.githubusercontent.com/f99a24e725c7dbf7d91f7b1f031aef7905444c44/68747470733a2f2f692e7974696d672e636f6d2f76692f342d326e3473414a616d732f6d617872657364656661756c742e6a7067)
     

                                            MULTIPURPOSE BOT[7]


This robot can be controlled through Bluetooth for ploughing, seeding and irrigation systems.These robots are used to reduce human intervention, ensuring proper irrigation and efficient utilization of resources.\
These robots are mainly useful in automated weedcontrol, usage of fertilizers based on soil
condition, soil sensors for drip irrigation in rain feed areas.

### Tetrix seed sowing robot
![](https://i.ytimg.com/vi/Vnj-umkTwO4/maxresdefault.jpg)
     

                                  A TETRIX USED SEED SOWING ROBOT DESIGNED IN JAPAN[8]


A 96 mm TETRIX MAX Channel attached to a TETRIX MAX Flat Building Plate is made for a great digging mechanism. The two parts at the sides create a small trench for the seeds to be planted in.
The bot is remote controlled. A standard servo motor coupled with a 96 mm TETRIX MAX Flat element is used to drop the seeds.The seeds are stored behind the mechanism and are dropped as the robot moves along.

## IMPORTANT COMPONENTS THAT CAN BE USED FOR THE PROTOTYPE

1.DC motor

![](https://4.imimg.com/data4/CT/PW/MY-9606729/dc-motor-60-rpm-500x500.jpg)\

   A dc motor converts electrical energy to mechanical energy. Two dc motor are to be used for driving the
   wheels connected to the robot.[8]



2.Battery

![](https://sc01.alicdn.com/kf/HTB1WEt9XgvD8KJjy0Fl761gBFXar/Rechargeable-12v-7ah-gel-UPS-Battery.png_350x350.png)\
   
   Battery is used to supply power to the dc motors and controllers. A 12v dc battery can be used
   by our robot for driving dc motors. A 5 volt supply is used by the controller and for driving
   relays.[9]

3.Arduino
\
![](https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg)\
   An easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a 
   button,or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something 
   online. You can tell your board what to do by sending a set of instructions to the microcontroller on the board. To do 
   so you use the Arduino programming language (based on Wiring), and the Arduino Software (IDE), based on Processing. [10]

4.Motor controller
\
![](https://i.ytimg.com/vi/o0zjkCtv1LM/hqdefault.jpg)

   A motor controller is a device or group of devices that serves to govern in some predetermined manner the performance 
   of an electric motor. A motor controller might include a manual or automatic means for starting and stopping the 
   motor, selecting forward or reverse rotation, selecting and regulating the speed, regulating or limiting the torque, 
   and protecting against overloads and faults.[11]
\
5.Spur Gears
\
![](http://projectpoint.in/thumb.php?f=image/data/000_1803p.jpg&w=400)
   
   These are Just normal gears that are used to allow the Bot to move along its defined mechanism.[12]\
6.Sensors
\
![](https://www.robomart.com/blog/wp-content/uploads/2015/10/SKU026931_4-300x300.jpg)

   These are some extra items that can be used to make the Bot more compatible and user friendly. Sensors help minimise errors and detect obstacles on it's path.Ultrasonic sensors can beep when a particular condition is achieved.[13]


                        Table 1 Information collected from various sources


   |Sl.No.|Components Used|Mechanism/working principle identified|Links|
   |:-------|:-------------|:----------------------------|:---------|
   |1|DC Motor [electronic]|converts electrical energy into mechanical energy|[https://www.electricaleasy.com](https://www.electricaleasy.com)|
   |2|Battery [electronic]|Electrochemical reactions,Electromotive force|[https://en.m.wikipedia.org](https://en.m.wikipedia.org)|
   |3|Arduino[Electronic]|It is a microcontroller that can be used to programme,erase,and reprogramme at any given time.|[https://www.semanticscholar.org>paper](https://www.semanticscholar.org>paper)|
   |4|Motor Controller[electronic]|selects and regulates the speed, regulates or limits the torque,  and protects against overloads and faults.|[https://en.wikipedia.org/wiki/Motor_controller](https://en.wikipedia.org/wiki/Motor_controller)|
   |5|Spur gear [mechanical]|tranfer motion from one shaft to a parallel shaft|[https://www.instrutables.com](https://www.instrutables.com)|
   |6|Sensors [electronic]|mainly used to detect obstacles in the path of its motion|https://www.azosensors.com/article.aspx?ArticleID=339|
#### Circuit Design
A standard circuit board for the bot would be-


![image](https://user-images.githubusercontent.com/46926476/52163214-27f1f980-2705-11e9-86ed-90f0e08dc4aa.png)[3]

## INTERESTING IDEAS TO BE GATHERED FROM SURROUNDINGS

EXCAVATORS
![working of excavator](https://upload.wikimedia.org/wikipedia/commons/1/1d/Excavator_mechanism.gif)

(image courtesy: https://wikipedia.org/excavators)

Principle - Hydraulic pumps drive the system through the power of the engine which are transmitted to the hydraulic motors, hydraulic cylinders and other actuators, which then action to promote the work to complete a variety of jobs.


         Table 2 : Hints and Ideas that can be helpful for making seed sowing bot

|Sl.No.| Observation |Conclusion|
|:--|:----------------------------------------|:----------------------------|
|1|Tractors operated in fields have heavy base|Heavy base is required for our bot to make it stable|
|2|Tractors operated in fields have ridges on their wheels|Ridged wheels are required for smooth operation of the bot in farms|
|3|Tractors have strong claw-like structure|Bot should have strong claw-like structure for low level earth moving operation|
|4|Electronic Robots operated both on dc/ac have voltage regulators|Voltage regulators are needed in our bot to so that the bot can be operated by a fixed output voltage|
|5|IR(Infrared) or ultrasonic sensors present in electronic toy cars are used to detect obstacles in its path| Our  bot needs IR sensors to detect obstacles in it path to avoid damage to it|


                   Table 3 : Cost Estimation

|Sl.No.| Item |Estimated Cost in Rupees|
|:--|:----------------------------------------|:---------------|
|1|Arduino kit| 2100.00|
|2|Spur Gear|350.00|
|3|Seed Bucket|20.00|
|4|12V 3A-h DC supply|970.00|
|6|Supplementary items|300|
|||Total         : 3740.00|









## Reference:

1. https://www.arduino.cc/en/guide/introduction

2. https://en.wikipedia.org/wiki/Motor_controller

3. http://www.ijcstjournal.org/volume-5/issue-2/IJCST-V5I2P27.pdf

4. http://www.esuppliersindia.com/ksnm-marketing/wetland-seed-sowing-machine-pr2372945-sCATALOG-swf.html

5. https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Sowing_machine_Nordsten.jpg/300px-Sowing_machine_Nordsten.jpg

6. https://nevonprojects.com/automatic-seed-sowing-robot/

7. https://camo.githubusercontent.com

8. https://4.imimg.com/data4/CT/PW/MY-9606729/dc-motor-60-rpm-500x500.jpg

9. https://sc01.alicdn.com/kf/HTB1WEt9XgvD8KJjy0Fl761gBFXar/Rechargeable-12v-7ah-gel-UPS-Battery.png_350x350.png

10. https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Arduino_Uno_-_R3.jpg/220px-Arduino_Uno_-_R3.jpg

11. https://i.ytimg.com/vi/o0zjkCtv1LM/hqdefault.jpg

12. http://projectpoint.in/thumb.php?f=image/data/000_1803p.jpg&w=400

13. https://www.robomart.com/blog/wp-content/uploads/2015/10/SKU026931_4-300x300.jpg















