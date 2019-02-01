## Questions and Answers
Questions|Answers|Category
-|-|-
1.What is the use of this bot?|It will be a rugged industrial bot used to fix the nuts and bolts. |Objective
2.What is its total expense?|Cost of the robot should be around Rs.5000/-|Objective
3.Who are the users of the bot?|The users are skilled labours. |Objective
4.What features are expected?|It should be able to fix nuts of required sizes.|Objective
5.What can be the sources of supply of electricity?|Electric supply must be both AC and DC. |Objective
6.What should be the size of the bot?|Dimensions of the robot should be 30cmX20cmX30cm .|Constraints
7.What should be the range between the user and robot?|Range should be around 1 meter. |Constraints
8.What must be the materials used to build the robot?|No particular material as such but the bot should be strong and rugged. |Constraints
9.what should be the weight of the bot?|Bot should weigh around 4 kg. |Constraints
10.How should the robot interact with the user?|It should work by sensing the gestures given by the user |Function
11.Should the bot be stationary or mobile?|The bot should be free to move around. |Function
12.What other functions should bot perform?|1) The bot should notify the completion of assigned work. 2) The bot should indicate low charge. 3) The bot should indicate after fixing 10 nuts/bolts.| Function                           
13.How should the bot notify its functions?|It should indicate.|Function

## Requirements as per survey
Observation and from Lit.Survey|Requirements
-|- 
1.Based on the requirements of the clients|An industrial bot should be designed to fix nuts and bolts. 
2.Based on the weight of the bot required by the client |The bot should not weigh more than 5 kg.
3.Based on the dimensions of the bot | The dimensions of the bot must be 30cmX20cmX30cm
4.Based on the cost of competing products in the market |The bot must cost between Rs.4000 to Rs.5000
5.People have tendency to buy the attractive and affordable goods | The bot must be good looking
6.Based on the indications given by the bot to the client | The bot should notify the completion of job, number of nuts/bolts fixed and that the battery is low 
Questions. Clients objective.

1.What should the bot do?

Ans:The bot should pick and drop the desired product.

2.How should the bot be able to use?

Ans:The bot should be easy and human interactive.

3.Is the bot mobile?

Ans:The bot should be mobile and easy to carry.

4.What is the source of the bot?

Ans:The source of the bot is battery.

Identify constraints. 

1.What is the size of the bot?

Ans:The size should be (30*20)cm.

2.What should be the weight of the bot?

Ans:The weight should be less than 3 kg.

3.What should be the cost of the bot?

Ans:The cost should not exceed RS 4000.

4.What should be the environment the bot should work?

Ans:The bot should be able to work on hard roads and tough terrains.

5.What should be the distance at which the bot should be handled?

Ans:The area of use should be 2mtr to 3mtrs.

6.Should the bot detect the obstacle,If yes up-to what height the obstacle should be ignored?

Ans:The bot should move on obstacle if the size of obstacle is small.

Establish Functions.


1.It should pick up and drop the desired product in particular place.

2.The bot should beep/notify when task is completed.

3.It should detect the obstacle and change its course/direction when obstacle blocks it way.

4.The bot should move in hard terrain and it should withstand deformations.

5.The product weight should be less than 3 kg if it exceeds then it should notify.

6.The bot should beep as many as cycles it has completed.

|Observation and lit survey                                              |                Requirements                   |
|------------------------------------------------------------------------|:---------------------------------------------:|
|1.The bot should detect the obstacle                                    |                 IR SENSOR                     |
|2.For the movement of the bot it should understand the gestures         |        ACCELERATOR  AND GYROSCOPE SENSOR      |
|3.For picking up and dropping the desired product,the weight of the 
desired product should be less than 1 kg.                                |               WEIGHT SENSOR                   |               
|4.The bot should sense the gestures within the desired range , 1mts to   
  2mts.                                                                  |               SUPERSONIC SENSOR               | 
|5.Since the bot has to pick and place the product it has to be supplied 
   with power supply.                                                    |                    BATTERY                    | 

IDENTIFY CLIENTS OBJECTIVE

PREPARING LIST OF DESIGN OBJECTIVES

|SI NO|                         OBJECTIVES                                                            |
|-----|:---------------------------------------------------------------------------------------------:|
|1    | MAIN WORKING OF THE BOT.(PICK AND PLACE THE OBJECT)                                           |
|2    | MOBILITY/PORTABILITY OF THE BOT                                                               |
|3    | SHOULD BE USER FRIENDLY                                                                       |
|4    | THE SOURCE OF SUPPLY TO BOT IS THROUGH BATTERY                                                |
|5    | THE BOT SHOULD WEIGH LESS THAN 3 KG,AND COST LESS THAN RS 4OOO,AND IT SIZE SHOULD BE (30*20)CM |
|6    | AREA OF OPERATION SHOULD BE LESS THAN 2 MT                                                    |

PRIORITIZE THE IDENTIFIED DESIGN OBJECTIVES.


|OBJECTIVE    |  PORTABILITY  |   FUNCTION  |   BATTERY        |  EASY TO USE          |
|-----------  |:-------------:|:-----------:|:----------------:|:---------------------:|                
|PORTABILITY  |      **       |    0        |    0             |    1                  |
|FUNCTION     |      1        |    **       |    0             |    1                  |
|BATTERY      |     1         |    1        |    **            |    1                  |
|EASY TO USE  |   0           |   0         |    0             |     **                |


RANK 

1.BATTERY. 

2.FUNCTION.

3.PORTABILITY.

4.EASY TO USE.

PROBLEM DEFINITION VERSION 1.1

**DESIGN A MACHINE WHICH WORKS ON BATTERY ,WHICH PICKS AND DROPS A GIVEN PRODUCT WHICH IS PORTABLE AND USER FRIENDLY.**

IDENTIFY THE CONSTRAINTS

1.COST OF MANUFACTURE SHOULD NOT EXCEED  RS 4000.

2.THE SIZE OF THE BOT SHOULD BE (30*20)CM.

3.THE WEIGHT OF THE BOT SHOULD BE 3 KG.

4.THE BOT SHOULD DETECT THE OBSTACLES IF PRESENT.

PROBLEM DEFINITION VERSION 1.2.

**DESIGN A MACHINE WHICH WORKS ON BATTERY ,WHICH PICKS AND DROPS A GIVEN PRODUCT WHICH IS PORTABLE AND USER FRIENDLY,COST OF MANUFACTURE SHOULD BE LESS THAN RS 4000,SIZE SHOULD BE 30 * 20 CMS AND IT SHOULD SENSE/DETECT OBSTACLES AND WEIGHS LESS THAN 3 KG.**

ESTABLISH FUNCTIONS.

1.DETECTS AND CHANGES IT COURSE WHEN OBSTACLE IS TOO BIG.

2.BEEPS/NOTIFY WHEN TASK IS COMPLETED.

3.MOVES IN THE GIVEN AREA OF CONSIDERATION.

PROBLEM DEFINITION VERSION 1.3

**DESIGN A MACHINE WHICH WORKS ON BATTERY ,WHICH PICKS AND DROPS A GIVEN PRODUCT WHICH IS PORTABLE AND USER FRIENDLY,COST OF MANUFACTURE SHOULD BE LESS THAN RS 4000,SIZE SHOULD BE 30 * 20 CMS AND IT SHOULD SENSE/DETECT OBSTACLES AND WEIGHS LESS THAN 3 KG,DETECTS AND CHANGES ITS COURSE WHEN OBSTACLE IS TOO BIG.BEEPS WHEN TASK IS COMPLETED,AND MOVES IN THE GIVEN AREA OF CONSIDERATION.**


