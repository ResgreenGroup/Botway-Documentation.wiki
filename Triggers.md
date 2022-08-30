Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Triggers](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Triggers)

## Triggers

Triggers are a powerful tool in BotWay that allows for interaction with the world. They are conditional statements that can be used t cause an action to be taken; for instance, a Stacklight can be turned on when a vehicle arrives at a specified location. Data from devices, tags, time information, location information, and many more data elements can act as a condition to set off the trigger.

### How to Initialize a trigger

1. In the Toolbar of the Map Display, there is an "Edit Triggers" button. Clicking this will open a window called "Edit Triggers" that will display all created triggers and allow the user to create new triggers and delete or edit existing ones. In order to create a new trigger, click the "add" button in the top-left of the window. 

2. First, the condition needs to be established; after clicking "add" the cursor will move to the input line next to the test button. In this line, the user will need to script conditions for the new trigger to activate using standard JAVA logic. Triggers always evaluate the condition to "True" or "False." When the condition evaluates to "True" the trigger is set off and the actions associated with it are performed.

3. The test button can be used before finalizing the conditions in order to see their output. Real-time changes to the physical environment may change the evaluation of the condition, so testing multiple times may be necessary. Once the evaluation behaves as desired, the trigger can be saved by selecting the "save" button on the top of the window.

4. Now that the trigger is saved its condition and ID number should appear in the top half of the page in the first table. The next step is to select this trigger and press the "add" button on the lower half of the page. Each trigger can have one or more output actions associated with it. Once the "add" button is clicked the bottom-right table becomes editable. 

5. In the bottom-right table there are six fields that require user input and they may be different for each device type. The first field is a dropdown menu for the device ID that the trigger acts upon. The second field is the type of action that the trigger tells the device to perform. The next four fields are called Data 1-4 and this is where the actual changes in output are encoded. These fields do different things for different devices: for example, for the wireless Stacklight the first three Data fields are for RGB values between 0 and 255 and the fourth field is for blinking status, while for the Scissorlift cart, Data 1 requires a value between 0 and 100 that indicates what percent of its maximum height to raise its platform to while the fields Data 2-4 do nothing. For RGGI devices, a full description of usable values for these fields can be found on their accessories wiki page.

6. Once the action table is filled, click the "save" button on the toolbar in the middle of the page. Steps 4-6 can be repeated many times for each created trigger to instruct changes in multiple devices when the trigger is activated. When the trigger is triggered, the associated actions are carried out sequentially in the order of their creation.

***

### Trigger Examples and Use

***

### Trigger Limitations

When writing the conditions for the enactment of a trigger, placeholders called tokens are used as substitutes for any actual information needed at the time of evaluation but that is unknown when writing the condition: for example, if the time is needed for evaluating a condition then the token [Time] can be used. When the condition is evaluated, then "[time]" will be replaced with its actual timestamp in HH:MM:SS before it is evaluated according to the logic of the condition. Below is a table detailing the various tokens in BotWay, their outputs and some examples of their use.

| Tokens | Output type | Examples |
| ----------- | ------------ | ------------ |
| [TIME] | HH:mm:ss |  |
| [BotWay.Version] | VX.X.X |  |
| [JobQueue.Paused] | True, False |  |
| [JobQueue.Count] | Number |  |
| [ASAR.Status] | UNKNOWN, OK, EMPTY, FULL |  |
| [VID.Batt] | Number |  |
| [VID.Tag] | Text |  |
| [VID.Route] | Text |  |
| [VID.Speed] | Number |  |
| [VID.CommLoss] | True, False |  |
| [VID.Error] | NONE / UNKNOWN / E_STOP / BUMPER_STOP / TRACK_LOSS / PAYLOAD_ERROR / LOW_VOLTAGE / NO_CHARGE / NETWORK_LOSS / BOTWAY_LOSS / TAG_NOT_FOUND |  |
| [VID.Status] | IDLE \| NAVIGATING \| DISABLED \| OFFLINE \| CHARGING \| WAITING_HUMAN_EVENT \| WAITING_EXTERNAL_EVENT \| WAITING_INTERNAL_EVENT \| MANUAL_MODE |  |
| [VID.CycleStatus] | 0, 1 |  |
| [VID.MinCycleTime] | Number |  |
| [VID.MaxCycleTime] | Number |  |
| [VID.LastCycleTime] | Number |  |
| [VID.TotalCycleTime] | Number |  |
| [VID.ArrivalStatus] | UNKNOWN, NONE, ARRIVED, AT_TAG, DEPARTED |  |

