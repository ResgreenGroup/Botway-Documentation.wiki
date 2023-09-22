Current Location [Home]() -> [Getting Started 2]()

## Summary

This section details some of the more advanced configuration options the user can modify in BotWay like the Job queue and peripheral devices, as well as setting up a virtual robot.

### 1. Setting up a Virtual Robot.

Virtual AGVs can be run on the same computer as BotWay or they can be run on different computers. Open the virtualAGV.properties file in a text editor like Notepad ++. When the virtual AGV is to be run on the same machine as BotWay, ensure that the <dataPath> line points to the data folder within the BotWay folder. The data folder is assumed to be the working folder fore most projects. If the user makes subfolders within the data folder, this line will need to change in order to access the correct BotWay data. Furthermore, ensure that the "host" line contains the IP address 127.0.0.1. This IP address will reference the machine that it is running on.

For the case where the virtual AGV is to be run on a different machine than what is running BotWay, the stipulations for the data path are the same, but the IP address will need to match that of the computer running BotWay. This can be acquired through several different methods like typing **ipconfig** into the command window. An example of virtualAGV.properties is shown below. The data path is on line 3 and the MQTT information begins on line 9.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/3d7695b0-29da-4a79-91b7-f9ff7826cb18">
      <br/><figcaption>Image: virtualAGV.properties example.</figcaption>
   </figure>
<br/>
<br/>

Next, double click the virtualAGV.jar file in the BotWay main folder. This opens a window that allows for modification of the virtual AGV. Name the robot in the "Serial #" box and specify the type of robot in the "model" box, then click the "Connect" button. The ability to name the robot and specify the type is disabled while the virtual AGV is connected. Shown below is an example of the virtualAGV.jar dialogue window. This shows a virtual robot that has not been connected yet. This is shown by the information banner on the bottom of the dialogue window saying "Disconnected in the bottom left, and the ability to rename the robot still being enabled. The robot will be on route 10, tag 100 by default. Change the route and tag information in the virtualAGV window to an existing route-tag combination in the route editor.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/607b1dee-7136-4417-aabe-3af8558df75c">
      <br/><figcaption>Image: Image: VirtualAGV.jar example.</figcaption>
   </figure>
<br/>
<br/>

Now, click the "Connect" button on the bottom of the window. This will connect the robot to BotWay and the virtual robot will immediately begin following the route commands of the route that it was assigned to. Furthermore, the robot will appear as a robot tile on the left side of the BotWay dashboard. When signed in as Admin, the user can right click any robot tile in the tiles section to open a popup menu. This menu contains several fundamental commands and properties that describe the robot; the user can command the robot to go, command the robot to stop, change the robot's route, take the robot "offline," show the robot's information log, rename the robot, or remove the robot from the tiles list. An example of this menu is shown below. The "Go" and "Change Route" options will be disabled when the user is in edit mode. The "Take Offline" option is to be used when a robot is unable to travel and needs to be ignored but still needs to be powered on. In offline mode this vehicle will not be considered for any traffic decisions. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/822db58c-0f7c-4dcc-85a7-aa8356afb0ef">
      <br/><figcaption>Image: Virtual AGV tile in BotWay.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/b5e34e6f-75fe-4c22-ac77-7b22e46dae72">
      <br/><figcaption>Image: Robot Popup menu.</figcaption>
   </figure>

***
### 2. Traffic Stops

Traffic stops are tags that are given special status. These are created to manage areas where multiple robots travel over the same stretch of tape. First, sign in as Admin and enter edit mode. Tags that are turned into traffic stops are essentially turned into stop signs. Robots that arrive at traffic stops will be halted by BotWay to allow other robots with higher priority to proceed first. First double click on the tag to be made into a traffic stop; the tag label will be highlighted in red. Then, double click on any tags that will have right-of-way over the traffic stop; these tag labels will be highlighted in blue. Any tag highlighted in blue will not have their robots stopped. When a robot reaches the traffic stop highlighted in red, it will be stopped until there are no robots at any of the tags highlighted in blue. Once all applicable tags are given right of way and highlighted in blue, double click on the red traffic stop to exit traffic mode, then click the "Save" button in the map display toolbar. The following images show the process of creating a traffic stop. Visit the [Traffic Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic) for more detailed descriptions of traffic stops, their creation, and their use. The traffic stop has its tag ID highlighted in red. Any tags highlighted in blue will be given right of way over the traffic stop. Robots at the red traffic stop will be halted until there are no robots at any of the blue tags. When the user exits out of traffic stop creation and saves the changes in edit mode, the traffic status display on the bottom right of the BotWay display will update with the newly created traffic stop and all of its dependent tags.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/00d1b039-a1c8-4d9a-999c-0976411d1e2c">
      <br/><figcaption>Image: Entering Traffic mode by initializing a traffic stop.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/ded6e617-c79b-47f5-a92e-04bb10cd6e91">
      <br/><figcaption>Image: Designating tags.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/37af7bf1-7fe3-403c-b522-700a37f64a6e">
      <br/><figcaption>Image: Exiting traffic mode.</figcaption>
   </figure>
<br/>
<br/>

***
### 3. Adding job queue

