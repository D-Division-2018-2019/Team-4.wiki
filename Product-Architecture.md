





# Subsystems Involved
1. Power Unit
2. Sensing Unit
3. Pick and Place unit

## Interactions between Subsystems
1) Power Unit <br>

|Power Unit|Interactions|Sensing Unit|Pick and Place Unit|
|----------|------------|------------|-------------------|
||Material|No|No|
||Energy|Yes|Yes|
||Data|No|No|
||Spatial Arrangement|No|Yes|

**Justifications**
Power Unit & Sensing Unit (Energy) : There is flow of power to the sensing unit for functioning.
Power Unit & Pick & Place Unit (Energy) : There is flow of power supply to the components of pick and place system for starting picking and placing objects.
Power Unit & Pick & Place unit (Spatial) : There is movement of the parts to pick and place the objects from conveyor belt to respective bins.<br>
2)Sensing Unit
|Sensing Unit|Interactions|Power Unit|Pick & Place Unit|
||Material|No|Yes|
||Energy|Yes|No|
||Data|No|Yes|
||Spatial arrangement|No|No|

**Justifications**
Sensing Unit and Power Unit (material) :As the sensor senses the object the system picks and places it in the required bins.
Sensing Unit and Power Unit (Energy) : Power is supplied to sensing unit for its working.
Sensing Unit and Pick & Place Unit (Data) : Proper data input is provided from sensor to Pick and place unit and it is actuated appropriately.<br>
3)Pick & Place Unit
|Pick & Place Unit|Interactions|Power Unit|Sensing Unit|
||Material|No|Yes|
||Energy|Yes|Yes|
||Data|No|Yes|
||Spatial arrangement|No|No|

**Justifiactions**
Pick and place unit & Sensing Unit (Material) : As the sensor senses the object the pick and place unit picks it from the conveyor belt and places it in the respective bins.
Pick and place unit & Power Unit (Energy) : As the pick & place system begins to start it acquires power requirement from power supply unit.
Pick and place unit & Sensing Unit (Energy) :Power supply is needed for both Pick and place unit & Sensing Unit to operate.
Pick and place unit & Sensing Unit (Data) : Data to pick and place is sent from sensing unit to pick and place system .
