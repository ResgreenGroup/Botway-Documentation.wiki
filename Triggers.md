Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers)

## Triggers

Triggers are a powerful tool in BotWay that allows for interaction with the world. They are conditional statements that can be used t cause an action to be taken; for instance, a Stacklight can be turned on when a vehicle arrives at a specified location. Data from devices, tags, time information, location information, and many more data elements can act as a condition to set off the trigger.

### <a name= "How-to-Initialize-a-Trigger" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers">How to Initialize a Trigger</a>

1. In the Toolbar of the Map Display, there is an "Edit Triggers" button. Clicking this will open a window called "Edit Triggers" that will display all created triggers and allow the user to create new triggers and delete or edit existing ones. In order to create a new trigger, click the "add" button in the top-left of the window. 

2. First, the condition needs to be established; after clicking "add" the cursor will move to the input line next to the test button. In this line, the user will need to script conditions for the new trigger to activate using standard JAVA logic. Triggers always evaluate the condition to "True" or "False." When the condition evaluates to "True" the trigger is set off and the actions associated with it are performed. Usable Conditional operators are shown in the table below.

3. The test button can be used before finalizing the conditions in order to see their output. Real-time changes to the physical environment may change the evaluation of the condition, so testing multiple times may be necessary. Once the evaluation behaves as desired, the trigger can be saved by selecting the "save" button on the top of the window.

4. Now that the trigger is saved its condition and ID number should appear in the top half of the page in the first table. The next step is to select this trigger and press the "add" button on the lower half of the page. Each trigger can have one or more output actions associated with it. Once the "add" button is clicked the bottom-right table becomes editable. 

5. In the bottom-right table there are six fields that require user input and they may be different for each device type. The first field is a dropdown menu for the device ID that the trigger acts upon. The second field is the type of action that the trigger tells the device to perform. The next four fields are called Data 1-4 and this is where the actual changes in output are encoded. These fields do different things for different devices: for example, for the wireless Stacklight the first three Data fields are for RGB values between 0 and 255 and the fourth field is for blinking status, while for the Scissorlift cart, Data 1 requires a value between 0 and 100 that indicates what percent of its maximum height to raise its platform to while the fields Data 2-4 do nothing. For RGGI devices, a full description of usable values for these fields can be found on their accessories wiki page.

6. Once the action table is filled, click the "save" button on the toolbar in the middle of the page. Steps 4-6 can be repeated many times for each created trigger to instruct changes in multiple devices when the trigger is activated. When the trigger is triggered, the associated actions are carried out sequentially in the order of their creation.

### Trigger Logic Operators

| Operator | Description | Example | Evaluation |
| ------ | ------ | ------ | ------ |
| == | Is Equal to | 1 == 2 | false |
| > | Is Greater Than | 1 > 2 | false |
| < | Is Less Than | 1 < 2 | true |
| >= | Is Greater Than or Equal To | 1 >= 2 | false |
| <= | Is Less Than or Equal To | 1 <= 2 | true |
| && | Logical AND |  (4 > 3) && (3 <= -5) | false |
| \|\| | Logical OR | (4 > 3) \|\| (3 <= -5) | true |
| ! | Logical NOT | !true | false |

### Trigger Math Operators

| Operator | Description | Example | Evaluation |
| ------ | ------ | ------ | ------ |
| + | Addition | 1 + 2 | 3|
| - | Subtraction | 10 - 4 | 7|
| / | Division | 6 / 5 | 1.2 |
| % | Modulo -- remainder| 5 % 2 | 1|

### Trigger Tokens

When writing the conditions for a trigger, placeholders, called tokens, can be used as substitutes for any actual information needed at the time of evaluation but that is unknown when writing the condition. Tokens are delimited by double percent symbols.  For example, if robot V1's route is needed for a trigger, the token %%R.V1.Route%% can be used. When the trigger is evaluated, the token, %%R.V1.Route%%, will be replaced with the actual route robot V1 is on at that time. The expression is then evaluated according to the logic of the trigger. 

