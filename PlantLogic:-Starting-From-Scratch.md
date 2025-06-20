Current Location: [RGR Products](https://github.com/ResgreenGroup/Botway-Documentation/wiki/RGR-Products)->[PlantLogic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/PlantLogic-Home)-> Starting From Scratch

## Summary

This page describes how to start up a new project in PlantLogic for first-time users. It includes directions for installing PlantLogic, what to do when the app is first opened, what each of the buttons do, how to make a root, branch, and leaf, all about the datastore, and example use cases.

## Install and New Project

When the application is received and launched for the first time, it will look like the image shown below.

<figure>
<img src= "https://github.com/user-attachments/assets/e2a0ac6d-01c1-45a2-a374-2cbc5c2c178a">
<br/><figcaption> Figure 1: Blank PlantLogic Window. Version numbers may differ. 
</figure>
<br/>


<br/>

## Window Layout

In the menu bar on the top left of the window, there are two options: settings and help. Help contains an information window about PlantLogic. The settings menu contains project management tools: "new project," "open project," "save," "save as," "close project," and "exit application." PlantLogic uses files with the extension .plt (PlantLogic Template), a form of XML. Open the file menu and click on "new project." Specify the save location and project name. The file extension will populate with .plt by default. Save the project. When a new project has been created a trunk will be created, a section for roots will form under the trunk, and the system time will appear in the datastore. The PLantLogic window will look like the following figure:

<figure>
<img src= "https://github.com/user-attachments/assets/30f0b906-6fb4-422a-b99b-1bb6a534dc76">
<br/><figcaption> Figure 2: New PlantLogic Project. 
</figure>
<br/>

There is a row of buttons beneath the settings and help menus. 
- Run: Starts the project. Switches to "stop" after it is pressed. Continuously runs the trigger logic. Data store will update, and branches will fire when their logic evaluates to true. Disables editing once pressed.
- Stop: Stops project. Ceases trigger logic checking and enables editing.
- Save: Saves the project. Function is identical to the "save" button in the file menu.
- Add new branch: Creates a new branch. Enabled when not running and either main trunk, roots, or any branch is selected. Disabled otherwise.
- Add new root: Begins creation of a new root. Opens a window that allows for selection of root type. Can select MQTT, API, OPC, MySQL, File Write, or File Read root types. A description of the root may be added to explain what device or resource it interacts with. Press the "add" button to create the new root, or press "cancel" to abort root creation. Disabled when running or when a leaf is selected in the tree structure. Enabled otherwise.
- Add new leaf: Creates a new leaf. Enabled when not running and a branch or leaf is selected. Disabled otherwise.
- Show monitor: Opens a separate window that shows an event log for PlantLogic. Shows all datastore updates, error messages, and any important notifications for debugging or event handling.

The left side of the window has two sections. The top section shows the plant structure, and the bottom section shows the datastore. The plant structure section shows the structure of any created trigger logic. Roots are kept at the bottom, and leafs are associated with branches above the roots. Roots are the data input and output structures. Branches are the trigger logic; They contain the boolean condition statements that trigger entry into the branch when true. Leafs are output functions. Each leaf is associated with a root. When the trigger logic of a branch fires, all the leafs in a branch execute. This section is the directory for all created roots, branches and leafs. While PlantLogic is in the "run" state, any root, branch, or leaf that is updated will flash blue. 

The datastore is a section that holds key-value pairs. Any resource that roots interact with will appear here.  While PlantLogic is in the "run" state, any row that is updated will flash blue. The datastore cannot be directly interacted with.

The right side of the window is reserved for modifications of roots, branches, and leafs. When one is created or edited, the right side of the window fills with appropriate information and allows for creation, editing, or deletion of its properties.

## Creating a root

-  MQTT root: The right side of the screen will show three sections: Settings, Items, and Details. 
- 
- 
-
-
