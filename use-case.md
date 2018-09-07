|Inputs|outputs|
|------|-------|
|1.power supply|1.robot ready to operate|
|2.Control commands|2.Robot works as directed|



## **Black Box**


![screenshot 12](https://user-images.githubusercontent.com/42489856/45203775-caaf6480-b29a-11e8-80a1-42f295493faa.png)

### Functions of the system:
1. Picking and Placing the objects through conveyor belt

Task associated with each function

|sl. no|Function 1|function 2|
|------|----------|----------|
|1.|Reading the given command|Reading the given command|
|2.|Moving to required area|Pick and placing objects as directed|


## Morphological chart

|sl.no|function|mean1|mean2|mean3|
|-----|--------|-----|-----|-----|
|1    |start the robot|through remote|through buttons/switch|through auto timmer|
|2   |picking and placing the objects |through arm like structures|through  grippers|lifting stands hook stuctures|
|3   |controls|through remote control|through joystick|through digital control like(bluetooth)|
|4   |movement|motor     |      |       |
 









# **Use Case Diagram**

![screenshot 8](https://user-images.githubusercontent.com/42489856/45201899-af415b00-b294-11e8-932a-098ab9ca903a.png)<br>



## 1.Turning on the robot

|User|System|
|----|------|
|Switching ON the power button|* Take power supply from the source|
|                             |*indication through LED|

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
