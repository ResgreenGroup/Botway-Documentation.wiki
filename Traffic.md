Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[BotWay Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Traffic Status](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Traffic-Status)->[Traffic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic)
## Summary
BotWay [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) can be transformed into a Traffic Stop with a few simple clicks. Traffic occurs when multiple robots have their paths of travel intersect. In situations where 2 AGVs meet without traffic, they may become gridlocked or bumper stopped. A traffic stop is a Tag that has special status in BotWay and aids in smooth operation of multiple vehicles. When an operator creates a traffic stop in BotWay, they must create a list of dependent tags called a locklist. This list is added to the traffic status display.  When a Robot arrives at a traffic stop, BotWay will stop the robot and check every tag in the locklist associated with that traffic stop. If there is a robot located at any tag on the locklist, then the robot stopped at the traffic stop will be prevented from proceeding until there are no tags in the locklist with robots at them. 

### <a name="Creating a New Traffic Stop" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic">Creating a new Traffic Stop</a>
* You can create Traffic Stops by double-clicking on any active [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) on the map while in Edit Mode.
* If you want a robot to stop at a traffic stop, then the command for that tag must have a "Y" as the action. This is done in the route editor.
* When a Tag is in Traffic Mode the Tag number is highlighted Blue. It will be red if your version of BotWay is 2.5.0 or later..
* To exit Traffic Mode you double-click, again, on the original Tag that started Traffic Mode.
* Below is a Step-by-Step example of creating a new Traffic Group
    * Double-click on the Tag that you want to become a Traffic Stop.
                
    Image: Entering Traffic Mode for a Tag
![BWMapTrafficStart Shadow](https://user-images.githubusercontent.com/90463213/160252677-dc9ecd81-c8cd-40f7-a4aa-31a2d26a6a73.png)

    * Double-click on any Tags that are to be in the Locklist for the highlighted Blue Tag. These tags will show their Tag in a highlighted Yellow. They will be blue if your version of BotWay is 2.5.0 or later..
                
    Image: Add a [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) to the Locklist
    ![BW Traffic Add Shadow](https://user-images.githubusercontent.com/90463213/160253038-0783b137-b6bd-41e7-be5c-29d6bb0668c9.png)
           
    * Double-click on the highlighted Blue (Red in 2.5.0 or later) Tag again to complete the assignment. This will exit Traffic Mode and remove the highlights.

    Image: Exit Traffic Mode and see the New Traffic Stop
    ![BW traffic New Shadow](https://user-images.githubusercontent.com/90463213/160253120-e0394efe-69b1-494a-92b8-f3f09115e2ac.png)
           
    Image: Traffic Status showing a new Traffic Stop

    ![BW Traffic Status New Example Shadow](https://user-images.githubusercontent.com/90463213/160253299-124e8bc6-1f6a-44d4-b58b-35ee490bb764.png)
***
Below is an example of the Traffic process with 2 AGVs:

1. AGV1 is at Tag 100. AGV2 is arriving at Tag 200. 
    * Tags 100 and 200 are just before a merge point of two different paths.
    * Tag 200 is a trafic stop and its Locklist includes Tag number 100.
    * NOTE: Any Tag that is a Traffic Stop must have a Route Command of Yield (Y) for Traffic to work properly.
2. BotWay checks if a Locklist exists for Tag 200.
3. If a Locklist exists BotWay checks the Tag numbers in the Locklist.
4. Tag 100 is in Tag 200's Locklist.
5. AGV2 will remain Holding/Stopped until cleared to "Go" by BotWay
6. AGV1 arrives at it's next location and Tag 100 is clear of all Robots
5. BotWay sends a GO Command to AGV2.
6. Repeat every-time Any AGV arrives at Tag 200.
### Checking Traffic <a name="CheckingTraffic">Status</a>
 * The current status of Traffic can be seen in 2 different ways.
    1. Individual **Traffic Stop**
        * To view the current status of an individual **Traffic Stop** look at it's icon on the [Map Display].
        * There are 4 different states the **Traffic Stop** can have.
            * Traffic Empty
                * If there is NOT a [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) at the Traffic Stop the [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) icon will be "Empty" as shown in the image below.
                * Image:
                
                ![TrafficLightOff](https://user-images.githubusercontent.com/90460540/159683081-e726ff7a-a7d8-43d6-9c3b-aac32c4455f9.png)

            * Traffic Clear
                * If there is a Robot at the **Traffic Stop** and there are NOT other Robots at any dependent Tags the icon will be "Green" as shown in the image below.
                * Image:
                
                ![TrafficLightGreen](https://user-images.githubusercontent.com/90460540/159683571-c95549aa-cdb2-407b-8a99-aaecbe113dae.png)

            * Traffic Warning
                * If there is a Robot at the **Traffic Stop**, but it is "Waiting" at the Tag the icon will be "Yellow" as shown in the image below.
                * Image:
                
                ![TrafficLightYellow](https://user-images.githubusercontent.com/90460540/159683978-3d22792d-7dfe-4797-91f3-4414cc73e752.png)

            * Traffic Stopped
                * If there is a Robot at the **Traffic Stop** and another Robot at any dependent Tags the icon will be "Red" as shown in the image below.
                * Image:
                
                ![TrafficLightRed](https://user-images.githubusercontent.com/90460540/159684117-c175a410-6242-4c70-ab5a-c25fa5467b69.png)

    2. All Traffic Stops
        * All Traffic Stops are shown in the [Traffic Status](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Traffic-Status) area of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard).
        * There are 4 states here as well that directly correspond to the individual **Traffic Stops** icon colors.
        * The Tag number in the first column of the table is the Traffic Stop.
        * Additional columns in that same row are used to list the dependent Tags that form the Locklist.
                
        Image: The Traffic Status Table

    ![BW Traffic Status New Example Shadow](https://user-images.githubusercontent.com/90463213/160253299-124e8bc6-1f6a-44d4-b58b-35ee490bb764.png)
***