# **Subsystem - Soil digging and covering**

## **Fabrication Details**

**Soil digger**

A cuboidal foam block (15 cm x 4.5 cm x 1.6 cm ) is selected as a soil digging tool as it is lightweight but strong. Its strength ensures that the digger does not break should any obstacle arises in its path. As it is light in weight it will not interfere with the overall performance of the bot and will not add up much to the weight of the bot and the dc motor used can carry it and dig the soil seamlessly.

The front end of the foam block is made triangular in shape. Its front edge is made sharp enough to dig the soil. It is fitted to the bot with the help of L clamps.

**Soil coverer**

A (14.6 cm x 9 cm ) rectangular sheet metal is chosen as a soil coverer. 2 holes are drilled in it to fit it to the back of the bot through nuts and bolts.

Reasons:

1.Sheet metal is light in weight but strong.
2.Its sharp edges will effectively cover the soil. As the surface area at the edge is very small it will ensure that
 fine granules of soil should not escape below it.
3.Sheet metal is cost-effective

## **Interaction aspect details**

**Steps:**

1.The digger at the front of the bot will till the soil as the bot moves forward.

2.The bot will stop at the desired spot on the ground (to be controlled wirelessly).

3.Seed will be dropped through the funnel at that spot.

4.The bot will resume its movement once the seed is dropped (to be controlled wirelessly).

5.As the bot moves forward the soil coverer will cover the seed with the tilled soil.

**Summary**

The digger will till the soil as the bot moves while the soil coverer will cover the seed with the tilled soil as the bot moves forward.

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
Subsystem: Soil Digger
![image](https://user-images.githubusercontent.com/46926476/56663605-1bf25400-66c4-11e9-901c-57e29ef89e33.png)
Subsystem : Soil coverer
## **BILL OF MATERIALS**
|Slno.|Component|Dimensions|
|:-----|:----------|:-----------|
|01|Soil Digger made of foam block|15 cm x 4.5 cm x 1.6 cm|
|02|Soil coverer made of sheet metal|14.6 cm x 9 cm |
|03|L-clamp|0.5 inch|
|04|Nuts.|3* 5cm length and  4 mm dia|
|05|Bolts|4 mm dia|
