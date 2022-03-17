## What are Routes?
Routes represent a collection of Tags. A Tag can be used only once per route and must have a command linked to it. When an AGV or AMR arrives at a Tag location the current Route number is used to know which command to run. Commands vary by Robot and are set in the "routeData.xml" file in the Botway "data" folder. Below is a single route for a Pullbuddy AGV.
```
<route id="A1">
    <tag id="A2">
	<cmd>
	    <PullBuddy>{route:"A1",tag:"A2",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A4">
	<cmd>
	    <PullBuddy>{route:"A1",tag:"A4",tapeSide:"R",fScan:"0",rScan:"0",speed:"300",direction:"F",pin:"D",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A6">
	<cmd>
	    <PullBuddy>{route:"A1",tag:"A6",tapeSide:"L",fScan:"2",rScan:"0",speed:"300",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
    </tag>
    <tag id="A8">
	<cmd>
	    <PullBuddy>{route:"A1",tag:"A8",tapeSide:"L",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"N",value:"0"}</PullBuddy>
	</cmd>
     </tag>
     <tag id="A10">
	<cmd>
	    <PullBuddy>{route:"A1",tag:"A10",tapeSide:"R",fScan:"2",rScan:"0",speed:"275",direction:"F",pin:"U",action:"C",value:"10"}</PullBuddy>
	</cmd>
     </tag>
</route>

```

![324751](https://user-images.githubusercontent.com/73597118/158660490-20482ed3-a171-4d34-91c3-5084571937a4.png)