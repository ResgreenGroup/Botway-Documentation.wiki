Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->[Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Buttons)

## Summary
Buttons are peripheral devices set up to interact with BotWay and its connected robots. Buttons can be configured to perform a variety of functions like adding a job, releasing a robot, or managing staging areas. Buttons are intended to be used by workers that need to interact with robots. [Click Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Pushbutton-Foot-Pedal) to visit the accessories page about RGGI's Pushbuttons.

The "Edit Buttons" button on the toolbar allows for Buttons to be configured to perform actions within BotWay. 

## Editing Through BotWay

![Buttons](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7c89c9f4-c3f0-4c0b-a348-314c86948216)

After logging in, click the "Edit" Button and then hit the "Buttons" button to display the edit dialog for buttons.

![ButtonsMenu](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/af4cf5f3-b92b-455e-9656-c7a5ded6f076)

Every button configured in the "Buttons" configurator must be given a button type, a device ID number, and a button number; RGGI pushbuttons and footpedals may contain multiple pedals or buttons on the actual device. This third number specifies which button or pedal on a device will trigger the specific action being created. These fields are visible at the top right of the button dialog and take the form of dropdown menus. A list of Buttons types that can currently be configured is listed below.

## Job Add

   A button with the type "Job Add" will add a job to a job queue in BotWay. The "Queue" dropdown specifies which job queue to add the job to when the button is pressed. It is limited to queues from the jobdata.xml file. "Type" specifies the inclusivity of a job between concurrent, consecutive, and exclusive. "Start Route" specifies what route to switch to when the job is accepted. <!--"Start Tag" is obsolete now that stations have been made a part of job queue creation; when a button adds a job to a queue, it will be distributed from any of the queue's stations, so specifying which one tag to start from is pointless. Will be changed now that start tag field is made obsolete by stations--> "End Route" and "End Tag" specify the combination of route and tag that will trigger a status change in the job from active to whatever the user sets in the "Status at End" field. "Start Status" allows the user to specify the state of a job when a robot accepts it. The robot will immediately begin jobs whose starting state have been set to "Active." When a robot accepts a job whose starting status has been set to "Staged," it will not immediately start the job; instead, the robot will wait to receive an external command that releases it. "Status at end" specifies what the job status will change to when the robot reaches the end tag while on the end route. The "Completor ID' and "Completor Number" fields are only used when a job has a status at end of "Staged" instead of "Completed." These fields specify the Device ID and button/pedal number on the device that will change the job status from "Staged" to "Completed." Stage time limit is used on Jobmonitor application to flag jobs that are in the "Staged" state for too long.

![JobAdd](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7a5e19ee-cf8c-444c-95ec-39cfc1c7dcd8)

## Job Complete

   Buttons of this type are used to complete staged jobs. When a job is added, its status at the end may be set to "Staged" instead of "Completed." These staged jobs require input from a "Job Complete" button to change their status to "Completed." The Device ID and button/pedal number must match the Completor ID and Completor number of an existing job. When a robot reaches an end tag while on an end route of a job that has a completor button, the job will not be completed until the completor button is pressed.

![JobComplete](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/9dd81122-ee49-401d-ba1c-f53cac8a984e)

## Robot Release
   
   Buttons with this type have the simple function of releasing a robot from an indefinite hold by sending it a "Go" command when the button is pressed. The button will only apply to the tag specified in the "Station Tag" field and this field must be filled in to save the button configuration. The button will release a held robot to the route specified in the "Release Route" field. If "Release Route" is left blank, then the button will send the robot on whatever route it was on when it arrived at the button's assigned station tag.<!--are intended for use in situations that do not utilize job queues. These buttons act as one instead; when pressed, this button will direct a robot waiting at the specified tag onto the specified route. Also, these buttons may be used to release robots that take jobs from a queue where the start status is set to "Staged." Change this to reflect how stations and queues affect target. Shouldn't this button apply to a queue instead of a single tag? And why does it have the option to change the route at all? The route is specified in the job already.-->

![JobRelease](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/28c1c892-0755-4ce7-b212-caa6025b1310)


## Job Queue Pause

   When a button is assigned this type, it will pause a job queue. The queue to be paused is specified in the creation of the button. Paused queues will not distribute any more jobs until resumed, but jobs in progress will still be completed and new jobs may still be added to the queue.

![JobPause](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/889c3ebe-73be-4f1c-a163-35ed92466a8a)


## Job Queue Resume

   A button of this type will resume a paused job queue when pressed. When created, a single queue must be specified. This button will send resume commands only to that queue.

![JobResume](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/bb4e65c7-50e8-4ded-bac4-64aba21403c1)

## Stop All Robots

   Buttons with this type will immediately send a "stop" command to every robot connected to BotWay. 

![JobStopAll](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/0c66cd36-c45c-4b68-afa2-ed23d720d566)

## Job Trigger

   When buttons are assigned this type, they become activation components for triggers. A trigger may have the state of a button as a token in its conditional statement.<!--WHy do we even have job trigger as a button type? cant botway get the pressed status of a button even when it is not this type? Give unpressed status to all button types?-->

![JobTrigger](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/941f2527-227e-4661-87ad-56e359a384d5)

## Job Status

   Exclusively used with the JobMonitor tablet extension of BotWay. See the [JobMonitor]() page for more details. <!--This application has a grid of buttons used to manage the state of a staging area. One of these needs to be created in BotWay for every tile in the JobMonitor and for every status change the user would like to be able to perform in that tile. RGGI only creates buttons that turn jobs from "staged" to "active" so they have one job status button per tile in their job monitor app. If the user would like to be able to change jobs to completed, queued or staged, then more buttons will need to be made per tile.-->

![JobStatus](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/22ffc2b6-e316-4de0-94a8-e43744396b13)


## Manually Adding (XML)
Bellow is a list of all the buttons types that can be located in the buttondata.xml file
```
<buttonList rev="1">
   <button>
      <id>VD000001.1</id>
      <type>JOB_ADD</type>
      <queue>Q1-Line</queue>
      <jobType>CONCURRENT</jobType>
      <jobStartTag>100</jobStartTag>
      <jobStartRoute>10</jobStartRoute>
      <jobEndRoute>30</jobEndRoute>
      <jobEndTag>201</jobEndTag>
      <startJobStatus>ACTIVE</startJobStatus>
      <jobStatusAtEndTag>COMPLETED</jobStatusAtEndTag>
      <jobCompletorId/>
      <stationTimeLimit>10</stationTimeLimit>
   </button>
   <button>
      <id>VD000001.2</id>
      <type>JOB_COMPLETE</type>
   </button>
   <button>
      <id>VD000001.3</id>
      <type>RELEASE</type>
      <tagId>A10</tagId>
      <releaseRoute>20</releaseRoute>
   </button>
   <button>
      <id>VD000001.4</id>
      <type>PAUSE_JOBS</type>
      <queue>Q1-Line</queue>
   </button>
   <button>
      <id>VD000001.5</id>
      <type>RESUME_JOBS</type>
      <queue>Q1-Line</queue>
   </button>
   <button>
      <id>VD000001.6</id>
      <type>TRIGGER</type>
   </button>
   <button>
      <id>VD000001.7</id>
      <type>STOP_ALL</type>
   </button>
   <button>
      <id>VD000001.8</id>
      <type>JOB_STATUS</type>
      <newJobStatus>STAGED</newJobStatus>
      <goAfterJobStatus>true</goAfterJobStatus>
   </button>
</buttonList>


```