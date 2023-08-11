Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar)
## Summary
Botway's [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar) is located at the very TOP of the screen at all times. The Toolbar lets you select from [Files](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Files) and [Help](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Help).

Image:

![ToolBar New](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a35c9990-228a-4bad-886f-f6416f9a88c8)

***

### <a name="Files">Files</a>
Files contains access to the Login Menu/Logout Button and the Settings Menu. When logging in, there are 3 different access levels: monitor, operator, and admin. Each access level has its own password. The Login menu will change to Logout when you are logged in.

Image: 

![Login](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/62ee5089-e8a2-464a-a65d-6eb697b37ba4)

Image: While Logged In

![File Logged in](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/3306c431-952e-49da-a77b-818110ecbd8a)

Image: While Logged Out

![File Logged out](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/2573b1c8-b019-41f1-9b35-29e6122c13b8)

### How to Change the Access Level Passwords
View our tutorial here: [Setting Access Level Passwords](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-BotWay-Initial-Configuration#AccessLevels)

### [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings)
The [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) menu is accessed under [Files](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Files) in the [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar). You can only access [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) while logged in as Admin. The [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings) menu lets you edit the following:
- [Logo Image](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Logo-Image)
- [Map Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Map-Image)
- [Job Queue Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Job-Queue-Settings)
- [Monitor Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Monitor-Settings)
- [Log Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Log-Settings)
- [Login Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Login-Settings)

Image:

![Settings](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/3b707107-451e-43a4-8c66-21e386af5b01)



***

### <a name="Help">Help</a>

![Help Menu New](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/6761b845-a90e-4350-b326-d46c1cba301e)

Help contains access to the About Page, a link to the Wiki, and the monitor window. The "About BotWay" option opens a window that contains the BotWay version number and a link to RGGI's website. The "BotWay Wiki" option takes you to this wiki's homepage. The monitor option opens a separate window that contains the monitor. The Monitor is a debugging tool and shows all currently connected devices and robots. It contains the following:
- Robot and Device Info
- Message Board

Image: Monitor window

![Monitor](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/1704978c-9e10-425a-a5fc-ee3454a824bf)

The monitor window shows a staggering amount of information including, but not limited to:
- any clients connected to BotWay.
- Information in the botWayProperties.xml file like heartbeat rate, comms loss time and trigger check rate, usually in ms.
- The host that BotWay connects to.
- The topics that BotWay subscribes to.
- Which archives information is being written to.
- Which route data is published.
- Any communications between BotWay and its clients including statusReports, Heartbeats, and more.

The monitor can be customized with the toggles on the top of its message board to show or hide messages of a given type, denoted by the two characters between the timestamp and the message as well as next to the toggles themselves. The Monitor can also filter out all communications between itself and all but a single client by selecting a client in the list of all connected clients, then clicking the "filter" toggle. The monitor also has a feature to halt all messages by clicking the "pause" toggle. Messages will resume when the pause toggle is selected again. Finally, it has a built in feature to wipe away all the text in the message board and a built in copy button.

***

<!--### <a name="DisplayTabBar">Display Tab Bar</a>
The Display Tab Bar controls which display is currently active. Displays take up the rest of the Botway window except for the [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar). There are currently 2 Display Tabs. The [Monitor](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Monitor) and [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) tabs are selectable and when clicked will change the window layout.

Image: Monitor Selected

![BW Monitor Select Shadow](https://user-images.githubusercontent.com/90463213/160255511-92171742-3e9f-468a-ba82-f80a8ba68c81.png)

Image: Dashboard Selected

![BW Dashboard Select Shadow](https://user-images.githubusercontent.com/90463213/160255553-e418137b-2fb9-4af6-a19a-9d4532904672.png)
***-->