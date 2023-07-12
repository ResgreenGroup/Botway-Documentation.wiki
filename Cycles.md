Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->[Cycles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles)

## Summary
Cycles are pairs of tags used to collect performance metrics for robots. A cycle is defined by the user as starting on a particular route and tag and ending on a particular route and tag. When the robot crosses the first tag in the cycle while on the appropriate route, it begins updating cycle information and continues to do so until it passes the end tag while on the end route. This counts as completing one cycle. BotWay will compute and display the following:
* Number of cycles completed
* Total time spent on completing cycles
* Minimum cycle time
* Maximum cycle time
* Average time per cycle
* total amount of time spent not working due to errors
* Total amount of time spent not working due to being charged
* Amount of time spent in transit
* Amount of time spent halted

## Creating a Cycle

1. In the Toolbar of the map display, enter editing mode by clicking the "edit" button on the left side of the toolbar.
2. On the right side of the toolbar, click the "Edit Cycle Defs" button to open a new menu called "Cycle Definitions" to create cycles.
3. Click the "add" button on the top right of the Cycle Definitions menu.
4. Fill in the 5 fields required to create the new Cycle: Cycle ID in the form of a number must be typed in while the other four fields may be filled out using a dropdown menu containing all available routes and tags. After these are filled in, click the "Save" button on the top of the Cycles Definition menu. This may be repeated to create many new cycles. Once creation is finished, click the "Done" button on the bottom of the Cycles Definition menu.

## Using Cycles

Any robot may complete a cycle after it has been defined. After a cycle is defined, Metrics about it may be viewed by clicking on the robot tile of any robot that is following the route defined to be a cycle. Once the tile is clicked, the cycle metrics and time information can be seen in the display above the toolbar. The cycle metrics update upon cycle completion while the time totals update every five seconds. Each robot does not differentiate between different cycles; as long as a series of tags has been defined to be a cycle and a given robot passes over it, its cycle metrics will be updated. In BotWay version 2.5.0 or later, the cycle information is removed from the status display. Instead, to view information about each robot's cycle data, open the robot's status log by right clicking on its robot tile and selecting "Show Logs." 

