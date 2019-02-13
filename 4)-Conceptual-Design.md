# **Problem Definition**

Design an attractive and automatic beach cleaning robot, whose cost should not exceed RS.5000 and weight should not exceed 5 kg. There is a size constraint of having the dimensions less than 15 x 10 x 10 inch and should be able to collect the garbage of weight spanning between 150-200 grams,and it's speed must be less than 0.1 m/s at a time it must be able to draw attention of people of its presence. And also Alert the user when power is low ,it must be able to store the collected garbage into bin and alert the operator once the bin is full, The bot should be able to change its path on encountering an obstacle.


## **INTERACTIONS:-**
## **TABLE 1**
## **USE CASE 1 :- ACTIVATION**

|STEPS|	USER INTERACTIONS	|  ROBOT ACTIONS       |
|:---:|:-----------------------:|:--------------------:|
|1    |	SWITCH ON	        |                      |
|2    |                         |RECEIVES THE COMMAND  |
|3    |	                        |SWITCHES THE ROBOT ON |

# **TABLE 2**
## **USE CASE 2:-MOVEMENT OF THE ROBOT ON THE BEACH**

|STEPS| USER INSTRUCTIONS| ROBOT ACTIONS|
|-----|-----------------|-------------|
|4|        |SENSES THE ACTUATION|
|5|        |MOVES ON THE BEACH|
|6|        |PLAY MUSIC TO DRAW ATTENTION OF PEOPLE|

# **TABLE 3**

USE CASE 3  TRASH COLLECT MECHANISM

|STEPS| USER INSTRUCTIONS| ROBOT ACTIONS|
|-----|-----------------|-------------|
|7|         |SENSES THE GARBAGE PUT IN THE BIN|
|8|         |PROVIDES CHOCOLATE|

# **TABLE 4**

## **USE CASE 4 OBSTACLE SENSING MECHANISM**

|STEPS| USER INSTRUCTIONS| ROBOT ACTIONS|
|-----|-----------------|-------------|
|9|          |SENSES THE OBSTACLE|
|10|     |CHANGES ITS PATH|

# **TABLE 5**

## **USE CASE 5 SENSING AND ALERTING**

|STEPS| USER INSTRUCTIONS| ROBOT ACTIONS|
|-----|-----------------|-------------|
|11|          |WHEN BATTERY LOW, ALERTS THE USER|
|12|          |WHEN BIN IS FULL, MOVES BACK TO THE ORIGINAL PLACE AND DUMP IT|

# **TABLE 6**

## **USE CASE 6  ENDING THE PROCESS**

|STEPS| USER INSTRUCTIONS| ROBOT ACTIONS|
|-----|-----------------|-------------|
|13| SWITCH OFF| SHUTS DOWN THE ROBOT|


# **BLACK BOX**
![49486794-dd1f4700-f865-11e8-9222-49808a6b4f91](https://user-images.githubusercontent.com/46890620/52711054-e0962380-2fb6-11e9-9086-6308c167f15a.png)


# **GLASS BOX**
![new microsoft word document_1](https://user-images.githubusercontent.com/46890620/52710964-a4fb5980-2fb6-11e9-95f9-159d582864eb.PNG)


##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean 2        |	Mean 3       |	Mean 4          |
|---------------|-------|----------------|-------------------|---------------|
|Communication	  |Bluetooth|	Wi-Fi	       |      Wired          |Switch           |         
|Sensing	  |IR	    |  Ultrasonic      |    Light      |	Proximity sensor               |      
|Base movement	  |Wheels   |Rack and Pinion mechanism |   Tracked wheels    |     Robotic legs            | 
|Collecting waste	  |Gripper  |Conveyor dragging  |     Open Basket       |   Forklift      |

