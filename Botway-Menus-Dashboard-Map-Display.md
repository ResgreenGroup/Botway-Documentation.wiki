Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Map Display](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display)

### <a name="MapDisplay" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Display">Map Display</a>
The Map Display shows the path map, [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags), Robot labels, traffic status, job queue, and an information banner.

## <a name="MapDisplayToolbar">Map Display Toolbar</a>

The Map Display Toolbar contains controls for creating, editing and deleting [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags). It also contains access to the edit menus for [Buttons](), [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers), [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) and [Cycle Definitions](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles). Items on the toolbar are restricted to Admins only. In order to enable editing, click the "Edit" Button. While in edit mode, the toolbar will change as shown below:

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203343822-37dfb276-ba31-498e-bdf9-05efb5948920.png">
      <br/><figcaption>Image: Run Mode.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203344493-488390a8-2bcb-4e46-ad1e-fc2ff157aa95.png">
      <br/><figcaption>Image: Edit Mode</figcaption>
   </figure>
   <br/>
   <br/>

   * The Edit button enables Edit Mode. While in edit mode all other toolbar buttons are enabled and the "Edit" button will change to "Save".
<br> While in Edit Mode the user will **be unable to send robots a "go" or a "set route"** command from the menu accessed by right-clicking a robot tile.
   * The "Cancel" button removes any changes made while in Edit Mode and exits out of edit mode. 
   * The "Show Dock" checkbox shows or hides the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) dock. The Dock is located on the left side of the Map and holds any Tags not placed on the Map. The image below shows the "Show Dock" toggle in the selected state. This reveals the list shown on the left side of the map display. 

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a5891382-e2c0-46e3-8966-e20a5de804ab">
      <br/><figcaption>Image: Tag Dock revealed</figcaption>
   </figure>
<br/>
<br/>

   * The Zoom Selector changes the size of all tag icons and tag labels on the Map. Changing the Zoom does NOT affect the position of a Tag, only the size of the icon and its label.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/47969915-9599-4ede-9055-a4dcaf08d27d">
      <br/><figcaption>Image: Zoom Selector</figcaption>
   </figure>
   <br/>
   <br/> 
        
   * The "Tags" button opens a dialog window that allows the user to enter a list of tag IDs to be Added or Removed. Tags can be listed individually on a single line with white-space (space, tab... etc) or a comma separating them, or spaced on multiple lines. This dialog window allows tags to be added or removed after the numbers have been entered. The image below shows an example of the Tags dialog window.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/6a44cfc4-d461-4c34-9bef-b122a3ed68e5">
      <br/><figcaption>Image: Window to add or remove tags</figcaption>
   </figure>
   <br/>
   <br/> 

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/203345585-cf873826-dbe5-4781-9710-bb25a6550986.png">
      <br/><figcaption>Image: Edit Buttons</figcaption>
   </figure>
   <br/>
   <br/> 

   * "Routes" opens a table, similar in nature to a spreadsheet, that allows the user to change the composition of routes. The user can add or remove tags to a route or change the command sent from BotWay to a robot at a specific tag. Visit the [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) page for more specific information regarding route creation and usage.
  
   * "Buttons" opens a dialog window that allows the user to add or remove commands tied to physical or virtual buttons. Buttons allow users to interact with BotWay from remote locations along the route. Among other actions, buttons can be used for requesting and releasing a Robot, and for adding jobs to the Job Queue. Visit the [Buttons](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Edit-Buttons-Menu) page for more specific information on creating and using button commands.

   * "Triggers" Opens a dialog window that allows the user to initialize supplemental actions. Triggers are usually how devices interact with BotWay. This window allows the user to create a Boolean expression based on conditions and properties BotWay tracks. Some conditions that may be used include: a robot arriving at a tag, a robot's traffic status, specific robot conditions, and more. Once configured, all triggers are evaluated every time BotWay checks triggers conditions. When a condition is TRUE, BotWay sends the Action Commands to the target Client (Robot or Device). Visit the [Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers) Page for more specific information on creating and using triggers.

   * "Cycle" Opens a dialog window that allows the user to declare or delete cycles. Cycles are used for data collection regarding time to complete a task, uptime percentage, and more. Cycles begin with a start tag and start route, and they end with an end tag and end route. This means that multiple routes and jobs can make up one cycle. The cycle metrics are tracked by robot and are accessed from the robot's status page. Visit the [Cycles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles) page for more specific information on creating and using cycles.

## Map Display Area

   * The Map Display Area shows the map, tags and currently active robots. The Map is a background image that tags are displayed over. Images of the form .jpg, .bitmap, and .png can be uploaded to BotWay. The recommended size of images used for maps is 1250 X 700. Tags are separate from the map image; the user does not need to label tags on their map image before they upload it. The Map image can be changed in the [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) window while logged in as Admin.
     
   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/160251411-9ddaf09c-bb5f-4225-960f-f8d2fafe2555.png">
      <br/><figcaption>Image: Example Map Image. This example image has a white background, but images with transparent backgrounds may be used instead.</figcaption>
   </figure>
   <br/>
   <br/> 
   
* Tags in the map display

Tags may be created from the "Tags" button in edit mode. Once the tags are on the map image, they may be manipulated in several ways. Left-click and drag to move the tag around. When the mouse is over a tag, the tag will display its bounding box. The tag can then be moved using the arrow keys. Right-click a tag to change the location of its label text; the text cycles clockwise around the dot with each right-click. The color of the tag labels may be changed in the settings dialog. A tag may be turned into a traffic stop by double clicking it, then double clicking any tags the user wishes to have right of way over it. Tags that have been turned into a traffic stop look like a grey octagon instead of a black dot. Tags may have a button associated with them. If this is the case, then the tag will show a white ring inscribed in it. Tags will show up as red, green, or yellow depending the status of the Robot at that tag.

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/160256074-6f8a7805-bb56-43e5-9e05-f0ae87789b30.png">
      <br/><figcaption>Image: Map Display Area (No Active Vehicles)</figcaption>
   </figure>
   <br/>
   <br/> 

   <figure>
      <img src="https://user-images.githubusercontent.com/90463213/160256077-1de513ab-224c-43cc-9f55-ad8572f8feba.png">
      <br/><figcaption>Image: Map Display Area (Several Vehicles)</figcaption>
   </figure>
   <br/>
   <br/> 