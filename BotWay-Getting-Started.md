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
      <img width="887" height="489" alt="BW_Settings" src="https://github.com/user-attachments/assets/593e39d3-c51f-4bb1-ac79-17669639d452" />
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

The user must be logged in as Admin to make changes. Click the "edit" button in the top left corner of the map display in the green map display toolbar. This reveals the "Save," "Cancel," and "Options" buttons. Click on the "Options" button, then click the "Tags" option from the menu that appears to open the tag creation and deletion dialogue window. Enter the IDs of tags that need to be created or deleted, then click "Add" or "Remove." Multiple IDs can be entered into the window at once as long as they are separated by commas, separated by spaces, or placed on their own lines. 

The tag dialogue window recognizes number ranges. Rather than manually entering every number between 1 and 100, use a hyphen. Entering the text 1-100 will result in the creation or deletion of 100 tags with the IDs of every whole number between 1 and 100. In addition, the numbers can have prefixes or suffixes in the form of letters or words: The hyphen will work just as well for the range of RED001LEFT-RED150LEFT. In this case, 150 tags will be created, each beginning with RED and ending with LEFT. When entering a range of IDs, use a colon to specify a step amount other than 1. For example: if the text "1-100:3" is used, tags 1, 4, 7, 10, 13, 16, etc. will be created instead of the normal range. 

When the tags are created, they appear on the map display in the top left corner. In order to interact with the tags, click the "Move Tag" toggle in the top right of the map display toolbar or press "alt + t". Hold "alt" and right click a tag to change its visibility: clicking once makes the tag translucent and removes the tag ID. Clicking twice renders the tag invisible but will still show the blue crosshair when hovering over it in "move tag" mode. Clicking three times reverts to full visibility. A full description of tags and their function in BotWay can be found on the [Tags Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). The following images show the process of tag creation.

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

Routes are lookup tables. Each route contains a set of commands to be carried out at specific tags. When a mobile robot gets to a tag, it reports its route and its tag to BotWay or its internal computer. A lookup is performed to get the command associated with that route and tag. This means that tags can tell the mobile robot to do different things depending on which route the robot is on. Log in as admin, click the "edit" button, click the "options" button that appears, and select "routes" from the dropdown menu. This will open the route creation dialogue window as shown below.

   <figure>
      <img src="https://github.com/user-attachments/assets/e253f594-d757-4851-9785-b32f24b917e4" >
      <br/><figcaption>Image: Route editor window.</figcaption>
   </figure>
<br/>
<br/> 

Click on the "Add Route" button. A new dialogue window should appear that asks for the route name, mobile robot type, and first tag. Fill this information in, then click the "Ok" button. This will add a new route to the route list on the left sidebar and show a new line in the route table. Click on the line in the route table, then add new lines below it by clicking the "Insert Below" button. Highlight a column of cells in several lines and click the "Insert Below" button to add multiple lines at a time. The process should look like the following 2 images.

   <figure>
      <img src="https://github.com/user-attachments/assets/fe62245a-e213-49a0-abc2-54f68cf2605a">
      <br/><figcaption>Image: Route editor with new route dialogue window.</figcaption>
   </figure>
<br/>
<br/> 


   <figure>
      <img src="https://github.com/user-attachments/assets/23ed6a4a-6b92-4da2-ba6e-04db6f3b2dac">
      <br/><figcaption>Image: Route Editor new route with empty lines.</figcaption>
   </figure>
<br/>
<br/> 

When a cell is selected, the information in the whole row for that cell will appear in the sidebar on the right of the route table. The information in the route, tag, robot, delay, and jump columns will be in the top-right of the sidebar and the command will be in the bottom-right. selecting a column of cells across multiple rows will only populate the fields that all selected rows have in common and leave the other fields blank.

To make a command from scratch, toggle the "Add Missing Keys" circle next to the "COMMAND" header. Go down the list and assign values to any keys that require them. Clicking in the value section should open a dropdown with all valid values for that key. Input custom values by clicking into the value field, typing the custom value, clicking the "enter" key, and clicking into another value field. If "enter" is not pressed, the custom value will not be saved. The mobile robot does not require every key in each command. If a key is not needed, leave the value field blank. A filled-out route will look like the following image. For a more detailed description of routes, go to the [routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) page.

   <figure>
      <img src="https://github.com/user-attachments/assets/8a9beb45-2fb2-4988-943a-56603c2d666a">
      <br/><figcaption>Image: Route Editor with a filled-in route.</figcaption>
   </figure>
<br/>
<br/> 


