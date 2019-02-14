# **Problem Definition**

Design an attractive and automatic beach cleaning robot, whose cost should not exceed RS.5000 and weight should not exceed 5 kg. There is a size constraint of having the dimensions less than 15 x 10 x 10 inch and should be able to collect the garbage of weight spanning between 150-200 grams,and it's speed must be less than 0.1 m/s at a time it must be able to draw attention of people of its presence. And also Alert the user when power is low ,it must be able to store the collected garbage into bin and alert the operator once the bin is full, The bot should be able to change its path on encountering an obstacle.



# **FUNCTION TREE**
![tree](https://user-images.githubusercontent.com/46898624/52760552-fe569d80-3035-11e9-94ad-1679628b1b67.JPG)


## **INTERACTIONS:-**
## **TABLE 1**
## **USE CASE 1 :- ACTIVATION**

|STEPS|	USER ACTION	|  ROBOT ACTIONS       |
|:---:|:-----------------------:|:--------------------:|
|1    |	SWITCH ON	        |                      |
|2    |                         |RECEIVES THE COMMAND  |
|3    |	                        |ALL SYSTEMS GET TURNED ON |

# **TABLE 2**
## **USE CASE 2:-MOVEMENT OF THE ROBOT ON THE BEACH**

|STEPS| USER ACTION| ROBOT ACTIONS|
|-----|-----------------|-------------|
|4| SWITCH ON       |                               |
|5|                 |SYSTEM GET STARTED|
|6| GIVE COMMAND USING REMOTE |
|7|               |BOT START MOVING|
|8|                |EMITS BEEPING SOUND TO LET PEOPLE KNOW ITS PRESENCE|


# TABLE 3 

## **USE CASE 3 OBSTACLE SENSING MECHANISM**

|STEPS|SCENARIO| ROBOT ACTIONS|
|-----|-----------------|-------------|
|7|OBSTACLE ON PATH          | CHANGES TO ALTERNATE PATH|

# **TABLE 4**

## **USE CASE 4 SENSING AND ALERTING**

|STEPS| SCENARIO| ROBOT ACTIONS|
|-----|-----------------|-------------|
|8|BATTERY LOW          |ALERTS THE OPERATOR|
|9|BIN FULL             |MOVES TO DUMPING AREA ON PROJECTED PATH|

# **TABLE 5**

## **USE CASE 5  ENDING THE PROCESS**

|STEPS| USER ACTION| ROBOT ACTIONS|
|-----|-----------------|-------------|
|10| SWITCH OFF| COMPLETE SHUTDOWN |


# **BLACK BOX**
![49486794-dd1f4700-f865-11e8-9222-49808a6b4f91](https://user-images.githubusercontent.com/46890620/52711054-e0962380-2fb6-11e9-9086-6308c167f15a.png)


# **GLASS BOX**
![new microsoft word document_1](https://user-images.githubusercontent.com/46890620/52710964-a4fb5980-2fb6-11e9-95f9-159d582864eb.PNG)


##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean 2        |	Mean 3       |	Mean 4          |
|---------------|-------|----------------|-------------------|---------------|
|Communication	  |Bluetooth|	Wi-Fi	       |      Wired          |Switch           |         
|Sensing	  |IR	    |  Ultrasonic      |    Light      |	Proximity sensor               |      
|Base movement	  |Wheels   |Rack and Pinion mechanism |   Track wheel System    |     Robotic legs            | 
|Collecting waste	  |Gripper or pick and place system  |Conveyor belt   |     Shovel Bucket      |   Forklift      |