Job queues are important methods of distributing tasks to robots automatically. To set up a job queue, open the jobData.xml file in a text editor like Notepad++. The job Data.xml file will look like the following image. The next image shows an example of jobData.xml that has had a job queue created for reference.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/705209c3-a389-4df0-a943-43f89ecc47a8">
      <br/><figcaption>Image: Brand new jobData.xml example. </figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/47d6228b-b5e6-430e-98f4-65000ed565c7">
      <br/><figcaption>Image: JobData.xml with a queue created. </figcaption>
   </figure>
<br/>
<br/>

Initialize a job queue by making a new section underneath the jobList declaration on line 8. On the new line, initialize one or more  "<queues>" like on line 9 in the second image. Follow the format shown in the second image to create queues and stations in jobData.xml. The termination statement is on line 97 in the example image. Each queue needs to be terminated. Furthermore, each queue needs a name; the one in the example image is simply named "A." Each queue can have one or more stations. Stations are tags that are authorized to distribute jobs from the queue they were created under. A station is composed of a tag and a route and example stations can be seen on lines 10 and 11 in the example image. The tag denotes the actual location where jobs can be dispensed while the route assigned to a station is called the return route. When a robot accepts a job from a queue, carries out the job, and BotWay changes the status of the job to "Complete," then BotWay will switch the route of the robot that took the job to the return route of that station it was taken from. In the example, if a robot takes a job from tag Q1 and completes that job, BotWay will then send it on route S1P.

The information in lines 3-7 can be changed from the Job Queue section of the "Settings" window. The jobs in lines 12-83 represent jobs added to the queue. Users are not to touch data from the individual jobs: it will end up causing problems in BotWay. Cycle Definitions in lines 99-106 can be modified from the "Cycles" window, accessed from the "Cycles" button while in Edit mode. Visit the [Job Queue Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue) for more information on creating and using the job queue and visiting the [Cycles Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles) for more information on setting up cycles.

Save jobData.xml and close BotWay if it is open. When BotWay is reopened, it should look like the following image.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/d1a991d3-a194-4b31-a5f2-2414e3fc7f81">
      <br/><figcaption>Image: Job Queue created and initialized.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/47d6228b-b5e6-430e-98f4-65000ed565c7">
      <br/><figcaption>Image: JobData.xml with a queue created. </figcaption>
   </figure>
<br/>
<br/>

***
### 4. Adding a Button

Buttons are accessories to BotWay. They can be [Purchased from ResGreenGroup Here](https://resgreengroup.com/wireless-automation-devices/). Buttons can be configured to interact with BotWay and activate specific functions. Visit the [Accessories Wireless connection instructions](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Wireless-Connection-Instructions) page for instructions on connecting buttons to BotWay. 

BotWay also has a virtual button that can be connected and run just like a virtual robot. Open the VirtualDevice.properties file in a text editor like Notepad++. Input the correct IP address of the machine running BotWay. 127.0.0.1 can be used if the virtual device is on the same machine as BotWay, or input the IP address of the computer running BotWay otherwise. The port should be left to 1883 as the MQTT default port. If the user has changed the MQTT port, then the port should be whatever it was changed to. Save the file and open virtualDevice.jar. Set the name of the device in the "Serial #" box, the click the "connect" button. Shown below are examples of virtualDevice.properties and virtualDevice.jar.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/b19ba16c-35cd-4f4d-af40-c15d703818c5">
      <br/><figcaption>Image: VirtualDevice.properties example.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/2481b9cc-daf9-46fb-b4fe-9f1e963c9d90">
      <br/><figcaption>Image: VirtualDevice.jar example.</figcaption>
   </figure>
<br/>
<br/>

Log in as Admin and click the "Edit" button in the map display toolbar, then click the "Buttons" option. This opens the button dialogue window. Shown below is an example of the buttons dialogue window. The buttons in the button dialogue window can be configured to have one of many different types. The most common types will be the "Job Add" and "Job Release" buttons. For a full description of different button types, visit the [Buttons Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Buttons). A button must be connected to BotWay to be visible in the button creation dialogue window. click the "Add" button on the top of the dialogue window to create a new button in BotWay. The button creation process will highlight the next field to complete in yellow. Shown below is a sequence of panels showing the progression of button creation. First, select the type of button to create, the device ID, and the button number to assign the new button command to. The next step of the button creation process depends on the button type chosen. Some just require a tag or a route. The Job Add button command requires many parameters to create a job. Visit the buttons page for specific instructions. Once all the fields are filled, click the "Save" button in the toolbar of the dialogue window, then click the "Done" button in the bottom right of the dialogue window. Finally, save changes by clicking the "Save" button in the map display toolbar to exit edit mode. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/4eadd75d-c84d-415f-be77-7115da126fd2">
      <br/><figcaption>Image: Buttons dialogue window.</figcaption>
   </figure>
<br/>
<br/>

Image: Button creation process. When the "Add" button is clicked, the "Button Type" field will be highlighted in yellow. When the type field is filled in, the device name will be highlighted, then the button number, then the button-type-specific information. This example shows a "Job Add" button type.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/8864efd7-fa0e-4465-a613-4dbb7d116f4f">
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/ce4f2924-d835-41af-a4fb-c699cadcb4c5">
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/5508e6e0-4577-4499-9a12-c927c1323d47">
   </figure>