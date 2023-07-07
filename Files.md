## Summary

BotWay can be customized and managed through a series of .xml files. A description of any files that do so can be found here.

***

* Data: Each folder in Data includes several .xml files that store information regarding specific aspects of BotWay. The admin can specify which folder in Data is to be the current data path for BotWay in  BotWay Properties.
    * ButtonData.xml: This stores all of the created button commands from BotWay. When an operator creates anything new from the "buttons" tab in edit mode in BotWay, the data for it can be found here. Each field in the button creation menu (top image) has an associated customizable line in the .xml file (bottom image). Shown below is an example created button and its associated data in buttonData.xml.

    Image: The button creation menu in BotWay Editor.
![Button Creator Screenshot](https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/bf9a9398-17ec-48c4-8ceb-614199125d5b)

    Image: Associated data in buttonData.xml.
![ButtonData Screenshot](https://github.com/ResgreenGroup/Botway-Documentation/assets/90463213/37982384-daae-4bd6-ae63-1abe9f67479b)

    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
    * 
* BotWay Properties: This file allows the operator to adjust several main properties about BotWay.
    * Many of the customizable features included in the BotWay Properties file can be accessed from the settings tab within BotWay
    * Allows the Admin to choose what file is used as the data path for BotWay. Each folder in Data can store its own triggers, button data, route data, job data, and more. Switching Data paths can allow for efficient housekeeping, preventing BotWay from being cluttered with too much information.
    * Allows Admin
* jobMonitor Properties
* LoraGateway Properties
* Monitor Properties
* VirtualAGV Properties
* VirtualDevice Properties
* Virtual StackLight Properties
