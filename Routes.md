Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->[Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes)

## Summary
Routes represent a collection of [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). Each Tag physically placed in the robot's path will trigger BotWay to send that robot a command when the Tag is read. An example command can be found at the bottom of this page. Tags can have multiple commands associated with them, and they can have different sets of commands in different routes. When an AGV or AMR arrives at a Tag location the current Route number is used to know which commands to run for that Tag. Commands vary by [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) as well and are set from the route editor in BotWay. Each Tag within a route must contain a robot type that matches any robot that can run that route and tag combination.

## Editing Through BotWay

![Routes2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/956e9388-37d3-4545-9c81-2710ee497de6)

After logging in as an admin, click the "Edit Routes" Button to display a grid of cells. Each row displays the following:

* Route name

* [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) ID

* Robot type

* Delay for command implementation in ms

* Jump Route: what route the robot will change to once the tag specified on this line is read

* Command sent to the robot.

Commands are sent to the Robot in the "data1" element of the Action Topic.  [Click Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards#command-json-definition) for a detailed description of all BotWay communications. Commands may be enclosed by quotes or curly braces. Quoted commands are sent in "data1" as simple text. Commands enclosed in curly braces are sent in "data1" as a JSON object and must be properly formed JSON. 

![RouteEditor](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/e5727888-728a-423d-87b7-11a96c1b52ec)

* Cells can be edited by single or double clicking the cell. Editing with a single click will overwrite what was previously written in a cell. Double clicking will bring up the cursor and allows for precise editing of existing text. Once a cell has been edited and the user selects another cell, the changed cell will turn yellow to let the user know it has been changed. 

* The "Insert Above" and "Insert Below" buttons are used to create new rows. When these are pressed after a cell is selected, a new empty row will appear above or below the row containing the cell. These buttons can also be used to add multiple rows. When the user selects a column of cells, then presses one of these buttons, BotWay will insert a number of new rows equal to the number of rows that the user highlighted; If the user were to highlight a column of 17 cells then press the "Insert Below" button, then 17 blank rows will be inserted below the bottom-most entry in the highlighted column.

* The "Remove Row" Button is used to delete selected rows. Highlight cells in one or more rows then press this button to put them into a "To Be Deleted" state; the row will be grayed out and its row number will be highlighted in red. The row will not actually be deleted until the user hits the "Save" button in the route editor. Only the save button on the route editor must be selected to finalize a row deletion; the "cancel" button on the map display toolbar will undo row deletion.

* The user can use the key combination of "ctrl" and the quotation marks key to copy information from existing cells. When a cell is selected and this command is used, the information in the cell above the selected cell is copied and pasted into the selected cell. This can be used to fill multiple cells at once as well. If the user highlights a column of cells and performs this action, then every highlighted cell will be filled with the information from cell above the topmost entry in the highlighted column of cells. This also applies to multiple selected columns at once. If the user highlights multiple columns of cells and uses "ctrl '," then each column will be filled with information from the cell immediately above each column. An example is shown in the images below.

Image: An array of empty cells highlighted in preparation for using "ctrl" and the quote key to copy above information.

![ctrlquotedemo1](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/3505a607-523e-4a23-89ad-7d9bee4ca206)

Image: Same array of cells filled with copies of the information above the highlighted columns.

![ctrlquotedemo2](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/fd4a8e29-3845-47fd-828d-f5510cb69b96)


* The "undo" button or "ctrl z" will revert one change the user has made in the route editor per press. This will not revert a cell that the user is currently editing. Cells are only changed once the user clicks away from a cell. To exit a cell without making changes, click the "Escape" key. When adding multiple routes at once, the undo button will only remove one route line at a time. The undo button will undo a line deletion, but the cell color in that line will not update immediately.

* The "redo" button or "ctrl y" will restores an edit that was previously undone.

* Errors are shown when the user types something into a cell in an unacceptable format; for example, the "delay" column only accepts integers between 0 and 10000 and any character other than a number will trigger an error. Errors are denoted by the cell turning light pink. The user will be unable to save the route editor while an error is present within it. Error information is also displayed on the bottom of the route editor dialogue window. Specific information about the error may be displayed by hovering over the cell to display a message detailing the error. BotWay does not perform any checks on the tag column, route column, or the inside of a command. This is because the route editor is actively referencing routeData.xml and tagData.xml. BotWay performs no checks on the contents of commands to ensure maximum interoperability with other robots and systems.

* The Jump column is included for cases when the robot will pass over one tag multiple times when completing a task and needs different commands to be sent each time it passes over the tag. Say a robot wants to pull into a station, drop off a cart, reverse out and return to its charging station. However, when it reverses, it sees a tag for a second time during the task. If the route is unchanged, then the robot would stop reversing and proceed back under the cart. If the route was changed when the robot dropped off the cart, then the robot may pass over the tag with a new command.

* When saving the route editor, both the save button in the route editor dialogue window and the save button in the map display toolbar must be clicked to save the new route data. Otherwise, the route data will not be updated. Furthermore, if the user adds new lines to the route editor, saves, and closes it, then the new route lines will be sorted by route name.

***

## Adding a Route in BotWay

This example is for a single route where each tag has one command.

1. Log in as an Admin and enter edit mode. Then click the "Routes" button in the map display toolbar.
2. Add a number of rows equal to the number of tags that the route is made up of by using the "Insert Above" or "Insert Below" buttons. Instructions can be found earlier in this page.
3. Fill out each row with the route number, tag number, Robot type, time delay, target route for a jump, and command message. The jump column can be left blank if no route switching occurs, but every other cell must be filled in with something, including the time delay column. The command can either be a JSON Object surrounded by curly braces or it can be text embedded in a JSON object surrounded by double quotes. BotWay does not need to know what the command is; it just sends what is supplied. This is maximize interoperability with other robot types.
4. Click the "Save" button in the route editor dialogue window, then click the "Save" save button in the map display toolbar to finalize any route changes. Both buttons must be clicked to save the route data changes. Examples of a command can be found below.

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
Using the same example Route 1A, one of its tags is displayed below for more precise scrutiny.
```
<route id="1A">
    <tag id="A2">
	<cmd>
	    <PullBuddy jump="R1">{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"} 
            </PullBuddy>
            <BigBuddy jump="R3">{route:"1A",tag:"A2",tapeSide:"L",fScan:"9",rScan:"0",speed:"500",direction:"F",pin:"U",action:"N",value:"0"} 
            </BigBuddy>
	</cmd>
    </tag>
</route>

```

* Route ID represents the Route name. Route names can be unique alphanumeric strings. Each route in routeData.xml needs a route ID declaration.
* Tag ID represents the Tag name. Tag names match the name of the Tags scanned by an AGV or by the waypoint names for an AMR. 
* Cmd is used to store the commands that are sent to a robot when that Route and Tag combination are sent to Botway via the robots [TagRead](#) topic.
* The Pullbuddy identifier is used to set the specific elements of the command that will be sent to any Pullbuddy that scans RFID Tag A2 while on Route 1A. There can be additional commands for this tag under different robot names. an example for BigBuddy is inserted here. Both PullBuddy and BigBuddy robots can read this tag, but they will be sent different commands.
* A command can be limited to a single client type from among the clients in clientData.xml; they client type is specified in the "recipient type" column in the route editor. 
* Commands can be stacked and made to run in Sequential order with [Stacked Commands](#) and [Delayed Commands]
