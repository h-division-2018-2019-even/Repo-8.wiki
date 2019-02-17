
# BLACK BOX REPRESENTATION


![blackbox1](https://user-images.githubusercontent.com/46989137/52728366-2bc32d00-2fdd-11e9-9386-0ad556c22328.PNG)




## Main functions

1. Digging.
2. Sowing.
3. Covering the sowed area with soil.
4. Detecting obstacles.
5. change its path through wireless-control.
6. Indicate if the seed container gets empty.
7. Notify when the process completes.

## User action and System behavior

|User action|System behavior|
|:----------|:------------|
|Start the robot|  - |
|        -           |Indicate the container is empty to user.|
|Loading seeds|   -      |
|      -      |Accepts seeds.|
|       -      |Stores seeds.|
|Enter the type of seed|    -     |
|    -      |Accepts the input, digs the ground to required level according to input.|
|    -       |Sow the seeds.|
|  -      | Cover the sowed area with soil.|
|    -   |Alerts if obstacles are found and then pauses.|
|Change direction through wireless control|    -     |
|    -     |Accepts input.|
|    -      |The tiller moves/goes up and bot changes direction according to input.|
|    -    |Robot proceeds.|
|     -     |Notify when the process gets completed.|
|switch-off the robot|    -  |
|    -       |The robot gets turned off.|

 
## Function Tree


<img width="4000" alt="functiontree2" src="https://user-images.githubusercontent.com/46989137/52731066-da1da100-2fe2-11e9-9ec4-9760203c2586.PNG">


## Glass Box


![glassbox](https://user-images.githubusercontent.com/46989137/52734919-61234700-2fec-11e9-9dfd-b509ade10a79.PNG)


## Morphological Chart

|Function|Mean1|Mean2|Mean3|Mean4|Mean5|
|:--------|:-------|:---------|:------|:-------|:-----|
|Movement|off-road wheels|MiniQ motor wheel set with encoder|Tank tracks|Caster wheels|-|
|Digging Mechanism|Crane|land divider| Trencher|Tiller|Broadfork|
|Seed dropping Mechanism|Conveyor belt|semi split disc with funnel|cup feed mechanism with wheel|four bar linkage mechanism|-|
|soil cover|Roller|Rubber sheet|metal sheet|Rake|Blade harrow leveler|
|sensor| IR sensor| Ultrasonic sensor|displacement sensor|-|-|
|Indicator|LED Light|Beep|Message on mobile|all three|-|

## Concept Design 1

* Movement through MiniQ motor wheel set with encoder
* Digging through a claw
* seed dropping through four bar linkage mechanism
* covering soil with rubber sheet

![image](https://user-images.githubusercontent.com/46926476/52895357-14ec2880-31df-11e9-810c-0fe35a285cc6.png)

## Concept design 2

* Movement through off-road wheels
* Digging through Broadfork
* Seed dropping through cup feed mechanism with wheel with compartments.
* Covering soil through metal plate.

![image](https://user-images.githubusercontent.com/46926476/52895302-4e706400-31de-11e9-8995-36fda8d0d668.png)

## Concept design 3

* movement through caster wheels
* Digging through metal claw
* Seed dropping through conveyor belt with hole
* Covering soil with roller
 

![img20190216093726](https://user-images.githubusercontent.com/46989137/52895879-621fc880-31e6-11e9-8188-6d3e33e466a4.jpg)

## concept design 4

* Movement through chain drive
* Digging through sharp metal 
* Seed dropping through semi split disc with funnel
* Covering soil with blade harrow leveler 


![img_20190217_214132](https://user-images.githubusercontent.com/46989137/52915779-047e9f80-32fe-11e9-88a5-c801ea2f36b3.jpg)