To distinguish similar tokens, such as a robot with name "120" from a tag with name "120", a collection identifier can be used. These ids precede the name and are, currently, limited to: R for robot, T for tag.  If no collection id is used, BotWay will assume the name refers to a robot. If no robot with that name is found, BotWay will check for a tag of the same name.  Therefore, if any robots and tags have the same name, it is recommended to use collection ids to prevent trigger confusion.

### Robot Tokens

| Tokens | Output Type | Notes | Example Output |
| ----------- | ------------ | ------------ | ------------ |
| %%R.V1.Batt%% | Number | Battery Voltage. | 22.9 |
| %%R.V1.Tag%% | Text | Outputs the Tag that the vehicle is at. | A55 |
| %%R.V1.Route%% | Text | Outputs the route that the vehicle is on. | B1 |
| %%R.V1.Speed%% | Number | Outputs vehicle speed in meters per second or percentage of maximum speed.| 2 |
| %%R.V1.CommLoss%% | True, False | Outputs "true" if the vehicle is not communicating with BotWay and "false" otherwise | false |
| %%R.V1.Error%% | NONE / UNKNOWN / E_STOP / BUMPER_STOP / TRACK_LOSS / PAYLOAD_ERROR / LOW_VOLTAGE / NO_CHARGE / NETWORK_LOSS / BOTWAY_LOSS / TAG_NOT_FOUND | Outputs the type of error when inquired. The abbreviations for all listed errors are enumerated in this table. | E_STOP |
| %%R.V1.Status%% | IDLE / NAVIGATING / DISABLED / OFFLINE / CHARGING / WAITING_HUMAN_EVENT / WAITING_EXTERNAL_EVENT / WAITING_INTERNAL_EVENT / MANUAL_MODE | Outputs vehicle condition. Abbreviations for all available statuses are enumerated in this table. | WAITING |
| %%R.V1.CycleStatus%% | 0, 1 | Outputs "1" if a [cycle](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Cycles) is in process and outputs "0" otherwise. | 1 |
| %%R.V1.MinCycleTime%% | Number | Outputs smallest time to complete a cycle in HH:MM:SS | 00:02:13 |
| %%R.V1.MaxCycleTime%% | Number | Outputs longest time to complete a cycle in HH:MM:SS | 00:27:08 |
| %%R.V1.LastCycleTime%% | Number | Outputs time taken to complete most recent cycle in HH:MM:SS | 00:15:51 |
| %%R.V1.TotalCycleTime%% | Number | Outputs total amount of time spent running cycles in HH:MM:SS | 02:09:11 |
| %%R.V1.ArrivalStatus%% | UNKNOWN, NONE, ARRIVED, AT_TAG, DEPARTED | Outputs arrival/departure status of vehicle. | AT_TAG |

### Tag Tokens

| Tokens | Output Type | Notes | Example Output |
| ----------- | ------------ | ------------ | ------------ |
| %%T.145.IsOccupied%% | True, False | Indicates whether or not a robot is at the tag | true |
| %%T.145.Vehicle%% | Text | Outputs the name of the robot that this tag. | V12 |
| %%T.145.Route%% | Text | Outputs the route of the robot that is at this tag. | B1 |
| %%T.145.TrafficStatus%% | UNOCCUPIED, OCCUPIED, LOCKED, WAITING | Outputs traffic status the tag. | WAITING |


### Miscellaneous Tokens:

| Tokens | Output Type | Notes | Example Output |
| ----------- | ------------ | ------------ | ------------ |
| %%TIME%% | HH:mm:ss | Outputs timestamp in 24 hour clock with format Hours : Minutes : seconds  | 18:15:22 |
| %%BotWay.Version%% | VX.X.X | Outputs BotWay Version. | V2.4.34 |
| %%JobQueue.Paused%% | True, False | Outputs true if the job queue is paused and false otherwise | true |
| %%JobQueue.Count%% | Number | Outputs the number of queued jobs. | 21 |
| %%ASAR.Status%% | UNKNOWN, OK, EMPTY, FULL | Outputs state of storage spots for staging of material. Refer to [ASAR wiki page]() for what ASAR is. | EMPTY |

***

### Trigger Examples and Use

***
