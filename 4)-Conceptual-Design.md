# **Problem Definition**

Design an attractive and automatic beach cleaning robot, whose cost should not exceed RS.5000 and weight should not exceed 5 kg. There is a size constraint of having the dimensions less than 15 x 10 x 10 inch and should be able to collect the garbage of weight spanning between 150-200 grams,and its speed must be less than 0.1 m/s at a time it must be able to draw the attention of people of its presence. And also Alert the user when power is low, it must be able to store the collected garbage into the bin and alert the operator once the bin is full, The bot should be able to change its path on encountering an obstacle.


# **FUNCTION TREE**

![fttttttttttttttttttttttttttttttttttttttttjpg](https://user-images.githubusercontent.com/46898624/53065972-e67a9000-34f3-11e9-9791-56615381b974.JPG)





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
|4| REMOTE CONTROLLED COMMANDS |
|5| PRESS F               |BOT STARTS MOVING Forward
|6| PRESS B|BOT MOVES BACKWARD|
|7| PRESS R |BOT MOVES RIGHT|
|8| PRESS L|BOT MOVES LEFT|
|9|         |SIMULTANEOUSLY EMITS PERIODIC SOUND TO LET PEOPLE KNOW OF ITS PRESENCE|
|10| PRESS P | MOVES THE ARM TOWARDS THE TRASH|
|11| PRESS Q |LIFTS THE GARBAGE|
|12| PRESS S |TURNS TOWARDS THE BIN|
|13|PRESS T|DROPS THE GARBAGE INTO THE BIN|
|14|PRESS W|DROPS ALL THE COLLECTED WASTE FROM THE BIN|


# **TABLE 3**

## **USE CASE 3 SENSING AND ALERTING**

|STEPS| SCENARIO| ROBOT ACTIONS|
|-----|-----------------|-------------|
|15|BATTERY LOW          |ALERTS THE OPERATOR|


# **TABLE 4**

## **USE CASE 4  ENDING THE PROCESS**

|STEPS| USER ACTION| ROBOT ACTIONS|
|-----|-----------------|-------------|
|16| SWITCH OFF| COMPLETE SHUTDOWN |


# **BLACK BOX**
![box3](https://user-images.githubusercontent.com/46898624/52763242-05cf7400-3041-11e9-89e2-ab2caf83df12.JPG)



# **GLASS BOX**

![capture](https://user-images.githubusercontent.com/46890620/52946094-36910f80-3399-11e9-9925-2595941f54db.PNG)



##  **MORPHOLOGICAL CHART**

|Function	  |Mean 1   |	  Mean 2        |	Mean 3       |	Mean 4 |
|---------------|-------|----------------|-------------------|---------------|
|Communication	  | Wired | Wireless |         
|Sensors	  |IR	    |  Ultrasonic      |    Light      |	Proximity sensor               |      
|Base movement	  |Wheels   | Track wheel System | Robotic legs | 
|Waste-collecting system|Gripper/PAP system  |Conveyor belt   |     Shovel Bucket      |   Forklift      | 


# **VARIOUS CONCEPTS**


1] ![new doc 2019-02-17 08 42 54_1](https://user-images.githubusercontent.com/46898624/52912460-e2722680-32d7-11e9-9fdf-b67d929e1650.jpg)

2] ![new doc 2019-02-17 08 45 48_1](https://user-images.githubusercontent.com/46898624/52912463-e9993480-32d7-11e9-9f99-bf4ca1effe7e.jpg)

3] ![new doc 2019-02-17 08 47 06_1](https://user-images.githubusercontent.com/46898624/52912467-f453c980-32d7-11e9-8b0d-2942275f23b7.jpg)

4] ![new doc 2019-02-17 08 47 35_1](https://user-images.githubusercontent.com/46898624/52912472-fcac0480-32d7-11e9-873a-dfba6feba3ce.jpg)








