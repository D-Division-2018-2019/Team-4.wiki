## Clustering :-
![screenshot 23](https://user-images.githubusercontent.com/42519447/46068892-daceab80-c197-11e8-86dd-0de5fbf06be3.png)



# Subsystems Involved
1. Power Unit
2. Sensing Unit
3. Pick and Place unit

## Interactions between Subsystems
**1) Power Unit**

|Power Unit|Interactions|Sensing Unit|Pick and Place Unit|
|----------|------------|------------|-------------------|
||Material|No|No|
||Energy|Yes|Yes|
||Data|No|No|
||Spatial Arrangement|No|Yes|

**Justifications:** <br>
Power Unit & Sensing Unit (Energy) : There is flow of power to the sensing unit for functioning.<br>
Power Unit & Pick & Place Unit (Energy) : There is flow of power supply to the components of pick and place system for starting picking and placing objects.<br>
Power Unit & Pick & Place unit (Spatial) : There is movement of the parts to pick and place the objects from conveyor belt to respective bins.<br>
<br>
**2)Sensing Unit**

|Sensing Unit|Interactions|Power Unit|Pick & Place Unit|
|------------|------------|----------|-----------------|
||Material|No|Yes|
||Energy|Yes|No|
||Data|No|Yes|
||Spatial arrangement|No|No|

**Justifications:** <br>
Sensing Unit and Power Unit (material) :As the sensor senses the object the system picks and places it in the required bins.<br>
Sensing Unit and Power Unit (Energy) : Power is supplied to sensing unit for its working.<br>
Sensing Unit and Pick & Place Unit (Data) : Proper data input is provided from sensor to Pick and place unit and it is actuated appropriately.<br>
<br>
**3)Pick & Place Unit**

|Pick & Place Unit|Interactions|Power Unit|Sensing Unit|
|-----------------|------------|----------|------------|
||Material|No|Yes|
||Energy|Yes|Yes|
||Data|No|Yes|
||Spatial arrangement|No|No|

**Justifiactions :** <br>
Pick and place unit & Sensing Unit (Material) : As the sensor senses the object the pick and place unit picks it from the conveyor belt and places it in the respective bins.<br>
Pick and place unit & Power Unit (Energy) : As the pick & place system begins to start it acquires power requirement from power supply unit.<br>
Pick and place unit & Sensing Unit (Energy) :Power supply is needed for both Pick and place unit & Sensing Unit to operate.<br>
Pick and place unit & Sensing Unit (Data) : Data to pick and place is sent from sensing unit to pick and place system .<br>
