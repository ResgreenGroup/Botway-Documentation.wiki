Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)
## Summary
The Dashboard contains the Map, Status Logs, Job Queue, Traffic Status and more. Most users will use the Dashboard for everything they need to do in Botway. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/8c48f145-9070-4a11-b4d6-0432bc026372">
      <br/><figcaption>Image: Main BotWay window known as the dashboard.</figcaption>
   </figure>
<br/>
<br/>

***
### <a name="RobotTiles" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles">Robot Tiles</a>
Every [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) connected to Botway will have a <a name="Tile" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles">Tile</a> on the left side of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard). Tiles show basic status about the robot including battery level, route number, tag number, and current status. In the robot tiles, the user may select a second tab that takes them to a similar menu for devices only. Right-clicking on a tile while logged in as Admin will allow the user to access a [menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles) that interacts with the robot or device. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/1cd3a43b-933f-4056-a30e-4866e69243ea">
      <br/><figcaption>Image: Robot Tiles.</figcaption>
   </figure>
<br/>
<br/>

***
### <a name="MapDisplay" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display">Map Display</a>
The Map Display shows the path map, tags, robots, and status information. The Map Display is broken up into the following areas of interest:
* [Map Display Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayToolbar)
* [Map Display Area](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayArea)

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203338594-42cd9c4f-2d7f-44a6-aed1-0e3e6a9decfe.png">
      <br/><figcaption>Image: Map Display (No Active Vehicles).</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203339068-90d13940-6f15-4a33-afaf-46914a76d804.png">
      <br/><figcaption>Image: Map Display (Several Vehicles).</figcaption>
   </figure>
<br/>
<br/>

***
### <a name="Job Queue" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue">Job Queue</a>
The Job Queue lists all of the requested tasks that BotWay is waiting to send out to vehicles. Job queues rely on tags called stations to assign their jobs to robots. Jobs can be manually added from the queue with the add button, deleted with the remove button, or pushed to the top of the queue with the "set priority" button. Furthermore, Jobs can be added with BotWay Pushbuttons that have the "Job Add" action configured. Visit the [Job Queue page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue#the-job-queue) to learn about the new method of initializing job queues

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/856a5e56-c863-4a8c-9a3f-0cc396b3af62">
      <br/><figcaption>Image: Job Queue.</figcaption>
   </figure>
<br/>
<br/>

***

### <a name="Dynamic Staging" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Dynamic-Staging">Dynamic Staging</a>

The Dynamic staging section of the dashboard contains a grid of staging cells. These cells can be set to "None," shown by a gray "X," "Empty," shown by a white square, "LHF," shown as a drawing of a cart with an empty box on top, and "LHF Full," shown as a drawing of a cart with a full box on top. The Dynamic staging section allows the user to interact with a staging area, a group of tags set up to have staging status and used to load or unload carts attached to robots. BotWay will intelligently direct robots through the staging area based on the staging status of each tag. The [Dynamic Staging Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Dynamic-Staging) contains more detailed instructions for setting up a staging area. The Admin can alter the staging status of cells in the dynamic staging area by holding down the control key while clicking on a cell. Cell Data can also be modified in the [stagingData.xml file](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customization).
  
   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/c8f05331-7448-44e6-9ce0-d139601afa31">
      <br/><figcaption>Image: Dynamic Staging management panel.</figcaption>
   </figure>
<br/>
<br/>

***

### <a name="TrafficStatus" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Traffic-Status">Traffic Status</a>
The traffic status shows all existing traffic stops, shows each traffic stop's locklist, and allows for creation or removal of traffic stops. Initially, this section will appear blank white until a robot arrives at a traffic stop. When the "Show All" toggle is checked, the traffic status section will reveal all existing traffic stops and their locklists. Each row in the traffic status display contains the ID of the traffic stop in the left-most cell and dependent tags in all other cells. Robots located at dependent tags have right of way over robots located at traffic stops. For information on editing traffic stops, visit the [Traffic Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic).
 
   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203340787-01147c98-82f9-4e38-9ca9-e7dcfec3a774.png">
      <br/><figcaption>Image: Traffic Status.</figcaption>
   </figure>
<br/>
<br/>

***