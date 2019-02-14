# **Problem Definition**

Design an attractive and automatic beach cleaning robot, whose cost should not exceed RS.5000 and weight should not exceed 5 kg. There is a size constraint of having the dimensions less than 15 x 10 x 10 inch and should be able to collect the garbage of weight spanning between 150-200 grams,and it's speed must be less than 0.1 m/s at a time it must be able to draw attention of people of its presence. And also Alert the user when power is low ,it must be able to store the collected garbage into bin and alert the operator once the bin is full, The bot should be able to change its path on encountering an obstacle.

# **FUNCTIONS TO BE PERFORMED BY THE ROBOT**

1) Realize SWITCH ON and OFF position.

2) Move on already fixed path.

3) Alert when low battery or full bin.

4) Display Good Day Message.

5) Sense Obstacle, change path.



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
![box3](https://user-images.githubusercontent.com/46898624/52763242-05cf7400-3041-11e9-89e2-ab2caf83df12.JPG)


-3036-11e9-85a5-3d0c644ff68f.JPG)
# **GLASS BOX**

![glass](https://user-images.githubusercontent.com/46898624/52761685-58f1f880-303a-11e9-9ecc-791e21008f5d.JPG)




##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean 2        |	Mean 3       |	Mean 4          |
|---------------|-------|----------------|-------------------|---------------|
|Communication	  |Bluetooth|	Wi-Fi	       |      Wired          |Switch           |         
|Sensing	  |IR	    |  Ultrasonic      |    Light      |	Proximity sensor               |      
|Base movement	  |Wheels   |Rack and Pinion mechanism |   Track wheel System    |     Robotic legs            | 
|Collecting waste	  |Gripper or pick and place system  |Conveyor belt   |     Shovel Bucket      |   Forklift      |

