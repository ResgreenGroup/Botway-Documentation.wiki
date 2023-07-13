<!--Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Error-Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Error-Log)
## Summary
In BotWay versions 2.5.0 or later, the error log has been removed. Instead, errors may be found in the status log as their own column. The Error Log shows recent error messages from the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) from the [Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles); the number of lines in the error log can be changed in the setting menu and the log can be access by double-clicking the robot tile. The Error Log display area is broken up into the follow areas of interest:
* Error Report Table
    * ID
       * Count of the Error messages received since the robot first connected to BotWay
    * Time
        * The time the Error Report was received in the format MMDDYYYY-THH:MM:SS    
    * Vehicle
        * The Robot display name for the Robot that sent the Error Report.
    * Cycle
        * The current [Cycle](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles) number the Robot is on for metrics
    * Tag
        * The current [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) number the Robot at the time Error Report was received.
    * Route
        * The current [Route](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) number the Robot at the time Error Report was received.
    * Battery
        * The current Voltage of the Robot at the time Error Report was received.
    * Error
        * Recorded reason that the Robot registered an Error

Image: Error Log Example

![BW Error Log Shadow](https://user-images.githubusercontent.com/90463213/160257282-da948ced-344a-42e6-8786-43579c6e4a13.png)-->