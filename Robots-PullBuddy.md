Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Robots](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots)->[PullBuddy](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots-PullBuddy)
## Summary
PullBuddy is an Automated Guided Vehicle or AGV. AGV's follow a magnetic tape or optical tape line and scan [Tags](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tags) as they travel. Tags for PullBuddy are RFID tags that it physically scans while traveling. PullBuddy gets commands from BotWay whenever a new tag is scanned. Commands can control PullBuddy's laser pattern, speed, pin and run actions like Holds, Jump Routes and Charging.
***

### Safety Features
<img align="right" width="30%" src="https://user-images.githubusercontent.com/90463213/160254610-56b0033e-e95a-4767-bfa6-403e377cbb6e.png">

PullBuddy features a 16 pattern programmable laser for detecting obstacles on the track. Each laser pattern has 3 zones, Warning 1, Warning 2, Safety Stop. When the Warning 1 zone is active PullBuddy will automatically slow to 2/3 speed. When Warning 2 zone is active PullBuddy will automatically slow to 1/3 speed. When the Safety Stop zone is active PullBuddy will come to a complete stop like an E-Stop.

PullBuddy also requires Commands to be sent from BotWay after each Tag Read. If BotWay is NOT running or if the Wireless Network is NOT working PullBuddy will stop running and alert users to the disconnect. This prevents PullBuddy from running past a Stop even when the network goes down. 
***
### Simple Setup
<img align="left" width="30%" src="https://user-images.githubusercontent.com/90463213/160254722-a5e1d7ac-e537-4237-bf24-3783a9a3f906.png">

PullBuddy is simple to configure for your specific application. Command programming for Route/Tag combinations is done via BotWay and can be edited on the fly. A new PullBuddy will need to be configured for the WiFi network and pointed to the MQTT Host Address. After that it will run right out of the box. Additional setup is required if the default laser patterns need to be changed to accommodate abnormal conditions for your application. Laser programming is done via [Keyence's programming tool](https://www.keyence.com/download/download/confirmation/?dlAssetId=AS_125139&dlSeriesId=WS_SR46099&dlModelId=&dlLangId=&dlLangType=en-GB). The manual for PullBuddy's laser is located [here](https://www.keyence.com/download/download/confirmation/?dlAssetId=AS_72276&dlSeriesId=WS_SR46099&dlModelId=&dlLangId=&dlLangType=en-GB)
***
### Adaptable and Modular Cart Attachment
<img align="right" width="30%" src="https://user-images.githubusercontent.com/90463213/160254777-7b645ba7-57ba-41f1-af48-ff11f326b2e1.png">

PullBuddy can pickup and drop off Carts and Load Handling Frames with its retractable Pin mechanism. With a towing capacity of 2000 lbs. at a rate of up to 200 Feet Per Minute. Custom carts can be manufactured to fit PullBuddy following our [LHF/Cart Specification Guide](). This guide explains the sizing and spacing of components for your LHF/Cart to properly mate with PullBuddy.

Additionally RGGI can manufacture Custom IIOT Carts that can be controlled via BotWay like our [Scissor Lift](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Scissor-Lift). Custom carts can have weight sensors, alignment detection, scissor lifts, part counting or other custom sensors and actuators for your application. All carts have a custom battery solution and wireless communication to make Tethering with traditional wire harnesses directly to a [Robot]() obsolete. Carts can freely attach and detach from PullBuddy on Command while still having sensor input and control through BotWay.
***










