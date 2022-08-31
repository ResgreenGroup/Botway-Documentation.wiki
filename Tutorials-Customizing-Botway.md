Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Tutorials](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials)->[Customizing Botway](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-Customizing-Botway)

## Summary
BotWay let's the user add and customize [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags), [Traffic Stops](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic), [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes), [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers) and [Cycles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles). Below are tutorials for each of the customizable items in BotWay. If you are instead looking for an explanation of how [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) and [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) correlate you should visit the individual pages for those topics. Below are guided tutorials for the most common actions done in BotWay by users.

### Adding Tags to the <a name="AddTagsMap">Map</a>
To add new [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) to BotWay users will use the [Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display) on the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) in Edit Mode and use the "Add Tags" button.
1. Login in as Admin under [Files](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Files) on the [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar).
2. Enter Edit Mode and click on the Add Tags button.
3. Enter new [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) numbers into the dialog box.
    * [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) can be added individually, comma separated or using multiple lines. Example Below:
    * Image: Adding Tags Example

    ![BW Add Tag Shadow](https://user-images.githubusercontent.com/90463213/160256770-f156183f-f39c-424e-a12f-02c45a59a55e.png)
4. Click OK and then return to the [Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display).
5. New [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) are added to the Dock or directly onto the map and can be moved by dragging them around with the mouse.
6. The text label for the tags can be rotated around by right clicking a [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags).
7. When you are done placing and arranging [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) hit Save on the [Map Display Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayToolbar) to exit Edit Mode and save your new [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). 
***

### Creating Traffic <a name="CreateTraffic">Stops</a>
To add new [Traffic Stops](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic) to BotWay users will use the [Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display) on the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) in Edit Mode and double click on a [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) to edit it.
1. Login in as Admin under [Files](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Files) on the [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar).
2. Enter Edit Mode and double-click on the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) that will be the new Traffic Stop.
3. Double-click on any other dependent [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) to add them to the Locklist.
4. Double-click on the original [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) to exit the edit mode for Traffic.
5. Confirm the icon for the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) has changed and it is added to the [Traffic Status](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic#CheckingTraffic) display.
6. When you are done creating your Traffic Stops hit Save on the [Map Display Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display#MapDisplayToolbar) to exit Edit Mode and save your new [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags).
7. For more details and a picture guide visit this page: [https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic)
***

### Adding Tags to <a name="AddTagsRoute">Routes</a>
Currently to create [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) users must edit the routeData.xml file manually. This is due to the Commands users can add to the route varying. The routeData.xml file is located in the data folder of your BotWay version. [XML](https://www.w3schools.com/xml/xml_whatis.asp) is a type of markup language used by BotWay in multiple files to help it organize and save data. The typical format of the routeData.xml is shown below:
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<routeList rev="1">
  <route id="routeNumberHere">
    <tag id="tagNumberHere">
      <cmd>
        <PullBuddy>{route:"10",tag:"100",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	<Fred>{route:"10",tag:"100",maneuver:"2",feature:"0",laser:"0",speed:"1",direction:"2"}</Fred>
      </cmd>
    </tag>
  </route>
</routeList>
```
Items are broken into xml tags with ids or data nested in between the tags. To create your own route follow the steps below
1. Open the routeData.xml file and edit it.
2. All routes must be located between the opening and closing routeList tags like so:
```
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<routeList rev="1">
  <route id="route1">
  </route>
  <route id="route2">
  </route>
  <route id="route3">
  </route>
</routeList>
```
    * Multiple routes can exist in the routeData.xml file, but they all are part of 1 routeList.
3. All routes must have an id that matches the actual route name.
4. [Tags]() are next in the hierarchy and are placed between the opening and closing tags of a route like so:
```
<route id="10">
  <tag id="100">
  </tag>
  <tag id="105">
  </tag>
  <tag id="107">
  </tag>
  <tag id="108">
  </tag>
  <tag id="217">
  </tag>
  <tag id="110">
  </tag>
  <tag id="115">
  </tag>
  <tag id="120">
  </tag>		
</route>
```
5. All tag id's must match the real [Tag]() numbers used for waypoints or RFID tags and the tags must be between the opening and closing tags of their route.
6. Save the file overwriting the existing one.
***

### Adding Commands to <a name="AddCmdRoute">Routes</a>
After you have a [Route]() populated with your [Tags]() you can set commands for BotWay to send to a [Robot]() that arrives at that Tag/Route combination while running. Again this is done by manually editing the routeData.xml file. Commands are placed between the opening and closing tags of a [Tag]() in a [Route]().
1. Open the routeData.xml file and edit it.
2. Locate a [Tag]() within a [Route]() that you will be adding your commands to.
3. In between the opening and closing tags of the [Tag]() add cmd tags like so:
```
<route id="10">
  <tag id="100">
    <cmd>
      <PullBuddy>{route:"10",tag:"100",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
      <PullBuddy>{route:"10",tag:"100",tapeSide:"R",fScan:"0",rScan:"0",speed:"400",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
      <Fred>{route:"10",tag:"100",maneuver:"2",feature:"0",laser:"0",speed:"1",direction:"2"}</Fred>
    </cmd>
  </tag>
</route>
```
    * The above example shows 3 cmds that will be sent when a [Robot]() arrives at [Tag]() 100 while on [Route]() 10.
    * Two commands will only be sent to PullBuddy robots and One command will be sent to Fred robots located at that Tag/Route combination.
    * Single commands be used or if Multiple commands are used they are sent in sequential order.
4. Save the file and exit
***

### Adding BotWay <a name="AddAccessories">Accessories</a>
1. Link to Pushbutton Setup instructions: [Pushbutton BotWay Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Pushbutton#SetupBotWay)
2. Link to Stacklight Setup instructions: [Stacklight BotWay Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Stacklight#SetupBotWay)
3. Link to Scissor Lift Setup instructions: [Scissor Lift BotWay Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-ScissorLift#SetupBotWay)
4. Link to Proximity Sensor Setup instructions: [Proximity Sensor BotWay Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-ProxSensor#SetupBotWay)
5. Link to Foot Pedal Setup instructions: [Foot Pedal BotWay Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-FootPedal#SetupBotWay)
***

### [Adding Conditional Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers#How-to-Initialize-a-Trigger)

***

### [Adding Cycle Definitions](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles)
1.
2.
3.
4.
***