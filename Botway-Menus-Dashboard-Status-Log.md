Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Status Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Status-Log)
### <a name="StatusLog" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Status-Log">Status Log</a>
The [Status Log](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Map-Status-Log) shows the last X Status Reports from the currently selected [Robot](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) from the [Robot Tiles](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Robot-Tiles); the number of lines in the status log can be changed in the settings menu and the status log can be accessed by double-clicking the robot tile. The Status Log display area is broken up into the following areas of interest:
* Status Report Table
    * ID
        * Is a count of the Status Report messages since BotWay got it's first connection from the Robot after BotWay starts.
    * Time
        * The time the Status Report was received in the format MMDDYYYY-THH:MM:SS
    * Vehicle
        * The Robot display name for the Robot that sent the Status Report.
    * Job
        * The job number associated with the actions the robot performed
    * Route
        * The current [Route](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) number the Robot at the time Status Report was received.
    * Tag
        * The current [Tag](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) number the Robot at the time Status Report was received.
    * Battery
        * The current Voltage of the Robot at the time Status Report was received.
    * Status
        * Represents the current [Operational State]() of the Robot at the time Status Report was received.
    * Error
        * Lists any error associated with the status report. This replaces the error log in BotWay versions 2.5.0 or later.

Image: Example Status Log

![RobotLogs](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/ba624788-4e08-4688-b2fe-b80956d174fb)
