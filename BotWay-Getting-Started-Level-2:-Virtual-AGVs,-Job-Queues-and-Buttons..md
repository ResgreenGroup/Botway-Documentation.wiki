Current Location [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki) -> [Getting Started 2]()

## Summary

This section details some of the more advanced configuration options the user can modify in BotWay like the Job queue and peripheral devices, as well as setting up a virtual robot.

### 1. Traffic Stops

Tags can be turned into traffic stops. Making a tag into a traffic stop will allow BotWay to direct multiple mobile robots and reduce gridlock. When a robot arrives at a traffic stop, its command must contain the "stop" value; for Freds, this is "maneuver":"1" and for BigBuddies, this is "act":"H". If the robot command does not contain the segment that directs it to stop, the robot will not obey traffic. Traffic stops are created with a list of tags called a locklist. This list contains every tag that has priority over the traffic stop. When a mobile robot is stopped at a traffic stop, it reports its position to BotWay and BotWay checks the occupancy status of every tag in the locklist. Botway only sends a go if none of the locklist tags are occupied. Traffic stops are normally used when a mobile robot enters an assembly station or is on a tributary to the main track.

Sign in as admin, click the edit button in the map display toolbar, then click the "Show All" checkbox in the traffic status section of the dashboard. This enables traffic editing and shows all traffic stops and their dependent tags. This should be empty for a new instance of BotWay. 

Click anywhere in the traffic status table, then click the "Add" button to open the traffic stop creation dialogue window. Fill in the "Tag" field with the name of the traffic stop and fill in the "Locklist" field with the IDs of the tags that will have priority over this traffic stop; these tags are referred to as dependent tags. The dialogue window will only recognize tags that are currently in the tag map. If a tag is not present on the map and its ID is entered to the dialogue window, then BotWay will disable saving and display the message "This tag does not exist."

Click "Update," then click "Save" in the toolbar to finalize changes. Click on a row in the traffic status table to highlight the traffic stop and all of its dependent tags in the map display. When a row in the traffic status table is selected, the "Edit" and "Remove" buttons become clickable. The "Edit" button opens the same dialogue window, but it is prefilled with whatever existing traffic stop was selected. The "Remove" button can be used to revert a traffic stop to a normal tag. NOTE: change the command associated with a reverted traffic stop to no longer hold the robot, as now it will never receive a "Go" if the robot stops there.

BotWay checks traffic several times a second. The traffic status table will show highlights over a traffic stop and its dependent tags based on occupancy status. If a mobile robot is at a traffic stop and no dependent tags are occupied, then the traffic stop cell will be highlighted in green. If a dependent tag is occupied, the dependent tag cell will be highlighted in green, and the traffic stop cell will be highlighted in red.
   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/29ddc393-5ab5-48c8-a2f1-9e536e3071b4">
      <br/><figcaption>Image: Entering Traffic mode by initializing a traffic stop.</figcaption>
   </figure>
<br/>
<br/>


   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/e7ef5497-7bbe-44c3-9476-c231d436db50">
      <br/><figcaption>Image: Add Traffic stop dialogue window</figcaption>
   </figure>
<br/>
<br/>


   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/cd50e75d-8bdb-4a4a-bf70-d97c82fee67e">
      <br/><figcaption>Image: Existing traffic stop selected. </figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/ec7babf2-32d2-401e-8914-7c4601b1b475">
      <br/><figcaption>Image: Editing existing traffic stop. </figcaption>
   </figure>
<br/>
<br/>


***

### 2. Adding a Job queue

Job queues are important methods of distributing tasks to robots automatically. 

To set up a job queue, sign in as admin and click the "Edit" button, then the "Options" button, then the "Queues" button from the dropdown menu. This opens the "Queues Configuration" dialogue window. Add a queue by clicking the "Add" button in the top half of the window, then filling in the queue name and the queue list type. The list type determines how jobs are handed out for that queue: List-type hands out jobs in sequential order based on a list of created stations, Random-type hands out jobs to random stations, and RR-type orders each station by priority, with each station moving to the bottom of the priority list when the robot at it takes a job. Once the fields in the top half of the window are filled in, click "Save." The queue will appear in the top of the right sidebar in BotWay.

