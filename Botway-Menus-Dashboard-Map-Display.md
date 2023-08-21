Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display)
### <a name="MapDisplay" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display">Map Display</a>
The Map Display shows the current map, all undocked [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) and allows access to most of the windows an operator will ever need. The Map Display is broken up into the following areas of interest:
* <a name="MapDisplayToolbar">Map Display Toolbar</a>
    * The Map Display Toolbar contains controls for creating, editing and deleting [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). It also contains access to the edit menus for [Buttons](), [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers), [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) and [Cycle Definitions](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles). Items on the toolbar are restricted to Admins only. In order to enable editing, click the "Edit" Button. While in edit mode, the toolbar will change as shown below:
    * Image: Run Mode
![BotWayMapMenuScreen](https://user-images.githubusercontent.com/90463213/203343822-37dfb276-ba31-498e-bdf9-05efb5948920.png)

    * Image: Edit Mode active
![BotWayMapMenuEditScreen](https://user-images.githubusercontent.com/90463213/203344493-488390a8-2bcb-4e46-ad1e-fc2ff157aa95.png)


        * Edit
            * The Edit button enables Edit Mode. When in edit mode, the Admin will be unable to send robots a "go" or a "set route" command from the menu accessed by right-clicking a robot tile. When you are in Edit Mode the button will change to "Save".
        * Cancel
            * The "Cancel" button removes any changes made while in Edit Mode and exits out of edit mode. 
        * Show Dock
            * The Show Dock checkbox shows or hides the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) dock. The Dock is located on the left side of the Map and holds any Tags not placed on the Map. The image below shows the "show dock" toggle in the selected state. This reveals the list shown on the left side of the map display. Whenever a new tag is created, it will appear in this dock first rather than appearing directly on the map display. In order to move a tag from the dock to the map display, left-click on the tag or tags to be displayed, then click the "undock" button. Any tags that are being moved to the map display for the first time will appear in the upper left corner of the map display. Any tag that has been on the display before, returned to the dock, and is being undocked for a second time will return to its previous position; however, this will only work until a new tag is added. Tags can be returned to the dock instead of being deleted as well. While the dock is displayed, left-click on the tag or tags to be returned to the dock, then left click the "Dock" button.


            Image: Tag Dock revealed

           
            ![Tag Dock RevealedV2](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a5891382-e2c0-46e3-8966-e20a5de804ab)


        * Zoom
            * The Zoom Selector changes the size of all tag icons and tag labels on the Map. Changing the Zoom does NOT affect the position of a Tag, only the size of the icon.
            
        Image: Zoom Selector
   
           
        ![Zoom Slider](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/47969915-9599-4ede-9055-a4dcaf08d27d)

        * Tags
            * The "Tags" button opens a dialog box to enter new tag numbers. Tags can be listed individually, comma separated or using multiple lines. This dialog box allows tags to be added or removed after the numbers have been entered.  example below:

            * Image: Window to add or remove tags

            
            ![Tags Window](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/6a44cfc4-d461-4c34-9bef-b122a3ed68e5)


        * Special Menus
            * There are 4 Edit buttons on the Map Display Toolbar. Each one opens a configuration dialog that allows for advanced modifications to workflow and metrics. For more information, visit the individual pages.

             Image: Special Menu Buttons

             ![BotWayMapMenuEditButtonsScreen](https://user-images.githubusercontent.com/90463213/203345585-cf873826-dbe5-4781-9710-bb25a6550986.png)
            
            * Edit Routes
                * Opens a table, similar in nature to a spreadsheet, that allows the user to change the composition of routes. The user can add or remove tags to a route or change the command sent from BotWay to a robot at a specific tag. Visit the [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) page for more specific information regarding route creation and usage.

            * Edit Buttons
                * Opens a table that allows the user to add or remove commands tied to specific physical or virtual buttons. These allow users to interact with BotWay without needing to be at the computer that runs it. Visit the [Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Edit-Buttons-Menu) page for more specific information on creating and using button commands.

            * Edit Triggers
                * Opens a table that allows the user to initialize or delete supplemental actions. Triggers are usually how devices interact with BotWay. This table allows the user to create a Boolean condition based on physical properties of a robot or the track it travels on; some properties that may be used include any robots arriving at a tag, robot traffic status, specific robot conditions, and more. The language used to create the conditions is Java. Every trigger ever created is stored and BotWay checks all of them when it evaluates triggers. When a condition is tripped, BotWay sends a command to a target vehicle or device. This command can be customized as well. Visit the [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers) Page for more specific information on creating and using triggers.
            * Edit Cycle Definitions
                * Opens a table that allows the user to declare or delete cycles. Cycles are used for data collection regarding time to complete a task, uptime percentage, and more. Cycles begin with a start tag and start route, and they end with an end tag and end route. This means that multiple routes and jobs can make up one cycle. The cycle metrics are tracked by robot and are accessed from the robot's status page. Visit the [Cycles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles) page for more specific information on creating and using cycles.
* Map Display Area
    * The Map Display Area shows the map, tags and currently active robots. The Map is a background image that tags are displayed over. Images of the form .jpg, .bitmap, and .png can be uploaded to BotWay. Tags are separate from the map image; the user does not need to label tags on their map image before they upload it. The Map image can be changed in the [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) menu while logged in as Admin.
        Image: Example Map Image. NOTE: This example has a white background. You can use a transparent background for your map.
        
        ![layout-3aWhiteBG Shadow](https://user-images.githubusercontent.com/90463213/160251411-9ddaf09c-bb5f-4225-960f-f8d2fafe2555.png)
    * Tags in the map display
        Tags may be created from the "Tags" button in edit mode, then added to the map from the tag dock. Once the tags are on the map image, they may be manipulated in several ways. Left-click and drag to move the tag around. Right-click a tag to change the location of its label text; the text cycles clockwise around the dot with each right-click. The color of the tag labels may be changed in the settings menu while logged in as an admin. A tag may be turned into a traffic stop by double clicking it, then double clicking any tags the user wishes to have right of way. Tags that have been turned into a traffic stop look like a grey octagon instead of a black dot. Tags may have a button associated with them. If this is the case, then the tag will display a small white dot inside of it. Robots will show up as red, green, or yellow  when at a tag depending on their status. The map updates every 5 seconds or whenever a change occurs.

Image: Map Display Area (No Active Vehicles)

![BW Map View Empty Shadow](https://user-images.githubusercontent.com/90463213/160256074-6f8a7805-bb56-43e5-9e05-f0ae87789b30.png)

Image: Map Display Area (Several Vehicles)

![BW Map View Full Shadow](https://user-images.githubusercontent.com/90463213/160256077-1de513ab-224c-43cc-9f55-ad8572f8feba.png)
<!--        * Docked Tags
            * When a new tag is created it automatically is placed in the dock.
            * To show the Dock you must be in Edit Mode and must toggle the "Show Dock" checkbox.
            * Tags are shrunk to save space in the Dock, but will grow to full size when placed on the map.
        * Active Tags
            * When a tag is placed on the map it becomes Active.
            * Active Tags can be placed anywhere on the Map by clicking and dragging them to the proper position.
            * You can change the location of the Tag text by right clicking on a Tag on the Map while in Edit Mode.
                * It will snap between the Top, Right, Bottom, Left sides with each right click.
                * The color of the Tag number text can be changed by Admin users in the [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings).
            * Traffic Tags are tags that have been turned into traffic stops and they have a different appearance than normal tags: they look like a large grey octagon rather than a small black dot.
            * Button Tags are tags that have a button attached to them; they have a small white dot inside them.
    * Active Robots
        * Active robots show up as green dots that move around the map. 
    * Icon Table-->