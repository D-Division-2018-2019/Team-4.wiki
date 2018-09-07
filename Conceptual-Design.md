|Inputs|Outputs|
|------|-------|
|1.Power supply|1.Robot ready to operate|
|2.Control commands|2.Robot works as directed|



## **Black Box**
![screenshot 13](https://user-images.githubusercontent.com/42519447/45232531-5eaa1c00-b2ed-11e8-9d43-6faf4ecba514.png)



### Functions of the system:
1. Picking and Placing the objects through conveyor belt

Task associated with each function

|Sl. no|Function 1|Function 2|
|------|----------|----------|
|1.|Reading the given command|Reading the given command|
|2.|Moving to required area|Pick and placing objects as directed|


## Morphological chart

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|-----|--------|-----|-----|-----|-------|
|1    |Switch ON or OFF the robot|Remote|Buttons/switch|Auto timer||
|2   |Picking and placing the objects |Arm like structures|Grippers|Lifting plates/stands|Hook stuctures|
|3   |Controls|Remote control|Joystick|Digital control(bluetooth)|Voice detection|
|4   |Movement|Wheel|Conveyor belt|       |
 









# **Use Case Diagram**

![screenshot 9](https://user-images.githubusercontent.com/42571378/45233949-f578d780-b2f1-11e8-9bf5-3b5049c0c88f.png)
<br>



## 1.Turning on the robot

|User|System|
|----|------|
|Switching ON the power button|* Take power supply from the source|
|                             |* Indication through LED|

## 2. Picking and placing the robot

|User|System|
|----|------|
|Moving the robot towards the object|Move as the instructions given|
|Picking the object through remote control| Pick as the instructions given|
|Moving the robot towards the required area|Move as the instructions given while holding the object|
|Placing the object|Place the object in required area|

## 3.Turning off the robot

|User|System|
|----|------|
|Switching OFF the power button|Stop taking power supply|
|                              |Indicates by turning off the LED|
