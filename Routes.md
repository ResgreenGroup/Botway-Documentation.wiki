Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->[Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes)

## Summary
Routes represent a collection of [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). Each Tag physically placed in the robot's path will trigger BotWay to send that robot a command when the Tag is read. An example command can be found at the bottom of this page. A Tag can be used only once per route, but multiple routes can use the same Tag. Each route can have one unique command for the Tag. When an AGV or AMR arrives at a Tag location the current Route number is used to know which command to run for that Tag. Commands vary by [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) and are set in the "routeData.xml" file in the BotWay "data" folder or from the route editor in BotWay itself. Each Tag within a route must contain a robot type that matches any robot that can run that route and tag combination.
## Editing Through BotWay

![Routes2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/956e9388-37d3-4545-9c81-2710ee497de6)

After logging in as an admin, click the "Edit Routes" Button to display an editable table. Each row displays the following:

* Route

* [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags)

* Appropriate robot

* Delay for command implementation in ms

* Jump Route: what route the robot will change to once the tag specified on this line is read

* Command sent to the robot. Click [Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards#Command-JSON-Definition) for a description of all supported actions.

![RouteEditor](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/e5727888-728a-423d-87b7-11a96c1b52ec)

* Within the editor, the user may navigate to the desired cell by using standard keyboard and mouse inputs. To edit a cell, start typing in the selected cell. After a cell has been edited, it will turn yellow. 

* The "Insert Above" and "Insert Below" buttons will insert a single blank line above or below the current line. Inserted lines will require valid values for all columns in order to save; otherwise, the editor will display errors and prevent saving. 

* When pressing the Remove Row Button, the selected rows will be grayed out and no longer editable. Removed rows will be deleted after hitting the Save Button. Data will only be allowed to be saved if changes were made and no errors are present. 

* Errors are shown in the status bar at the bottom of the window; additionally, they will be colored light pink. Specific information about the error may be displayed by hovering over the light pink colored cell to display a message detailing the error.  

* The Jump column is included for cases when the robot will pass over one tag multiple times when completing a task. Say a robot wants to pull into a station, drop off a cart, reverse out and return to its charging station. However, when it reverses, it sees a tag for a second time during the task. If the route is unchanged, then the robot would stop reversing and proceed back under the cart. If the route was changed when the robot dropped off the cart, then the robot may pass over the tag with a new command.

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
Using the same example Route 1A, one of its tags is displayed below for more precise scurtiny.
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
