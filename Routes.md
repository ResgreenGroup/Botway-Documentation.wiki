Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes)

## Summary
Routes represent a collection of Tags. A Tag can be used only once per route and must have a command linked to it. When an AGV or AMR arrives at a Tag location the current Route number is used to know which command to run for that Tag. Commands vary by Robot and are set in the "routeData.xml" file in the Botway "data" folder or from BotWay itself. Each Tag within a route must contain a robot tag that matches any robot that can run that route and tag combination.
## Adding through BotWay

![image](https://user-images.githubusercontent.com/104447688/174646560-e5455693-727d-45b5-b376-a2a53e87f796.png)

After logging in one can hit the edit routes button to pull up an editable table neatly and separately displaying:

-Routes

-Tags

-Device name 

-Delay between commands 

-Command line.

![image](https://user-images.githubusercontent.com/104447688/174647866-9ccf30c6-077a-461a-8a57-011925d597ea.png)

Once in the new window One can insert lines to write a new command for the desired device, delete lines and alter pre existing commands. 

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