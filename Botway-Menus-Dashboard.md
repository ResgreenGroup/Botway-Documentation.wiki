Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)
## Summary
The Dashboard contains the Map, Status Logs, Job Queue, Traffic Status and more. Most users will use the Dashboard for everything they need to do in Botway. 

Image:
![main](https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/8c48f145-9070-4a11-b4d6-0432bc026372)

***

<!--### <a name="StatusBar" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar">Status Bar</a>
The Status Bar only shows the following information in BotWay versions earlier than 2.5.0. Any version of BotWay that is 2.5.0 or later will show a blank status bar. The [Status Bar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar) resides at the top of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) display. It shows the following information for the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) in [Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#RobotTiles):
* [Command Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar#CommandButtons)
    * There are 4 [Command Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar#CommandButtons) that act as shortcuts to send Go, Stop, New Routes to a [Robot](#) or to take a [Robot](#) offline. In version 2.5.0 or later, these commands are moved to a menu that is accessed by right-clicking the robot's tile in the tiles section of the dashboard. 

![RobotTilePopout](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/8fe75cdb-55b1-4932-9357-7130a32adb48)


* [Robot Info](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar#RobotInfo)
    * There is basic information about the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) shown to the left side of the [Status Bar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar) next to the [Command Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar#CommandButtons). In version 2.5.0 or later, this information is no longer in the status bar. Instead, it can be found in the info tab of the robot's logs, shown below. This is opened by double-clicking the robot's tile, or right clicking the robot's tile and selecting "show logs" from the menu the opens.

![RObot info and cycle information](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a129b583-6650-42d5-9604-44f5ecd80593)

* [Cycle Info](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar#CycleInfo)
    * There are [Cycle](#) metrics displayed for the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) on the right side of the [Status Bar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Bar). In BotWay version 2.5.0 or later, this information is no longer in the status bar. Instead, it is found in the robot's log, shown above. 

Image: 

![TopBanner](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/a383a2d0-8317-4322-903e-9a4f0495a358)

***-->

### <a name="RobotTiles" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles">Robot Tiles</a>
Every [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) connected to Botway will have a Tile on the left side of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard). Tiles show basic status about the robot including battery level, route number, tag number, and current status. In the robot tiles, the user may select a second tab that takes them to a similar menu for devices only. Right-clicking on a tile while logged in as an admin will allow the admin to access a [menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles) that interacts with the robot or device. 

Image: Robot Tiles

![RobotTiles](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/1cd3a43b-933f-4056-a30e-4866e69243ea)

***

### <a name="MapDisplay" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display">Map Display</a>
The Map Display shows the current map, all undocked [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) and allows access to most of the windows an operator will ever need. The Map Display is broken up into the following areas of interest:
* [Map Display Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayToolbar)
* [Map Display Area](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayArea)

Image: Map Display (No Active Vehicles)

![BotWayMapNoVehicles](https://user-images.githubusercontent.com/90463213/203338594-42cd9c4f-2d7f-44a6-aed1-0e3e6a9decfe.png)

Image: Map Display (Several Vehicles)

![BotWayMapVehicles](https://user-images.githubusercontent.com/90463213/203339068-90d13940-6f15-4a33-afaf-46914a76d804.png)

<!--### <a name="StatusLog" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Log">Status Log</a>-->


<!--***

### <a name="ErrorLog" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Error-Log">Error Log</a>
The [Error Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Error-Log) shows the previous status messages received for the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) from the [Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#RobotTiles). The number of lines to show in the Error Log can be changed via the [Settings Menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings).

Image: Error Log Example

![ErrorLog](https://user-images.githubusercontent.com/90463213/207885007-11ddbc19-c566-43a9-9f72-a1e3cbdd00d0.png)-->

***

### <a name="Job Queue" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue">Job Queue</a>
The Job Queue lists all of the requested tasks that BotWay is waiting to send out to vehicles. Job queues rely on tags called stations to assign their jobs to robots. Jobs can be manually added from the queue with the add button, deleted with the remove button, or pushed to the top of the queue with the "set priority" button in the job queue GUI; furthermore, Jobs can be added with [Pushbuttons]() or [Foot Pedals]() that have the "Job Add" action assigned. Visit the [Job Queue page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue#the-job-queue) to learn about the new method of initializing job queues

Image: Job Queue 

![JobQueue2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/856a5e56-c863-4a8c-9a3f-0cc396b3af62)

***

### <a name="Dynamic Staging" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Dynamic-Staging">Dynamic Staging</a>

<!--Dynamic staging is a process in BotWay that allows the User to set up a staging area where there are multiple sites for a robot to load or unload material. The dynamic staging section of BotWay contains cells that can have their status changed by the user or by BotWay. These cells will give tags in the staging area a staging status. BotWay will automatically direct robots that approach the staging area to sites where the staging status has been specified in the action and value parts of its command. Each tag in a staging area that is to be set up for dynamic staging needs to have two commands. First, every tag in the staging area must have a command with the type set to "BotWay" and their command actions set to "stageset." Second, there needs to be one unique route to each tag in the staging area; the way that BotWay directs a robot to a staging area is by changing the robot's route when it is at the tag prior to the staging area. When a robot approaches a staging area, it must have a action of "stageget" and a value of "None," "Empty," "LHF," "LHF_Pallet," or "LHF_Full" at the tag immediately before the staging area. This will trigger BotWay to inspect the tags in the staging area and direct the robot to the first site with a staging status specified by the value from the previous tag.-->

The Dynamic staging section of the dashboard contains a grid of staging cells. These cells can be set to "None," shown by a gray "X," "Empty," shown by a white square, "LHF," shown as a drawing of a cart with an empty box on top, and "LHF Full," shown as a drawing of a cart with a full box on top. The Dyanmic staging section allows the user to interact with a staging area, a group of tags set up to have staging status and used to load or unload carts attached to robots. BotWay will intelligently direct robots through the staging area based on the staging status of each tag. The [Dynamic Staging Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Dynamic-Staging) contains more detailed instructions for setting up a staging area. When a robot approaches a staging area, it needs to get a command from botway at the tag immediately before the staging area with an action of "Hold" and a value of 0. Furthermore, there needs to be an additional command on this route at this tag with a recipient type set to "BotWay." The User can alter ythe staging status of cells in the dynamic staging area by being signed in as an admin and then holding down control while clicking on a cell. 
For example: tag 100 is placed before a staging area that contains tags 200, 300, 400, 500, and 600. Tags 200, 300, and 400 have their staging status set to "None," Tag 500 has its staging status set to "Empty," and tag 600 has its staging status set to "LHF_Full." Tag 200 is on route 205, 300 is on route 305, tag 400 is on route 405, tag 500 is on route 505, and tag 600 is on route 605. When a robot reaches tag 100 and its action segment of its command is set to "stageget" BotWay inspects the value segment of its command. Say the robot's value is set to "None;" BotWay will inspect the staging status of each tag in the staging area, see that the first tag that has a staging status of "None" is tag 200, then direct the robot to route 205. Each tag in the staging area also has a second command where it has a type set to "BotWay" and a command of "Stageset." 

Image: Dynamic Staging management panel

***

### <a name="TrafficStatus" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Traffic-Status">Traffic Status</a>
All [Traffic Stops]() are displayed in the Traffic Status Table of the Dashboard. The first column labeled "Tag" is the [Tag]() number of a particular [Traffic Stop](). Any cells to the right of a traffic stop in this section are dependent tags in locklist of the traffic stop. The traffic status menu will update in real time when BotWay is checking the locklist or when a robot has arrived at a tag in the traffic status menu.

Image: Traffic Status

![BotWayTrafficScreen](https://user-images.githubusercontent.com/90463213/203340787-01147c98-82f9-4e38-9ca9-e7dcfec3a774.png)

***