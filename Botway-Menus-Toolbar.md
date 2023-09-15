Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar)
## Summary
Botway's [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar) is located at the very TOP of the screen at all times. The Toolbar contains the [Files](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Files) menu and the [Help](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar#Help) menu.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/a35c9990-228a-4bad-886f-f6416f9a88c8">
      <br/><figcaption>Image: BotWay Toolbar.</figcaption>
   </figure>
<br/>
<br/>

***

### <a name="Files">Files</a>
Files contains Login/Logout, Settings, and Exit. 

When logging in, there are 2 different access levels: Operator and Admin. Each access level has its own password. The Login menu will change to Logout while the user is logged in. When logged out the access level is set to Monitor

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/62ee5089-e8a2-464a-a65d-6eb697b37ba4">
      <br/><figcaption>Image: Password Input Window.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/3306c431-952e-49da-a77b-818110ecbd8a">
      <br/><figcaption>Image: While Logged In.</figcaption>
   </figure>
<br/>
<br/>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/2573b1c8-b019-41f1-9b35-29e6122c13b8">
      <br/><figcaption>Image: While Logged Out.</figcaption>
   </figure>
<br/>
<br/>

### How to Change the Access Level Passwords
View our tutorial here: [Setting Access Level Passwords](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-BotWay-Initial-Configuration#AccessLevels)

### [Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings)
The Settings menu is accessed under the "Files" menu in the [Toolbar](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Toolbar). The settings menu can only be accessed while logged in as Admin and it allows the following items to be edited.
- [Logo Image](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Logo-Image)
- [Map Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Map-Image)
- [Job Queue Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Job-Queue-Settings)
- [Monitor Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Monitor-Settings)
- [Log Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Log-Settings)
- [Login Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Settings#Login-Settings)

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/f319fa09-1406-46ff-b047-c6edf6e7301b">
      <br/><figcaption>Image: Settings menu.</figcaption>
   </figure>
<br/>
<br/>

*** 

### <a name="Help">Help</a>

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/6761b845-a90e-4350-b326-d46c1cba301e">
   </figure>
<br/>
<br/>

Help contains access to the About Page, a link to the Wiki, and the monitor window. The "About BotWay" option opens a window that contains the BotWay version number and a link to RGGI's website. The "BotWay Wiki" option takes the user to this wiki's homepage. The monitor option opens a separate window that contains the monitor. The Monitor is a debugging tool and shows all currently connected devices and robots. It contains the following:
- Robot and Device Info
- Message Board

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/1704978c-9e10-425a-a5fc-ee3454a824bf">
      <br/><figcaption>Image: Monitor window.</figcaption>
   </figure>
<br/>
<br/>

The monitor window shows information on BotWay and Client communications including, but not limited to:
- any clients connected to BotWay.
- Information on BotWay startup parameters like heartbeat rate, comms loss time and trigger check rate... etc.
- The host that BotWay connects to.
- The topics that BotWay subscribes to.
- Which archive actions are being performed.
- Which route data is published.
- Any communications between BotWay and its clients including Status Reports, Heartbeats, and more.

The monitor can be customized with the toggles on the top of its message board to show or hide messages of a given type, denoted by the two characters between the timestamp and the message as well as next to the toggles themselves. The Monitor can be filter based on a client by selecting a client in the list of all connected clients, then clicking the "filter" toggle. The monitor also has a feature to halt all messages by clicking the "pause" toggle. Messages will resume when the pause toggle is selected again. Finally, it has a "Clear" button to clear the monitor and a "Copy" button to copy the entire contents to the clipboard.
