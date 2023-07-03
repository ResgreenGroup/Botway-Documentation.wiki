Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Accessories](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories)->[Edit Buttons Menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Edit-Buttons-Menu)

## Summary
The "Edit Buttons" button on the toolbar allows for accessories to become associated with tags and actually 

## Editing Through BotWay

![Routes2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/956e9388-37d3-4545-9c81-2710ee497de6)

After logging in, click the "Edit" Button and then hit the Buttons button to display the edit menu for buttons.
A list of Buttons you can currently make is as follows:

* Job Add

![JobAdd](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7a5e19ee-cf8c-444c-95ec-39cfc1c7dcd8)

* Job Complete

![JobComplete](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/9dd81122-ee49-401d-ba1c-f53cac8a984e)

* Job Pause

![JobPause](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/889c3ebe-73be-4f1c-a163-35ed92466a8a)

* Job Release

![JobRelease](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/28c1c892-0755-4ce7-b212-caa6025b1310)

* Job Resume

![JobResume](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/bb4e65c7-50e8-4ded-bac4-64aba21403c1)

* Job Stop All

![JobStopAll](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/0c66cd36-c45c-4b68-afa2-ed23d720d566)

* Job Trigger

![JobTrigger](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/941f2527-227e-4661-87ad-56e359a384d5)

* Job Status

![JobStatus](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/22ffc2b6-e316-4de0-94a8-e43744396b13)

![RouteEditor](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/e5727888-728a-423d-87b7-11a96c1b52ec)

* Within the editor, the user may navigate to the desired cell by using standard keyboard and mouse inputs. To edit a cell, start typing in the selected cell. When editing cells, the cell will be displayed in yellow to indicated that it is being edited. 

* The "Insert Above" and "Insert Below" buttons will insert a single blank line above or below the current line. Inserted lines will require valid values for all columns in order to save; otherwise, the editor will display errors and prevent saving. 

* When pressing the Remove Row Button, the selected rows will be grayed out and no longer editable. Removed rows will be deleted after hitting the Save Button. Data will only be allowed to be saved if changes were made and no errors are present. 

* Errors are shown in the status bar at the bottom of the window; additionally, they will be colored light pink. Specific information about the error may be displayed by hovering over the light pink colored cell to display a message detailing the error.  

## Manually Adding (XML)
Below is a single route for a Pullbuddy AGV. The Route Name is 1A and it has 5 tags A2, A4, A6, A8 and A10.
```
<route id="1A">
    <tag id="A2">
	<cmd>
	    <PullBuddy jump="R1">{route:"1A",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"} 
            </PullBuddy>
	</cmd>
    </tag>
    <tag id="A4">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A4",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A6">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A6",tapeSide:"L",fScan:"2",rScan:"0",speed:"300",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A8">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A8",tapeSide:"L",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
     </tag>
     <tag id="A10">
	<cmd>
	    <PullBuddy>{route:"1A",tag:"A10",tapeSide:"R",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"C",value:"10"}</PullBuddy>
	</cmd>
     </tag>
</route>

```