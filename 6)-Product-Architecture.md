# **Clustering of subsystem**

![capture](https://user-images.githubusercontent.com/46890620/52912842-4519f100-32dd-11e9-9b51-faebb2657634.PNG)


# **Subsystem**

1.Control unit.

2.Pick and place unit.

3.Locomotive and conveyor unit.


# **Component Hierarchy**


## **Interactions between subsystems**

### CONTROL UNIT :
| Control unit | Input             | Locomotive unit | Pick and place unit | 
|:------------:|:-----------------:|:---------------:|:-------------------:|
|              |Material           |       0         |          0          |      
|              |Data               |       1         |          0          |      
|              |Energy             |       0         |          0          |  
|              |Spatial arrangement|       0         |          0          |

JUSTIFICATION:- 


1) Control unit sends input data in the form of Bluetooth signal for actuation in response with locomotory unit.(DATA)


2) Display unit displays the total count of boxes in response to control unit.(DATA)


### LOCOMOTIVE UNIT :
|Locomotive unit | Input             | Control  unit   | Pick and place unit |  
|:--------------:|:-----------------:|:---------------:|:-------------------:|
|                |Material           |        0        |          0          |             
|                |Data               |        1        |          1          |            
|                |Energy             |        0        |          1          |             
|                |Spatial arrangement|        0        |          1          |            

JUSTIFICATION:-
 

1) Locomotory unit responses the input data provided by control unit for actuation.(DATA)


2) Locomotory unit sends data in response to pick and place the object.(DATA)


3) Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)


4) Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)



### PICK AND PLACE UNIT :

| Pick and place unit | Input             | Control  unit   | Locomotive unit     | 
|:-------------------:|:-----------------:|:---------------:|:-------------------:|
|                     |Material           |        0        |         0           |            
|                     |Data               |        0        |         1           |             
|                     |Energy             |        0        |         1           |             
|                     |Spatial arrangement|        0        |         1           |             


JUSTIFICATION:-


1) Pick and place unit receives data  to pick and place the boxes in response to locomotory unit.(DATA)

2) Energy is transferred from locomotive to pick and place unit in order to achieve arm movement.(ENERGY)

3) Pick and place robot is longitudinally aligned to locomotive unit.(SPATIAL ARRANGEMENT)
  
