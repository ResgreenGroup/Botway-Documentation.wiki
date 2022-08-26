Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Communication Standards](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards)

## Summary
All RGGI Software, [Accessories]() and [Robots]() are interconnected over a wireless network. In order for all of these different pieces to work together and integrate with Third Party Vendors, RGGI has 3 standards of communication outlined below. For more details on each communication standard visit it's specific page on the wiki. 
1. Everything on the network communicates using MQTT (Message Queueing Telemetry Transport) which is a type of publisher/subscriber communication system that works over standard TCP/IP. 
2. BotWay and its associated devices have a standard set of messages, topics that messages are sent to, and protocols to: keep alive, respond to triggers, report statuses, etc. 
3. Finally RGGI has built its communication standards on the existing standard of the [Mass-Robotics Interoperability Standard for AMRs.](https://github.com/ResgreenGroup/Botway-Documentation/files/9434500/AMR_Interop_Standard.pdf)
 
    * We did this in order to retain compatibility with any MRIS ready AMRs, add MQTT functionality, AGV support, Accessories support, which is not part of the base MRIS for AMRs.

Using MQTT, BotWay and the RGGI/MRIS protocol we have a robust, secure, expandable ecosystem that can work for any application.

***

### [MQTT (Message Queueing Telemetry Transport)](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards-MQTT)

***

### [BotWay Protocol](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards-BotWay)

***

### [RGGI and MRIS Protocols](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards-RGGI-MRIS)

***