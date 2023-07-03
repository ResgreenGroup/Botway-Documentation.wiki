Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes)

## Summary
Routes represent a collection of [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). A Tag can be used only once per route and must have a command linked to it. When an AGV or AMR arrives at a Tag location the current Route number is used to know which command to run for that Tag. Commands vary by [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) and are set in the "routeData.xml" file in the BotWay "data" folder or from BotWay itself. Each Tag within a route must contain a robot tag that matches any robot that can run that route and tag combination.
## Editing Through BotWay

![Routes2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/b943d9c3-f39b-4f98-8b34-a0af7c3bb7cd)

After logging in, click the "Edit Routes" Button to display an editable table. Each row displays the following:

* Route

* [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags)

* Device name 

* Delay for command

* Jump Route

* Command

![BotWayEditRouteScreen](https://user-images.githubusercontent.com/90463213/207889383-4f07981a-d4e4-4900-b4e7-c5a8082823ed.png)

* Within the editor, the user may navigate to the desired cell by using standard keyboard and mouse inputs. To edit a cell, start typing in the selected cell. When editing cells, the cell will be displayed in yellow to indicated that it is being edited. 

* The "Insert Above" and "Insert Below" buttons will insert a single blank line above or below the current line. Inserted lines will require valid values for all columns in order to save; otherwise, the editor will display errors and prevent saving. 

* When pressing the Remove Row Button, the selected rows will be grayed out and no longer editable. Removed rows will be deleted after hitting the Save Button. Data will only be allowed to be saved if changes were made and no errors are present. 

* Errors are shown in the status bar at the bottom of the window; additionally, they will be colored light pink. Specific information about the error may be displayed by hovering over the light pink colored cell to display a message detailing the error.  

## Manually Adding (XML)
Below is a single route for a Pullbuddy AGV. The Route Name is 1A and it has 5 tags A2, A4, A6, A8 and A10.
```
<route id="1A">
    <tag id="A2">
	<cmd>
	    <PullBuddy jump="R1">{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"} 
            </PullBuddy>
	</cmd>
    </tag>
    <tag id="A4">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A4",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A6">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A6",tapeSide:"L",fScan:"2",rScan:"0",speed:"300",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A8">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A8",tapeSide:"L",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
     </tag>
     <tag id="A10">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A10",tapeSide:"R",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"C",value:"10"}</PullBuddy>
	</cmd>
     </tag>
</route>

```
Using the same example Route 1A let's break it down further with 1 Tag.
```
<route id="1A">
    <tag id="A2">
	<cmd>
	    <PullBuddy jump="R1">{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"} 
            </PullBuddy>
	</cmd>
    </tag>
</route>

```

* Route id represents the Route name. Routes can be Alphanumeric strings that are unique.
* Tag id represents the Tag name. Tag names match the name of the Tags scanned by an AGV or by the waypoint names for an AMR. 
* Cmd is used to store the commands you want to send to a robot when that Route and Tag combination are sent to Botway via the robots [TagRead](#) topic.
* The Pullbuddy tag is used to set the specific elements of the command that will be sent to any Pullbuddy that scans RFID Tag A2 while on Route 1A
* You can have any robot's tag included in cmd. You can also stack commands to run in Sequential order with [Stacked Commands](#) and [Delayed Commands]
* The Pullbuddy attribute called "jump" signifies a jump in a route. This is used to tell a robot when to switch routes
(#)