Once the queue is created, it will appear in the list in the top half of the queue creation window. Click on the queue, then click "Add" in the bottom half of the window to add a station to the selected queue. Fill in the tag name and return route for the station. The return route is the route that robots must be on in order to complete a job from this queue. Click "Save" in the bottom half of the window to save the station to the selected queue. To change the order of the stations for a queue, click on a station and then click the "Priority" button. This will switch the position of the selected station and the station above it; this is important for the list type queue. When list queues need to hand out a job, BotWay will check this list and go from top to bottom, handing out the job to the first available robot. Finally, close the dialogue window and click the "Save" button in the toolbar. 

Job Queues have several buttons in their toolbars. The "add" button allows direct addition of defined jobs to the queue. The job must be defined in the "Job Defs" section in order to do this. Job Defs are defined in the next section. The remove button allows removal of one or more jobs from the queue; click and drag to select multiple jobs, then click the "remove" button. The status button allows manual assignmnet of job status. Select a job, then click the status button. The status can be changed to "Queues," "Staged," "Active," "Completed." The number for completed jobs kept in the queue can be changed in BotWay's settings menu. By default, this value is 0. The "Set Priority" button is used to move a job to the top of the queue manually. Click a job, then click the "set Priority" button to move the job to the front of the queue: it will be taken next.

BotWay will place jobs into job queues and distribute them to mobile robots that have a "stop" or "charge" action at one of the queue's stations. Jobs can be customized in the "job defs" dialogue window which will be described in the next section.
<br/>
   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/f2a90aa7-67a4-4f90-81d1-560c75117b56">
      <br/><figcaption>Image: Queues creation dialogue window. </figcaption>
   </figure>
<br/>
<br/>


***
### 3. Making a job definition

In BotWay versions 2.7.0 or later, Job definitions were given their own configuration window. Log in as admin, click the "options" button, then the "Job Defs" item in the dropdown menu. The job creation dialogue window will appear. To create a job, fill out all of the information and click "save" in the tool bar of the dialogue window. 

 - Queue: specifies the queue that this job will appear in when an instance of it is created.
 - Priority: optional property. This allows jobs with higher priorities to be distributed first if jobs with different relative priorities are present in a queue at the same time
 - Type: determines how many instances of this job definition can be running or queued at the same time. Consecutive jobs can have unlimited queued jobs, but only one set to active at a time. Concurrent jobs can have unlimited jobs queued and unlimited jobs active at the same time. Exclusive jobs can only have one job queued and one job active at a time.
 - Start route and tag: Start tag is an obsolete term that has been replaced by stations. Start route is the route that robots will switch to when they receive an instance of this job
 - End route and tag: When a robot that has taken an instance of this job reports the combination of end route and end tag, the job switches from active to its "status at end" which is described later
 - Start status: Can be either staged or active. Staged jobs are jobs that have been assigned to a robot, but that are not yet active and require a release command from a BotWay button. If this is set to "active," the robot that received the job instance will depart immediately on the start route.
 - Status at end: Can be either staged or completed. When a robot reaches the end tag for this job while on the end route for this job, the job status will change to whatever this property is set to. If this property is set to "Staged," the job will require a button press to complete them. If this is set to "Completed," it will not. Completed jobs do not count towards the number of queued or active jobs for purposes of type restrictions.
 - Completor ID and number: The device ID and button number that will complete a staged job. Must be defined in the BotWay Buttons interface which is described in the next section.
 - Staged time limit: Number of seconds that a job can be staged before being considered late. Staged jobs appear yellow and late jobs appear red on the RGRobotix jobMonitor tablet application 

Job instances can be added to queues directly by using the add button in the queue toolbar. up to 98 jobs can be added at a time in this way. Alternatively, a job creation button can be defined in BotWay's buttons dialogue window. When this button is pressed, a job will be added to the queue in BotWay.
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

### 3. Setting up a Virtual Robot.

Virtual robots are a feature of BotWay used to check traffic and routing.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/3d7695b0-29da-4a79-91b7-f9ff7826cb18">
      <br/><figcaption>Image: virtualAGV.properties example.</figcaption>
   </figure>
<br/>
<br/>


   <figure>
      <img src="https://github.com/user-attachments/assets/d4d220c9-50b4-49ac-9396-dd1a5659322b">
      <br/><figcaption>Image: Image: VirtualAGV.jar example.</figcaption>
   </figure>
<br/>
<br/>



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