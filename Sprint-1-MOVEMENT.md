## **Subsystem- Movement of the bot**

## **Fabrication Details**

**Base**

A thin foam sheet (300 mm  x 200 mm x 10 mm ) is selected as the base of the boy as it is lightweight but strong. Its strength ensures that the base can withstand the weight of all the heavy components placed on it. As it is light in weight it will not interfere with the overall performance of the bot and will not add up much to the weight of the bot and the dc motor used can help it to move forward and dig the soil seamlessly.

## **Interaction aspect details**

**Steps:**

1.The bot can move forward, backward, right and left, to be controlled wirelessly by MIT app.

2.The bot will stop at the desired spot on the ground (to be controlled wirelessly).

3.Seed will be dropped through the funnel at that spot.

4.The bot will resume its movement once the seed is dropped (to be controlled wirelessly).

5.As the bot moves forward the soil coverer will cover the seed with the tilled soil.

6.The bot will also stop should any obstacle occurs in its path.It will resume its movement once the obstacle is removed


**Code snippet for movement of bot**

void loop()

{

  int x=Serial.read();

  long int duration;

  int distance;

  if(x=='1')

  {

    digitalWrite(10,HIGH);

    digitalWrite(11,LOW);

    digitalWrite(12,HIGH);

    digitalWrite(13,LOW);

  } 

  if(x=='2')

  {

    digitalWrite(10,LOW);

    digitalWrite(11,HIGH);

    digitalWrite(12,LOW);

    digitalWrite(13,HIGH);

  }

  if(x=='3')

  {

    digitalWrite(10,LOW);

    digitalWrite(11,LOW);


    digitalWrite(12,HIGH);

    digitalWrite(13,LOW);

  }

  if(x=='4')

  {

    digitalWrite(10,HIGH);

    digitalWrite(11,LOW);

    digitalWrite(12,LOW);

    digitalWrite(13,LOW);

  } 
![image](https://user-images.githubusercontent.com/46926476/56663310-69ba8c80-66c3-11e9-928f-6dd7c776e830.png)

![image](https://user-images.githubusercontent.com/46926476/56663605-1bf25400-66c4-11e9-901c-57e29ef89e33.png)

![image](https://user-images.githubusercontent.com/46926476/56721264-26fbc180-6762-11e9-87d3-5f95eebaa404.png)
Dc motor for controlling the movement
![image](https://user-images.githubusercontent.com/46926476/56721294-3713a100-6762-11e9-85cb-5070fdd72c80.png)
Ultrasonic sensor for detecting obstacles
## **BILL OF MATERIALS**
|Slno.|Component|Dimensions/Specification|
|:-----|:----------|:-----------|
|01|Base made of foam sheet |300 mm  x 200 mm x 10 mm|
|02|DC Motor|12V 60 rpm |
|03|L-clamp|0.5 inch|
|04|Nuts.|2* 5cm length and  3 mm dia|
|05|Bolts|3 mm dia|
|06|Ultrasonic sensor|2cm to 400 cm|

