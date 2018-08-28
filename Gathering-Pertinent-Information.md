# **Gathering Pertinent Information**

***
In today's world where nothing can be imagined without automation,robots are playing a significant role in making our lives easier.Now considering the topic assigned - Pick and place robots have become common,& rather very important in today's manufacturing environment.These robots are very useful as they quickly and efficiently pick and place the required objects without any delay.

**What are pick and place robots used for?**<br>
Pick and place robots are used for a wide variety of purposes depending on the product being handled and the manufacturer's need.<br>
There are four main purpose that pick and place are used for -<br>
1.**Assembly**: Pick and place robots during assembly process, pick an incoming object from a machine(like conveyor belt)  
                and then place this onto another work piece or in the place required.<br/>
2.**Packaging**:Similar to assembly process, a pick and place robot grabs the product and rather than placing it in the 
                storage area places it in a packaging container.<br>
3.**Picking**:Pick and place robots equipped with advanced vision systems can grab the required object,sometimes even when 
              parts and randomly mixed and place it in required area.<br>
4.**Inspection**:Vision systems can monitor and detect defective products, and then the pick and place robot can remove 
                 the defective product.<br>
While pick and place robots are used in number of different ways,the four types of applications listed above are some of the most common in today's manufacturing facilities.[1]<br><br>
![Image of pick and place robot](https://www.coolthings.com/wp-content/uploads/2017/04/righthand-robotics-rightpick-robot-arm-1.jpg)<br>
Fig.1 A pick and place robot[2]<br>
<br>

Robotic pick and place automation speeds up the process of picking parts up and placing them in new locations, increasing production rates.

With many end-of-arm-tooling options available, pick and place robots can be customized to fit specific production requirements.  Moving large, small, heavy, or hard-to-handle products can be an easy task to automate in the factory line.

Consistency is also a benefit of using a pick and place system.  The robots can be easily programmed and tooled to provide multiple applications if required.

An increase in output with a pick and place robot system offer long-term savings to companies. With the advancements in technology and affordability of robots, more pick and place robotic cells are being installed for automation applications.[3]<br>
![existing solutions](https://www.engineersgarage.com/sites/default/files/imagecache/Original/wysiwyg_imageupload/28714/O.png)<br>
Fig.2[4]<br>
Video explaining uses of pick and place robot - (https://www.youtube.com/watch?time_continue=148&v=IfojHo9cVOk)]<br>
<br>
[5]_**An Arduino project**_ - <br>
Pick N Place robot is a basic level robot for beginners and leaders to learn all about the laws & concepts of Physics, Electronics & Mechanics hence it helps one to inherit this knowledge as one is implementing it. It helps you to get a feel of what robotics is all about.<br>
<br>
![model prepared](https://cdn.instructables.com/FSH/TRZR/INUV6HNJ/FSHTRZRINUV6HNJ.LARGE.jpg)<br>
Fig.3[6]
* Features:<br>

1. Arduino programming<br>
2. Bluetooth Application based Android smartphone control<br>
3. Wheel with track belt drive<br>
4. Pick and place operation by gripper<br>
5. Easy circuit implementation<br>
<br>
* Step 2:Components required<br>
* Robotic arm kit(which includes 4 geared motors, 4 wheels with track belts and arm gripper)<br>
* Arduino Uno R3 board (or any other arduino board)<br>
* HC05 or HC06 Bluetooth module<br>
* 2 X L293D motor driver IC<br>
* 12V Battery and <br>
* Android Smartphone or Tablet<br>
* Android App and Arduino code<br>
<br>

**Step3:Strucuture and Working**<br>
<br>
**About Robot body** - <br> The Robotic arm kit is made of two section. The bottom driving unit takes the robot to left, right, forward and backward motion. The top gripper unit is to pick and place any object. The driving unit has two motors and also the gripper unit has two motors. The Robot is strong enough to handle a task like bomb diffusing, transporting, rescue operation etc.<br>
<br>
**How It Works**:<br> The robot is connected to the smartphone via bluetooth and takes command from that. Each time when we touch the button on the screen of the phone, robot activates in action.<br>
<br>
![working](https://cdn.instructables.com/FL3/5IZG/INXGQ3N3/FL35IZGINXGQ3N3.LARGE.jpg)<br>
Fig.4[7]
**4.About Circuit Used:**<br>
<br>
The arduino board receives the command from the bluetooth module and provides the digital signal to the motor driver IC L293D. Motor driver IC takes signal from the arduino pins and drive the motors by using 12V battery power. Two motors are for grippers and the other two motors are for tracking wheel drivers.<br>
![Circuit diagram](https://cdn.instructables.com/FJ8/67CS/INW1AO9X/FJ867CSINW1AO9X.LARGE.jpg)<br>
Fig.5[8]
<br>
A video of the final model - (https://youtu.be/PA6PXERAPHs)<br>
<br>

**Table1 Information collected from various sources<br>**

|Sl.No|Components used|Mechanism|Links|
|-----|---------------|---------|-----|
|1|microcontoller|controlling application|
|2|DC Motor|converts electrical to mechanical energy|
|3|Arduino uno R3 board|linking various electrical and mechanical system|
|4|Bluetooth Module|wireless control|
|5|Motor Driver|
|6|Track belts|mobility|
|7|wheels|For mobility|
|8|Arm Gripper|
|9|plastic base and structure|
|10|Actuators like servo and stepper motors|
|11|Controllers|controls the various parts based on sensor feedback| 
<br>
<br>
An image of simple mechanism of a Pick and Place robot:-[9]<br>

(https://www.elprocus.com/wp-content/uploads/2013/09/A-Simple-Pick-and-Place-Robot.jpg) <br>

### **References**
***
[1].Robotics online marketing team,(03/13/2018),Pick and Place Robots: What Are They Used For and How Do They Benefit Manufacturers?,https://www.robotics.org/blog-article.cfm/Pick-and-Place-Robots-What-Are-They-Used-For-and-How-Do-They-Benefit-Manufacturers/88<br>
[2].image-https://www.coolthings.com/wp-content/uploads/2017/04/righthand-robotics-rightpick-robot-arm-1.jpg,<br>website-https://www.coolthings.com/righthand-robotics-rightpick-pick-and-place-robot/<br>
[3].https://www.robots.com/applications/pick-and-place<br>
[4].https://www.engineersgarage.com/sites/default/files/imagecache/Original/wysiwyg_imageupload/28714/O.png<br>
[5].sameerg,ARDUINO "PICK N PLACE" ANDROID ROBOT,https://www.instructables.com/id/Arduino-Pick-N-Place-Android-Robot/<br>
[6].https://cdn.instructables.com/FSH/TRZR/INUV6HNJ/FSHTRZRINUV6HNJ.LARGE.jpg<br>
[7].https://cdn.instructables.com/FL3/5IZG/INXGQ3N3/FL35IZGINXGQ3N3.LARGE.jpg<br>
[8].https://cdn.instructables.com/FJ8/67CS/INW1AO9X/FJ867CSINW1AO9X.LARGE.jpg<br>
[9].https://www.elprocus.com/wp-content/uploads/2013/09/A-Simple-Pick-and-Place-Robot.jpg<br>
