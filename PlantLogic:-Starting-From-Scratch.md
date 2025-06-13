Current Location: [RGR Products](https://github.com/ResgreenGroup/Botway-Documentation/wiki/RGR-Products)->[PlantLogic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/PlantLogic-Home)-> Starting From Scratch

## Summary

This page describes how to start up a new project in PlantLogic for first-time users. It includes directions for installing PlantLogic, what to do when the app is first opened, what each of the buttons do, how to make a root, branch, and leaf, all about the datastore, and example use cases.

## Install and New Project

When the application is received and launched for the first time, it will look like the image shown below.

<figure>
<img src= "https://github.com/user-attachments/assets/9d0b5c3e-2a69-408c-bc02-c65a5fe5e2b2">
<br/><figcaption> Figure 1: Blank PlantLogic Window 
</figure>
<br/>
<br/>

In the toolbar on the top left of the window, there are two options: settings and help. Help contains an information window about PlantLogic. The settings menu contains project management tools: new project, open project, save, save as, close project, and exit application. PlantLogic uses files with the extension .plt, a form of XML. Open the file menu and click on "new project." Specify the save location and project name. The file extension will populate with .plt by default. Save the project.

There is a row of buttons beneath the settings and help menus. 
- Run: switches to "stop" after it is pressed. Continuously runs the trigger logic. Data store will update, and branches will fire when their logic evaluates to true. Disables editing while running.
- Stop: Stops the trigger logic and enables editing.
- Save: Saves the project. Function is identical to the "save" button in the file menu.
- Add new branch: Creates a new branch. Enabled when not running and either main trunk, roots, or any branch is selected. Disabled otherwise.
- Add new root: Begins creation of a new root. Opens a window that allows for selection of root type. Can select MQTT, API, OPC, MySQL, File Write, or File Read root types. A description of the root may be added to explain what device or resource it interacts with. Press the "add" button to create the new root, or press "cancel" to abort root creation. Disabled when running or when a leaf is selected in the tree structure. Enabled otherwise.
- Add new leaf: Creates a new leaf. Enabled when a branch or leaf is selected and not running. Disabled otherwise.
- Show monitor: Opens a separate window that shows an event log for PlantLogic. Shows all datastore updates, error messages, and any important notifications for debugging or event handling.