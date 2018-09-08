## **Problem Definition** <br>

"Design a pick and place robot for cargo warehouse industrialists which should safely and pick and properly place the objects, should be easily operable, should have fast average time setup & should be user friendly. Robot must have a size of 20cm*20cm, capable of lifting 20-50g of weight, different shapes of objects like cubical,cylindrical, spherical and movable by wireless controlling system, it should move easily to handle the objects, it should also lift standard small to medium sized industrial objects and be able to indicate through LED".

# Use Case Diagram

![screenshot 18](https://user-images.githubusercontent.com/42519447/45251117-6bb32380-b35e-11e8-8f9a-73943a211ad4.png)
<br>



## 1.Turning on the robot

|User|System|
|----|------|
|Switching ON the power button|* Take power supply from the source|
|                             |* Indication |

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
|                              |Indication|

### Inputs and outputs of the system
|Inputs|Outputs|
|------|-------|
|1.Power supply|1.Robot ready to operate|
|2.Control commands|2.Robot works as directed|



## **Black Box**
![screenshot 13](https://user-images.githubusercontent.com/42519447/45232531-5eaa1c00-b2ed-11e8-9d43-6faf4ecba514.png)



### Functions of the system:
1. Picking and Placing the objects through conveyor belt.
2. Indication of work done

Task associated with each function

|Sl. no|Function 1|Function 2|
|------|----------|----------|
|1.|Reading the given command|Reading the given command|
|2.|Moving to required area|Pick and placing objects as directed|

## Glass Box

![screenshot 21](https://user-images.githubusercontent.com/42489856/45249565-fc2e3b80-b33f-11e8-931e-5ea6ea30b3d8.png)
<br>
![screenshot 19](https://user-images.githubusercontent.com/42489856/45249574-34357e80-b340-11e8-9522-b10504ae96bf.png)
<br>
![screenshot 20](https://user-images.githubusercontent.com/42489856/45249577-516a4d00-b340-11e8-8176-4fd940d75587.png)
<br>


## Morphological chart

|Sl.no|Function|Mean 1|Mean 2|Mean 3|Mean 4|
|----|--------|-----|-----|-----|-------|
|1   |Switch ON or OFF the robot|Remote|Buttons/switch|Auto timer||
|2   |Picking and placing the objects |Fork lift|Grippers|Gripper mounting plates|Hook stuctures|
|3   |Controls|Remote control|Joystick|Digital control(bluetooth)|Voice detection|
|4   |Indication|LED|Buzzer|Voice|Display|
<br>

<br>

## **Designs**<br>


### Design idea 1
![new doc 2018-09-08 08 33 01_1](https://user-images.githubusercontent.com/42489856/45251848-aae77180-b36a-11e8-9334-e17b9522aed5.jpg)

### Design idea 2
![new doc 2018-09-08 08 33 01_2](https://user-images.githubusercontent.com/42519447/45250121-8d0a1480-b34a-11e8-9ab3-ed5fb281d0c0.jpg)

### Design idea 3
![new doc 2018-09-08 08 33 01_4](https://user-images.githubusercontent.com/42489856/45251851-ba66ba80-b36a-11e8-9bc8-0bf57cb8cbe5.jpg)

### Design idea 4
![new doc 2018-09-08 08 33 01_4](https://user-images.githubusercontent.com/42489856/45250096-179e4400-b34a-11e8-80bd-9a3ef92197dd.jpg)

### Design idea 5
![new doc 2018-09-08 13 00 10_1](https://user-images.githubusercontent.com/42489856/45251740-e5e8a580-b368-11e8-92fb-0cf0793b7ccb.jpg)


