Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Accessories](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories)->[Edit Buttons Menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Edit-Buttons-Menu)

## Summary
The "Edit Buttons" button on the toolbar allows for Buttons to be configured to preform actions within BotWay

## Editing Through BotWay

![Buttons](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7c89c9f4-c3f0-4c0b-a348-314c86948216)

After logging in, click the "Edit" Button and then hit the Buttons button to display the edit menu for buttons.

![ButtonsMenu](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/af4cf5f3-b92b-455e-9656-c7a5ded6f076)

* Within the editor, When creating a button one must choose a type, ButtonId and Number. This is true across all button types.

* Many types of buttons may be created and each of which will have its own unique function and list of parameters it requires.


A list of Buttons you can currently make is as follows:

## Job Add

   The First combo box called "Queue" Holds a list of all the job queues in the jobdata.xml file. Type signifies which job type you would like it to run.
Start Route, Start Tag, End Route and End Tag all tell the robot which job they would like the job to pick up from and where to end the job at. Start Status is the what status gets assigned to the robot when it is tied to the job. Status at end sets the jobs status when the robot who has this job gets to the selected End Route and End Tag. Completor Id and Completor number ties the job to a button that completes the job. Stage time limit is used for Jobmonitor.

![JobAdd](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7a5e19ee-cf8c-444c-95ec-39cfc1c7dcd8)

## Job Complete

   Completes the job

![JobComplete](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/9dd81122-ee49-401d-ba1c-f53cac8a984e)

## Job Pause

   Pauses the Job

![JobPause](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/889c3ebe-73be-4f1c-a163-35ed92466a8a)

## Job Release
   
   Releases the job. This can also change the route.

![JobRelease](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/28c1c892-0755-4ce7-b212-caa6025b1310)

## Job Resume

   Resumes the Queue to allow it to hand out jobs

![JobResume](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/bb4e65c7-50e8-4ded-bac4-64aba21403c1)

## Job Stop All

   Stops all Jobs from being handed out in a queue.

![JobStopAll](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/0c66cd36-c45c-4b68-afa2-ed23d720d566)

## Job Trigger

   Ties a button to a Trigger. Still requires Trigger in the Edit menu to be set up.

![JobTrigger](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/941f2527-227e-4661-87ad-56e359a384d5)

## Job Status

   Changes the Status of the job when the button is hit.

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