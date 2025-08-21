Current Location [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/) -> [Getting Started](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-Getting-Started)

***
## Summary 


This page is a guide to configuring BotWay for the first time. It describes the process of logging in, uploading a map image, making tags, and making routes. The next set of introductory instructions for configuring BotWay can be found on the [Level 2 Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-Getting-Started-Level-2:-Virtual-AGVs,-Job-Queues-and-Buttons.).

_For information on installing BotWay and supporting software see [BotWay Installation and Setup Guide](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-First-Time-Installation-and-Setup)_

***
## Setting up BotWay

### 1. Open BotWay 

Double click on the BotWay.jar file. BotWay should be completely unconfigured and look like the following image.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/8ceff8dd-7711-43ce-8539-39cdcfee362e">
      <br/><figcaption>Image: Completely new instance of BotWay</figcaption>
   </figure>
<br/>
<br/>

***
### 2. Login to BotWay as Admin.

Open the "files" dropdown menu from the main toolbar and click the "Login" option. The default password for Admin is **RGGI!!** The login process is shown in the following images.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/1e66e829-15aa-46cb-8544-4c29077fa9a9">
      <br/><figcaption>Image: Opening the "files" menu.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/e3275d06-3fb4-47f1-99d5-3d965c949941">
      <br/><figcaption>Image: Logged into BotWay.</figcaption>
   </figure>
<br/>
<br/>

***
### 3. Upload a map image

Open the "Files" menu and select the "Settings" option. In the window that appears, click the folder icon in the "map" section to open a file browser. Acceptable Image formats are .png, .bitmap, .gif, and .jpg. A full description of everything in the settings window can be found on the [Settings Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings). The following images show the settings dialogue window and the map file browser.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/9607962d-20d0-4135-912c-1c6dfb4c9be8">
      <br/><figcaption>Image: Settings window.</figcaption>
   </figure>
<br/>
<br/> 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/27693522-ef2e-4aa6-a6a1-b1db023c612d">
      <br/><figcaption>Image: Map file browser.</figcaption>
   </figure>
<br/>
<br/> 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a3c556b4-b33e-47d1-b0d2-d77fa5111c70">
      <br/><figcaption>Image: BotWay with a map uploaded.</figcaption>
   </figure>
<br/>
<br/> 

***
### 4. Add Tags

The user must be logged in as Admin to make changes. Click the "edit" button in the top left corner of the map display in the green map display toolbar. This reveals the "Save," "Cancel," and "Options" buttons. Click on the "Options" button, then click the "Tags" option from the menu that appears to open the tag creation and deletion dialogue window. Enter the IDs of tags that need to be created or deleted, then click "Add" or "Remove." Multiple IDs can be entered into the window at once as long as they are separated by commas, separated by spaces, or placed on their own lines. The tag dialogue window recognizes number ranges. Rather than manually entering every number between 1 and 100, use a hyphen: entering the text 1-100 will result in the creation or deletion of 100 tags with the IDs of every whole number between 1 and 100. In addition, the numbers can have prefixes or suffixes in the form of letters or words: The hyphen will work just as well for the range of RED001LEFT-RED150LEFTT. In this case, 150 tags will be created, each beginning with RED and ending with LEFT. In addition, when specifying a range of IDs, use a colon to specify the step amount. For example: If the text "1-100:3" is used, tags 1, 4, 7, 10, 13, 16, etc. will be created instead of the normal range. When the tags are created, they appear on the map display. In order to interact with the tags, click the "Move Tag" toggle in the top right of the map display toolbar or press the "alt" key. A full description of tags and their function in BotWay can be found on the [Tags Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). The following images show the process of tag creation.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/f6422fba-010d-43d7-a078-6dbb61b2dec0">
      <br/><figcaption>Image: Putting BotWay into Edit Mode.</figcaption>
   </figure>
<br/>
<br/> 


   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/9794c760-2f87-432c-a55a-2b4ca1351659">
      <br/><figcaption>Image: Tag dialog window.</figcaption>
   </figure>
<br/>
<br/> 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/2ba4f611-2e59-46dc-af3d-85030edd5553">
      <br/><figcaption>Image: Tags placed on BotWay Map..</figcaption>
   </figure>
<br/>
<br/> 


***
### 5 Add Routes

Routes provide a way to control the actions of a Robot at each tag it encounters. Commands such as: Wait, Speed Up, Pin Up, Follow Left... etc. are used to control how and where the Robot travels. Each Route is a collection of [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) in the route table. Depending on the robot, the route table will be referenced in BotWay, or the route table will be stored on the robot. When a robot reads a tag, it reports its tag and route to wherever the route table is. The route and tag are used to determine which command to send to the robot.

Enter edit mode by clicking the "Edit" button in the map display toolbar, just like the first step for making tags, then click the "Options" button to open the configuration menu, then click the "Routes" button to open the route editor dialog window. The following images show and describe the route creation process. The first image below shows an empty route editor dialog window, which is what the window will look like for the user when first creating a route. Add new rows by highlighting row 1 and selecting the "Insert Above" or "Insert Below" buttons in the dialogue window toolbar. There needs to be at least 1 line per tag on the route the robot will travel. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/4558726f-4903-4893-9321-de9db7ae5962">
      <br/><figcaption>Image: Route editor window.</figcaption>
   </figure>
<br/>
<br/> 



Now fill in each line. There are 6 columns in each line: Route name, Tag label, Robot type, Delay(ms), Route jump, and Command to issue. Route Name is the ID of the route that the tags are grouped under. When a robot is assigned this route, it will receive commands associated with tags in this route. Tag label is the ID at each tag. Robot type specifies which robot will receive the command. If the user operates multiple types of robots that can complete their task, then a second line in the route editor with the same route and tag ID can be added with a different robot type rather than making an entire separate route. Delay specifies how long in ms BotWay will wait between the robot reading the tag and sending the command associated with that tag. Route jump specifies a new route name to jump to when this tag is read. Command to issue specifies the set of Instructions BotWay will send to the robot. Commands may be enclosed in double quotes or curly braces. Commands in curly braces must be properly formed JSON objects and quoted commands are sent in "data1" as simple text. For a full description of routes, their creation, and their characteristics, visit the [Routes Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes). For a full description of acceptable commands, visit the [Communications Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards#command-json-definition). Now save the changes to the route by clicking BOTH the "Save" button in the Route Editor and the "Save" button in the map display toolbar. Canceling out of edit mode will not save the route changes.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/b3b5674e-2eb0-4d23-95ad-07b53de1aa40">
      <br/><figcaption>Image: Route editor with multiple empty lines.</figcaption>
   </figure>
<br/>
<br/> 


   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/aaad12c0-6b21-4df7-95cb-3031728c658b">
      <br/><figcaption>Image: Route Editor filled in.</figcaption>
   </figure>
<br/>
<br/> 


