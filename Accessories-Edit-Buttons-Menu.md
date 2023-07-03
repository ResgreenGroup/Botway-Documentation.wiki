Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Accessories](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories)->[Edit Buttons Menu](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Edit-Buttons-Menu)

## Summary
The "Edit Buttons" button on the toolbar allows for accessories to become associated with tags and actually 

## Editing Through BotWay

![Buttons](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/7c89c9f4-c3f0-4c0b-a348-314c86948216)

After logging in, click the "Edit" Button and then hit the Buttons button to display the edit menu for buttons.

![ButtonsMenu](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/af4cf5f3-b92b-455e-9656-c7a5ded6f076)

* Within the editor, When creating a button one must choose a type, ButtonId and Number. This is true across all button types.

* Many types of buttons may be created and each of which will have its own unique function and list of parameters it requires.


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