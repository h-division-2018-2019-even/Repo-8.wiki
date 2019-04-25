## **Subsystem - FUNNEL ARRANGEMENT FOR DROPPING OF SEEDS**

## **Fabrication Details**

**Funnel**

A plastic funnel is selected as a channel for dropping the seeds at a desired location. The plastic funnel arrangement is light in weight. As it is light in weight it will not interfere with the overall performance of the bot and will not add up much to the weight of the bot and the dc motor used can carry it and dig the soil seamlessly.

The funnel is fixed to a support made of foam sheet mounted perpendicularly on the bot with the help of L-clamps by drilling holes on its upper conical surface and then fitted with the help of nuts and bolts.

**Valve-like arrangement**

A small disk made of foam sheet of radius ( 3.5 cm ) is chosen as a valve for controlling the flow of seeds from the funnel. Required no. of seeds can be dropped at the specified location by controlling the rotation of the disk . The disk is fitted with a stepper motor.
Reasons:

1.Foam sheet is light in weight but strong.
2.Foam sheet is cost-effective

## **Interaction aspect details**

**Steps:**

1.The bot will stop at the desired spot on the ground (to be controlled wirelessly).

2.The disk will rotate by certain angle allowing the seeds to drop.

3. Once the seeds are dropped the disk will again rotate by certain angle closing the open end of the funnel.

4.The bot will resume its movement once the seed is dropped (to be controlled wirelessly).

5.Hence the disk acts like a valve-like arrangement controlling the movement of the seeds through the funnel.

**Summary**

The digger will till the soil as the bot moves while the soil coverer will cover the seed with the tilled soil as the bot moves forward.

**Code snippet for controlling the movement of disc**

#include <Stepper.h>

const int stepsPerRevolution = 200; 

// change this to fit the number of steps per revolution

// for our motor

// initialize the stepper library on pins 8 through 11:

Stepper myStepper(stepsPerRevolution, 4,5,6,7);

void setup() 

{  
   Serial.begin(9600);

   myStepper.setSpeed(60);

  pinMode(8,INPUT);

  pinMode(11,OUTPUT);

}
void loop()

{

  if(x=='6')
  {
   
  myStepper.step(stepsPerRevolution);

  delay(1);

 myStepper.step(-stepsPerRevolution);

  delay(1);

}

}
![image](https://user-images.githubusercontent.com/46926476/56721012-a1781180-6761-11e9-8f78-a36b19ed749a.png)
Funnel arrangement for dropping the seeds
![image](https://user-images.githubusercontent.com/46926476/56721430-7e019680-6762-11e9-9f1a-62a3e807e8fe.png)
Funnel arrangement
![image](https://user-images.githubusercontent.com/46926476/56721118-d84e2780-6761-11e9-89ca-b9eb827b414e.png)
Foam disk for valve-like arrangement
## **BILL OF MATERIALS**
|Slno.|Component|Dimensions|
|:-----|:----------|:-----------|
|01|Plastic Funnel|7 cm dia 6.8 cm length|
|02|Foam disk|7 cm dia|
|03|Stepper motor|Rated Voltage: 5V DC, Number of Phases: 4|
|04|Nuts.|4* 5 mm dia and 6*  4 mm dia|
|05|Bolts|4 mm dia|
|06|Foam board support|14.2 cm X 7.2 cm X 0.01 cm|