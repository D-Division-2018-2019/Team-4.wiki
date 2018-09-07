# Problem Definition
1. ### Need Statement:"Pick and Place Robot"
2. ### Designers: Amrut K, Shashank , Shivaprasad , Vedanth S
3. ### Client: Madhu Asundi
4. ### Users:Industrialists

| Questions such as|Answers from the client|This question helps the designer to|
|------------------|-----------------------|-----------------------------------|
|1.What is the use of the robot?|Pick and place objects|
|2.what features are expected?|LED Indication|Identify client's objectives|
|3.what should be the size of the robot?|20cm*20cm|
|                                       |
|4.How to control the robot?|wireless operation|Identify Constraints|
|5.What is the max. height upto which the robot can place the objects?|min. 10cm |
|6.How much weight it should lift?|20g-50g|
|                                     |
|7.How should the robot be - stationary or movable?|Stationary|Establish functions|
|8.what type of objects should the robot lift?|small to medium sized industrial objects|

***

Obtain the information through the basic survey and customer interaction and arrive at requirements.

| Observation and from lit.survey|Requirements|
|-------------------------------|------------|
|1.Use of robot |Picking the object from one place and placing it in another place|
|2.Size of the robot|25cm*25cm|
|3.Weight of the robot|2kg|
|4.Robot picks the object from|Conveyor belt|
|5.Robot places the object in|Respective bins|

***

### 1.1 Identify clients objectives
## Step 1: Prepare a list of design objectives
|Sl.No.|Objectives|
|------|----------|
|01|Robot must be user friendly|
|02|Robot must be operable in any kind of environment.|
|03|Robot must be able to handle the objects safely.|
|04|Robot should be easily operable and should have fast average time setup.|

***

### 1.2 Prioritize the identified design objectives
Priority among various objectives is set through a technique called Pair-wise Comparison Chart(PCC)

|Objectives|User friendly|Temperature Resistant|Safety|Score|
|----------|----------------------|----------------|------------------|-----|
|User friendly|*****|1|0|1|
|Temperature Resistant|0|*****|0|0|
|Safety|1|1|*****|2|

***

**Problem statement:**
### "Design a pick and place robot for cargo warehouse industrialists which should be easily operable,should have fast average time setup,and user friendly".

***

### 1.3 Identify Constraints
* Robot size must be 20cm*20cm.
* Its should lift 20g-50g weight.
* It can be operable by wireless system.

**Revised problem statement:**
### "Design a pick and place robot for cargo warehouse industrialists which should be easily operable,should have fast average time setup,should be user friendly.Robot must have a size of 20cm*20cm, capable of lifting 20-50g of weight and should be have wireless controlling system."

***

## 1.4 Establish functions
* It should place the objects safely and properly.
* It should move around easily to pick and place objects.
* it should lift standard sized industrial objects.

### Revised Problem Statement:"Design a pick and place robot for cargo warehouse industrialists which should be easily operable,should have fast average time setup,should be user friendly,should safely and properly place the objects.Robot must have a size of 20cm*20cm, capable of lifting 20-50g of weight, movable by wireless controlling system, it should move  easily to pick and place objects and it should also lift standard small to medium sized industrial objects".

## Morphological chart

|sl.no|function|mean1|mean2|mean3|
|-----|--------|-----|-----|-----|
|1    |start the robot|through remote|through buttons/switch|through auto timmer|
|2   |picking and placing the objects |through arm like structures|through  grippers|lifting stands hook stuctures|
|3   |controls|through remote control|through joystick|through digital control like(bluetooth)|
|4   |movement|motor     |      |       |

|Inputs|outputs|
|------|-------|
|1.power supply|1.robot ready to operate|
|2.Control commands|2.Robot works as directed|

Task associated with each function

|sl. no|Function 1|function 2|
|------|----------|----------|
|1.|Reading the given command|Reading the given command|
|2.|Moving to required area|Pick and placing objects as directed|

