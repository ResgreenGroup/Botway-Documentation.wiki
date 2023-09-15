Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles)
## Summary
Every client ([Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) or Device) connected to BotWay will have a Tile on the left side of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard). Tiles show basic status about the client at a glance. Tiles for Robots show the Robot ID number, current [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) number, current [Route](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) number, battery status, and the current state of the [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots). The user can switch between displaying vehicle tiles or device tiles in this column by clicking on the "vehicle" tab or the "devices" tab at the top of the tiles column.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/00a25e95-e390-4330-ad44-7b1c1bd1af39">
      <br/><figcaption>Image: Robot Tiles.</figcaption>
   </figure>
<br/>
<br/>

***
## Popout Menu
If logged in, the user may right-click to open a menu for the selected Robot with the following operations:

"Go"           - Sends the Robot a "go" command.

"Stop"         - Sends the Robot an immediate "Stop" command. "Stop" commands have the highest priority of any that the robot receives.

"Set Route"    - Sets the robot's Route.

"Take Offline" - Takes the Robot offline. _Note: the Robot will come back online if any message is received for the Robot_

"Show Logs"    - Shows the Robot's Job Data, Cycle information, and Status logs. 

"Rename"       - Renames the Robot.

"Remove"       - Removes the Robot Tile from the list. _Note: the Robot will reappear if the Robot reconnects_

![RobotTilePopout](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/8fe75cdb-55b1-4932-9357-7130a32adb48)

The "Show Logs" button will open a window that contains information about the robot. It includes 2 tabs; one that displays general information, time metrics, job data, and cycle data, and another tab that displays the status log. Both tabs are shown below.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/dff77eb2-b6af-4a86-bcbe-7b5fdee79789">
      <br/><figcaption>Image: Info tab in robot logs.</figcaption>
   </figure>
<br/>
<br/>

The [Status Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Log) shows the history of the selected robot in the form of status messages. These messages are sent on every tag read, error notification, power-on, and status change. The status log is opened from the robot tiles when logged in as Admin. The number of lines to show in the Status Log can be changed in the [Settings Menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings).

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/66df5b67-1da6-4e8a-9654-d138f337d73c">
      <br/><figcaption>Image: Status Log tab in robot logs..</figcaption>
   </figure>
<br/>
<br/>

* Status Report Table
    * ID
        * Is a count of the Status Report messages since BotWay got it's first connection from the Robot after BotWay starts.
    * Time
        * The time the Status Report was received in the format MMDDYYYY-THH:MM:SS
    * Vehicle
        * The Robot display name for the Robot that sent the Status Report.
    * Job
        * The job number associated with the actions the robot performed
    * Route
        * The current [Route](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) number the Robot at the time Status Report was received.
    * Tag
        * The current [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) number the Robot at the time Status Report was received.
    * Battery
        * The current Voltage of the Robot at the time Status Report was received.
    * Status
        * Represents the current [Operational State]() of the Robot at the time Status Report was received.
    * Error
        * Lists any error associated with the status report. 
