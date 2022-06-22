Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes)

## Summary
Routes represent a collection of Tags. A Tag can be used only once per route and must have a command linked to it. When an AGV or AMR arrives at a Tag location the current Route number is used to know which command to run for that Tag. Commands vary by Robot and are set in the "routeData.xml" file in the Botway "data" folder or from BotWay itself. Each Tag within a route must contain a robot tag that matches any robot that can run that route and tag combination.
## Editing Through BotWay

![image](https://user-images.githubusercontent.com/104447688/174646560-e5455693-727d-45b5-b376-a2a53e87f796.png)

After logging in, one can hit the Edit Routes Button to display an editable table. Each row neatly and separately displays the following:

* Route

* Tag

* Device name 

* Delay for command

* Command


![image](https://user-images.githubusercontent.com/104447688/174653833-5f6faa93-5c40-47cb-be7e-8c26a8889ca4.png)

Once in the new window, one can hit the Insert Row button to insert a single line to add a blank line or add multiple lines new lines by selecting multiple lines and then hitting insert. Once inserted it will require you to delete the line or give valid values to: Route, Tag, Device name and Delay in order to save otherwise they will display as errors and disallow saving. When pressing the Delete Row button the selected rows will be grayed out and uneditable. Deleted rows will be fully deleted after hitting the Save button. Data will only be allowed to be saved when changes were made and no errors are present. One will know if an error is present due to the number of errors at the bottom of the window. When looking for the errors they will be colored light pink to signify they have an error. To figure out what the error is one must hover over the light pink colored cell and a message will display showing what the error is. When editing cells, when something has been changed in that cell it will display yellow till it's changed back to the original contents.

## Manually Adding (XML)
Below is a single route for a Pullbuddy AGV. The Route Name is 1A and it has 5 tags A2, A4, A6, A8 and A10.
```
<route id="1A">
    <tag id="A2">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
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
	    <PullBuddy>{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
</route>

```

* Route id represents the Route name. Routes can be Alphanumeric strings that are unique.
* Tag id represents the Tag name. Tag names match the name of the Tags scanned by an AGV or by the waypoint names for an AMR. 
* Cmd is used to store the commands you want to send to a robot when that Route and Tag combination are sent to Botway via the robots [TagRead](#) topic.
* The Pullbuddy tag is used to set the specific elements of the command that will be sent to any Pullbuddy that scans RIFD Tag A2 while on Route 1A
* You can have any robot's tag included in cmd. You can also stack commands to run in Sequential order with [Stacked Commands](#) and [Delayed Commands](#)