Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display)
### <a name="MapDisplay" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display">Map Display</a>
The Map Display shows the current map, all undocked [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) and allows access to most of the windows an operator will ever need. The Map Display is broken up into the following areas of interest:
* <a name="MapDisplayToolbar">Map Display Toolbar</a>
    * The Map Display Toolbar contains controls for creating, editing and deleting [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). It also contains access to the edit menus for [Buttons](*), [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers) and [Cycle Definitions](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles). Items on the toolbar are restricted to Admins only. In order to enable editing you must click the "Edit" Button. While in edit mode, the toolbar will change as shown below:
    * Image: Edit Mode NOT active
    ![BW Map Toolbar NonEdit Shadow](https://user-images.githubusercontent.com/90463213/160256493-ab642c1f-f50e-4fa5-ac07-81c10e9f31a2.png)

    * Image: Edit Mode active
    ![BW Map Toolbar Edit Shadow](https://user-images.githubusercontent.com/90463213/160256514-abff3fc7-df11-4180-aabb-a422b2331f37.png)

        * Edit
            * The Edit button enables Edit Mode.
            * The "Go" and "Set Route" buttons on the status display will not be clickable when in edit mode.
            * When you are in Edit Mode the button will change to "Save".
            * The Edit button will be "Greyed-Out" unless you are logged in as Admin.
        * Cancel
            * The "Cancel" button removes any changes made while in Edit Mode and exits out of edit mode. 
            * This is "Greyed-Out" unless the user is currently in Edit Mode.
        * Show Dock
            * The Show Dock checkbox shows or hides the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) dock. 
            * The Dock is located on the left side of the Map and holds any Tags not placed on the Map.
            * Image: Show Dock Checkbox

            
             ![BW Show Dock Shadow](https://user-images.githubusercontent.com/90463213/160256628-661b115b-d790-40c9-88c4-2d645faceece.png)

            * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
        * Zoom
            * The Zoom Selector changes the size of all tag icons on the Map. It does not increase the size of the tag ID. 
            * Changing the Zoom does NOT affect the position of a Tag, only the size of the icon.
            * Image: Zoom Selector
   
            ![BW Zoom Selector Shadow](https://user-images.githubusercontent.com/90463213/160256684-104b2810-0a41-419f-99f1-7aabed966ca2.png)
            * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
        * Add Tags
            * The "Add Tags" button opens a dialog box to enter new tag numbers. 
            * Tags can be added individually, comma separated or using multiple lines. example below:
            * Image: Adding Tags Example

            
            ![BW Add Tag Shadow](https://user-images.githubusercontent.com/90463213/160256770-f156183f-f39c-424e-a12f-02c45a59a55e.png)
            * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
        * Remove Tags
            * The "Remove Tags" button opens a dialog box to enter tag numbers to remove. 
            * Tags can be removed individually, comma separated or using multiple lines. example below:
            * Image: Removing Tags Example

            
            ![BW Remove Tags Shadow](https://user-images.githubusercontent.com/90463213/160256854-26b95d56-eb15-4403-90ab-b8d6eaf9b3b3.png)
            * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
        * Special Menus
            * There are 3 buttons at the far right of the Map Display Toolbar. Each one opens a configuration menu that allows for advanced modifications to workflow and metrics. For more information visit the individual pages for each one.
             Image: Special Menu Buttons

            
            ![BW Edit Buttons Shadow](https://user-images.githubusercontent.com/90463213/160256951-cc91acd4-9d57-4490-96d2-ab517a1ab06d.png)
            * Edit Buttons
                * Edit Buttons opens the [Button Configuration Menu](#).
                * More information about the Button Configuration Menu is available on it's specific page.
                * This is normally "Greyed-Out" unless you are currently in Edit Mode.
            * Edit Triggers
                * The "Edit Triggers" button opens the Trigger Configuration Menu.
                * Instructions for creating and editing triggers are available on the [Triggers Page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers).
                * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
            * Edit Cycle Definitions
                * Edit Cycle Definitions opens the Cycle Configuration Menu.
                * Instructions for creating and using cycles are on the [Cycles page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles).
                * This is normally "Greyed-Out" unless the user is currently in Edit Mode.
* Map Display Area
    * The Map Display Area shows the map, tags and currently active robots :
    * Map
        * The Map is a background image that tags are displayed over.
        * Your Map should be an accurate representation of your floor layout from a top-down perspective.
            * View a guide [here](#) on how to create a map from an existing blueprint.
            * View a guide [here](#) on how to create a map from scratch.
        * You can change the Map image in [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) while logged in as Admin.
        * Image: Example Map Image. NOTE: This example has a white background. You can use a transparent background for your map.
        
        ![layout-3aWhiteBG Shadow](https://user-images.githubusercontent.com/90463213/160251411-9ddaf09c-bb5f-4225-960f-f8d2fafe2555.png)
    * Tags
        * Docked Tags
            * When a new tag is created it automatically is placed in the dock.
            * To show the Dock you must be in Edit Mode and must toggle the "Show Dock" checkbox.
            * Tags are shrunk to save space in the Dock, but will grow to full size when placed on the map.
        * Active Tags
            * When a tag is placed on the map it becomes Active.
            * Active Tags can be placed anywhere on the Map by clicking and dragging them to the proper position.
            * You can change the location of the Tag text by right clicking on a Tag on the Map while in Edit Mode.
                * It will snap between the Top, Right, Bottom, Left sides with each right click.
                * The color of the Tag number text can be changed by Admin users in the [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings).
            * Traffic Tags are tags that have been turned into traffic stops and they have a different appearance than normal tags: they look like a large grey circle rather than a small black dot.
            * Button Tags are tags that have a button attached to them; they have a small white dot inside them.
    * Active Robots
        * Active robots show up as green dots that move around the map. the map updates every 5 seconds or whenever a change occurs.
    * Traffic Status
        * The traffic status table shows a list of tags that have been turned into traffic stops. It is shown in the bottom right of the screen under the job queue. The first column shows the traffic stop and each cell located to the right of the traffic stop shows a dependent tag. When a robot arrives at a traffic stop it checks all dependent tags sequentially from left to right on the traffic status table. 
    * Icon Table
    * Job Queue
        * The job queue allows users to add, remove and change jobs in a list. A full description of the job queue can be found on its [wiki page](). The job queue is located on the top-right of the display area nd it can also be paused by pressing the pause button on the top right of the job queue.

Image: Map Display Area (No Active Vehicles)

![BW Map View Empty Shadow](https://user-images.githubusercontent.com/90463213/160256074-6f8a7805-bb56-43e5-9e05-f0ae87789b30.png)

Image: Map Display Area (Several Vehicles)

![BW Map View Full Shadow](https://user-images.githubusercontent.com/90463213/160256077-1de513ab-224c-43cc-9f55-ad8572f8feba.png)