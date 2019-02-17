# **Problem Definition**

Design an attractive and automatic beach cleaning robot, whose cost should not exceed RS.5000 and weight should not exceed 5 kg. There is a size constraint of having the dimensions less than 15 x 10 x 10 inch and should be able to collect the garbage of weight spanning between 150-200 grams,and its speed must be less than 0.1 m/s at a time it must be able to draw the attention of people of its presence. And also Alert the user when power is low, it must be able to store the collected garbage into the bin and alert the operator once the bin is full, The bot should be able to change its path on encountering an obstacle.

# **FUNCTIONS TO BE PERFORMED BY THE ROBOT**

1) SWITCH ON and OFF position.

2) Move on an already fixed (preprogrammed) path.

3) Alert at times like low battery.

4) Move to dump sight when the bin gets full.

5) Display "Have a Good Day" Message.

6) Sense obstacle, change the path.



# **FUNCTION TREE**

![ft](https://user-images.githubusercontent.com/46898624/52912291-6e368380-32d5-11e9-9796-b1397516e69c.JPG)



## **INTERACTIONS:-**
## **TABLE 1**
## **USE CASE 1 :- ACTIVATION**

|STEPS|	USER ACTION	|  ROBOT ACTIONS       |
|:---:|:-----------------------:|:--------------------:|
|1    |	SWITCH ON	        |                      |
|2    |                         |RECEIVES COMMAND  |
|3    |	                        |ALL SYSTEMS GET TURNED ON |

# **TABLE 2**
## **USE CASE 2:-MOVEMENT OF THE ROBOT ON THE BEACH**

|STEPS| USER ACTION| ROBOT ACTIONS|
|-----|-----------------|-------------|
|4| SWITCH ON       |                               |
|5|                 |SYSTEMS GET STARTED|
|6| Remote-controlled commands |
|7|               |BOT STARTS MOVING|
|8|                |EMITS BEEPING SOUND TO LET PEOPLE KNOW OF ITS PRESENCE|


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



# **GLASS BOX**

![glass](https://user-images.githubusercontent.com/46898624/52761685-58f1f880-303a-11e9-9ecc-791e21008f5d.JPG)




##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean 2        |	Mean 3       |	Mean 4          | Mean 5 |
|---------------|-------|----------------|-------------------|---------------|----------|
|Communication	  | Wired | Wireless |         
|Sensors	  |IR	    |  Ultrasonic      |    Light      |	Proximity sensor               |      
|Base movement	  |Wheels   | Track wheel System | Robotic legs | 
|Waste-collecting system|Gripper/PAP system  |Conveyor belt   |     Shovel Bucket      |   Forklift      |    Open Bin|


# **VARIOUS CONCEPTS**


1] ![new doc 2019-02-17 08 42 54_1](https://user-images.githubusercontent.com/46898624/52912460-e2722680-32d7-11e9-9fdf-b67d929e1650.j pg)

2] ![new doc 2019-02-17 08 45 48_1](https://user-images.githubusercontent.com/46898624/52912463-e9993480-32d7-11e9-9f99-bf4ca1effe7e.j pg)

3] ![new doc 2019-02-17 08 47 06_1](https://user-images.githubusercontent.com/46898624/52912467-f453c980-32d7-11e9-8b0d-2942275f23b7.j pg)

4] ![new doc 2019-02-17 08 47 35_1](https://user-images.githubusercontent.com/46898624/52912472-fcac0480-32d7-11e9-873a-dfba6feba3ce.j pg)








