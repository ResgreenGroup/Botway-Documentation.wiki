Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)
## Summary
The [Dashboard Tab](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) contains the Map, Status Logs, Error Logs, Job Queue, Traffic Status and more. Most users will use the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) for everything they need to do in Botway. When [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) is selected from the [Display Tab Bar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus---Toolbar#DisplayTabBar) the layout of the main window in Botway will change to [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) mode.

Image:

![BW Dashboard](https://user-images.githubusercontent.com/90460540/158880675-5dc67d2d-1de9-4695-8a10-4f71191de467.PNG)

***

### <a name="StatusBar">Status Bar</a>
The Status Bar resides at the top of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) display. It shows the following information for the currently selected [Robot](#) in [Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#RobotTiles):
* Command Buttons
    * Go
    * Stop
    * Set Route
    * Take Offline
* Robot Info
    * Robot ID Number
    * Communication Method
    * First Communication
    * Last Communication
    * Battery Minimum
* Cycle Info
    * Cycles Completed
    * Cycle Total Time
    * Cycle Time Minimum
    * Cycle Time Maximum
    * Cycle Time Average
    * Error Time Total
    * Charge Time Total
    * Travel Time Total
    * Stopped Time Total

Image: 

![BW Status Bar](https://user-images.githubusercontent.com/90460540/158882094-b96cedd4-3a5b-4625-b76b-737e6c847fcb.PNG)
***

### <a name="RobotTiles">Robot Tiles</a>
Every Robot connected to Botway will have a Tile on the left side of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard). Tiles show basic status about the robot at a glance. Tiles are selectable. The currently selected tile also controls the data source for the [Status Bar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#StatusBar), [Status Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#StatusLog) and [Error Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard#ErrorLog). 

Image: Robot Tiles

![BW Robot Tiles](https://user-images.githubusercontent.com/90460540/158883862-709a5c51-5b21-4dbe-9a5f-fc5b13cacc37.PNG)

Tiles show the Robot ID number, current Tag number, current Route number, current voltage and the current State of the Robot.

Image: Robot Tile Diagram

![BW Robot Tile Single](https://user-images.githubusercontent.com/90460540/158884147-7165b228-061c-4de3-87e0-a589af92077a.PNG)
***

### <a name="MapDisplay">Map Display</a>
The [Map Display](#) shows the current map, all undocked [Tags](#) and allows access to most of the windows an operator will ever need. The [Map Display](#) is broken up into the follow areas of interest:
* Map Display Toolbar
    * The Map Display Toolbar contains controls for creating, editing and deleting [Tags](#). It also contains access to the edit menus for [Buttons](#), [Triggers](#) and [Cycle Definitions](#). Items on the toolbar are restricted to Admins only. In order to enable editing you must click the [Edit Button](). When you enter edit mode the toolbar will change as shown below:
    * Image: Edit Mode NOT active
    ![BW Map Toolbar NonEdit](https://user-images.githubusercontent.com/90460540/159035618-d38d68af-a199-45a7-9457-67de20145e6e.PNG)

    * Image: Edit Mode active
    ![BW Map Toolbar Edit](https://user-images.githubusercontent.com/90460540/159035693-0499881a-f690-48cf-aa01-ee9c174c0020.PNG)

        * Edit
            * The Edit button enables Edit Mode while on the [Map Display](#).
            * When you are in Edit Mode the button will change to "Save".
            * The Edit button will be "Greyed-Out" unless you are logged in as Admin.
        * Cancel
            * The Cancel button removes any changes you made while in Edit Mode. 
            * This is normally "Greyed-Out" unless you are currently in Edit Mode.
        * Show Dock
            * The Show Dock checkbox shows or hides the [Tag](#) dock. 
            * The Dock is located on the left side of the Map and holds any [Tags](#) not placed on the [Map](#).
            * Image: Show Dock Checkbox

            ![BW Show Dock](https://user-images.githubusercontent.com/90460540/159041565-a36a01b3-d9f7-4842-bd3d-b083fbf15e6e.PNG)
            * This is normally "Greyed-Out" unless you are currently in Edit Mode.
        * Zoom
            * The Zoom Selector changes the size of all [Tag](#) icons on the [Map](#). 
            * Changing the Zoom does NOT affect the position of a [Tag](#), only the size of the icon.
            * Image: Zoom Selector

            ![BW Zoom Selector](https://user-images.githubusercontent.com/90460540/159041642-272812f2-6e46-4c91-bdb4-5962b68eaf80.PNG)
            * This is normally "Greyed-Out" unless you are currently in Edit Mode.
        * Add Tags
            * The Add Tags button opens a dialog box to enter new [Tag](#) numbers. 
            * [Tags](#) can be added individually, comma separated or using multiple lines. Example Below:
            * Image: Adding Tags Example

            ![BW Add Tag](https://user-images.githubusercontent.com/90460540/159040751-c15f7d8d-35a6-48ae-b418-ebbfbae281b0.PNG)
            * This is normally "Greyed-Out" unless you are currently in Edit Mode.
        * Remove Tags
            * The Remove Tags button opens a dialog box to enter [Tag](#) numbers to remove. 
            * [Tags](#) can be removed individually, comma separated or using multiple lines. Example Below:
            * Image: Removing Tags Example

            ![BW Remove Tags](https://user-images.githubusercontent.com/90460540/159041841-0a4ea3ae-e5db-4948-8700-ad94412b9484.PNG)
            * This is normally "Greyed-Out" unless you are currently in Edit Mode.
        * Special Menus
            * There are 3 buttons at the far right of the [Map Display Toolbar](#). Each one opens a configuration menu that is too detailed to show here. For more information visit the individual pages for each one shown below:
            * Image: Special Menu Buttons

            ![BW Edit Buttons](https://user-images.githubusercontent.com/90460540/159042325-34c96ca2-d90f-47e4-8180-e1b7f34a4e4e.PNG)
            * Edit Buttons
                * Edit [Buttons](#) opens the [Button Configuration Menu](#).
                * More information about the [Button Configuration Menu](#) is available on it's specific page.
                * This is normally "Greyed-Out" unless you are currently in Edit Mode.
            * Edit Triggers
                * Edit [Triggers](#) opens the [Trigger Configuration Menu](#).
                * More information about the [Trigger Configuration Menu](#) is available on it's specific page.
                * This is normally "Greyed-Out" unless you are currently in Edit Mode.
            * Edit Cycle Definitions
                * Edit [Cycle Definitions](#) opens the [Cycle Configuration Menu](#).
                * More information about the [Cycle Configuration Menu](#) is available on it's specific page.
                * This is normally "Greyed-Out" unless you are currently in Edit Mode.
* Map Display Area
    * The [Map Display Area](#) contains the [Map](#), [Tags](#) and currently active [Robots](#) that are at a visible [Tag](#). There is more information about each part of the [Map Display](#) below:
    * Map
        * The [Map](#) is a background image that [Tags](#) are displayed over.
        * Your [Map](#) should be an accurate representation of your floor layout from a top-down perspective.
            * View a guide [here](#) on how to create a map from an existing blueprint.
            * View a guide [here](#) on how to create a map from scratch.
        * You can change the [Map](#) image in [Settings](#) while logged in as Admin.
        * Image: Example Map Image. NOTE: This example has a white background. You can use a transparent background for your map.
        
        ![layout-3aWhiteBG](https://user-images.githubusercontent.com/73597118/158663554-abdd87a1-fbaf-4536-bc5a-fb2e0227f44c.png)
    * Tags
        * Docked Tags
            * When a new [Tag](#) is created it automatically is placed in the [Dock](#).
            * To show the [Dock](#) you must be in Edit Mode and must toggle the [Show Dock Checkbox](#).
            * [Tags](#) are shrunk to save space in the [Dock](#), but will grow to full size when placed outside of the [Dock](#).
        * Active Tags
            * When a [Tag](#) is placed on the [Map](#) it becomes Active.
            * Active [Tags](#) can be placed anywhere on the [Map](#) by clicking and dragging them to the proper position.
            * You can change the location of the [Tag](#) text by right clicking on a [Tag](#) on the [Map](#) while in Edit Mode.
                * It will snap between the Top, Right, Bottom, Left sides with each right click.
                * The color of the [Tag](#) number text can be changed by Admin users in the [Settings](#) menu.
        * Traffic Tags
            * You can create [Traffic Stops](#) by double clicking on any active [Tag](#) on the map while in Edit Mode.
            * When a [Tag](#) is in Traffic Mode the [Tag](#) number is highlighted Blue.
            * To exit Traffic Mode you single-click on the original [Tag](#) that started Traffic Mode.
            * Below is a Step-by-Step example of creating a new [Traffic Group](#)
                * Double-click on the [Tag](#) that you want to become a [Traffic Stop](#).
                
                Image: Entering Traffic Mode for a [Tag](#)

                ![BW Map Traffic Start](https://user-images.githubusercontent.com/90460540/159091962-32ce8055-b443-4d15-859b-f5a8952fba06.PNG)
                * Single-click on any [Tags](#) that the original [Tag](#) will check for controlling the new [Traffic Stop](#).
                
                Image: Add a [Tag](#) to the [Locklist](#)

                ![BW Traffic Add](https://user-images.githubusercontent.com/90460540/159091973-adedc819-bbb9-4271-bf68-6f592eb70226.PNG)
                * Single-click on the original [Tag](#) to exit Traffic Mode.
                
                Image: Exit Traffic Mode and see the New Traffic Stop

                ![BW traffic New](https://user-images.githubusercontent.com/90460540/159091984-d31b1bc6-7ffc-4dd4-8d7b-1de9bac41006.PNG)
                * You can see the new [Traffic Stop](#) in the [Traffic Status](#) area of the Dashboard.
                
                Image: Traffic Status showing a new [Traffic Stop](#)

                ![BW Traffic Status New Example](https://user-images.githubusercontent.com/90460540/159092108-9c26fe61-2590-4182-a188-a78b659217b0.PNG)
    * Active Robots
    * Traffic Status
    * Icon Table

Image: Map Display Area (No Active Vehicles)

![BW Map View Empty](https://user-images.githubusercontent.com/90460540/159028976-709ae1b3-6738-4614-82ff-70b8bf4530f3.PNG)

Image: Map Display Area (Several Vehicles)

![BW Map View Full](https://user-images.githubusercontent.com/90460540/159029459-4c03c99c-b88e-4640-bdfd-7b2a834eb904.PNG)
***

### <a name="StatusLog">Status Log</a>
***

### <a name="ErrorLog">Error Log</a>
***

### <a name="Job Queue">Job Queue</a>
***

### <a name="ASAR">Automated Storage and Retrieval</a>
***

### <a name="TrafficStatus">Traffic Status</a>
***