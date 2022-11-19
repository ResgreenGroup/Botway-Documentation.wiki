# BotWay Dynamic Routing
**Dynamic Routing:** A method of changing routes on-the-fly based on conditions in a BotWay Staging Area.  
**Staging Area:** A grouping of tags that are used to track the status of carts (LHF).  The staging area is controlled by the stagingData.xml file in the data folder.  

## stagingData.xml file
This file defines the staging areas used by BotWay and specifies the associated properties. 
It has the following format:
```xml
<stagingAreas rev="38">
      <area id="L">
      <cell col="0" id="1" row="0">
         <tag>LA</tag>
         <putRouteId>LAP</putRouteId>
         <getRouteId>LAG</getRouteId>
         <completorId>JobMon01.1</completorId>
         <status>EMPTY</status>
      </cell>
   </area>
</stagingAreas>
```
```<stagingAreas rev="1"\>```
Delineates a list of one or more staging areas.  The rev is used to track changes.

```<area id="L"\>```
Defines an Area. The id field is the name of the area and will be used in references to this area. Within an Area is a list of one or more cells

```<cell col="0" id="1" row="0"\>```
Defines a single cell in a table used to display and control the status of the cart.

```<tag>LA</tag\>```
   Specifies the routing tag associated with this cell

```<putRouteId>LAP</putRouteId\>```
   Specifies the route use to “put” a cart in this cell.

```<getRouteId>LAG</getRouteId\>```
   Specifies the route use to “get” a cart from this cell. 

```<completorId>JobMon01.1</completorId\>```
   Specifies the button that is used to complete the job associated with the cell. 

```<status>EMPTY</status\>```
   Holds the current status of the cell. This is used for persistence between BotWay executions.

Below is a sample of a complete stagingData.xml file
```xml
<stagingAreas rev="1">
	<area id="L">
		<cell col="0" id="1" row="0">
			<tag>LA</tag>
			<putRouteId>LAP</putRouteId>
			<getRouteId>LAG</getRouteId>
			<completorId>JobMon01.1</completorId>
			<status>EMPTY</status>
		</cell>
		<cell col="1" id="2" row="0">
			<tag>LB</tag>
			<putRouteId>LBP</putRouteId>
			<getRouteId>LBG</getRouteId>
			<completorId>JobMon01.2</completorId>
			<status>EMPTY</status>
		</cell>
		<cell col="2" id="3" row="0">
         		<tag>LC</tag>
			<putRouteId>LCP</putRouteId>
			<getRouteId>LCG</getRouteId>
			<completorId>JobMon01.3</completorId>
			<status>LHF_FULL</status>
		</cell>
		<cell col="3" id="4" row="0">
			<tag>LD</tag>
			<putRouteId>LDP</putRouteId>
			<getRouteId>LDG</getRouteId>
			<completorId>JobMon01.4</completorId>
			<status>EMPTY</status>
		</cell>
	</area>
</stagingAreas>
```
## BotWay Staging Action Commands
Dynamic Routing adds several BotWay commands that can be used in defining routes. They are all variations of the BotWay Action Command
```XML
<BotWay>{action:"StageGet", value:"L", data1="LHF"}</BotWay>
<BotWay>{action:"StagePut", value:"L", data1="EMPTY"}</BotWay>
<BotWay>{action:"StageSet", value:"1", data1="LHF_FULL"}</BotWay>
<BotWay>{action:"StageReturn"}</BotWay>
<BotWay>{action:"StageResume"}</BotWay>
```

***NOTE:*** to use these commands, the robot must be in a ***Hold 0*** state!  This way the robot will remain stopped until rerouted by BotWay.

**StageGet:**
The StageGet command tells BotWay to reroute the current robot to an available cell in a staging area that contains a specific status.  In the above command, BotWay will reroute the robot to a cell in Area "L" that has a status of "LHF". To accomplish this, BotWay scans all the cells in the specified staging area (from left-to-right) and finds the first one with the specified status.  If found, BotWay sends a Route Action command to the current robot using the cells getRouteId. If a suitable cell is not found, no route will be issued and the robot will remain stopped.  BotWay will continue to rescan the area and when a cell is available it will then send the route command.

**StagePut:**
BotWay uses the same scanning logic as in the StageGet command, but instead reroutes the current robot using the cells putRouteId.  In the above command, BotWay will reroute the robot to a cell in Area "L" that has a status of "EMPTY". If you need to Put to the same cell as the Get command, see **StageReturn**.

**StageSet:**
The StageSet command tells BotWay to update the status of the cell specified by **value** to the status specified by **data1**.  Use this command to update the status after removing or storing a cart in the staging area.  This is necessary so that BotWay knows the status of the staging area cells.

**StageReturn**
The StageReturn command tells BotWay to reroute the robot to the same cell from which the robot retrieved the cart. Use this in place of **StagePut** if you want to allways return to the same cell that was used in the **StageGet** command.

**StageResume**
The StageResume command tells botway to reroute the robot to the same route it was on just before the StageGet command.  Use this after retrieving the cart form the cell so that you can resume delivering it to the desired station. 