Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Communication Standards](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards)->[BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Communication-Standards-BotWay)
## Summary

Standard operating procedure for BotWay is as follows:

1. BotWay starts up and connects to the MQTT broker.
2. BotWay subscribes to the identityReport topic.
    * When BotWay starts, it will connect to the MQTT broker and subscribe to the identityReport topic.  This topic is published by each robot or device that wants to connect to BotWay.
3. Robot/Device connects to the MQTT broker.
    * BotWay will use an action topic to send heartbeat and control commands to devices under its supervision.  All devices connected to BotWay should subscribe to their own action topic.  BotWay will send periodic heartbeat, “HB”, action messages every 5 seconds by default.  All robots shall respond to the “HB” action with a statusReport message.  
The full topic name for each device’s action topic will be prefixed by that device’s robotModel & robotSerialNumber.
5. BotWay receives an identityReport message, registers the robot/device and subscribes to its statusReport topic.
    * Once BotWay receives an identityReport from a robot, BotWay will register the robot and subscribe to that robot’s statusReport topic.  The statusReport topic is used to provide status and state information to BotWay. All robots will send a statusReport whenever a significant event occurs (such as an error). Additionally, all robots shall send a statusReport upon receiving a “heartbeat” message from BotWay. The full topic name for each robot’s statusReport will be prefixed by that robot’s robotModel & robotSerialNumber. 
    * All devices shall send a statusReport upon receiving a “heartbeat” message from BotWay. Additionally, devices shall send a statusReport whenever a significant event occurs, such as a button press. To distinguish statusReport types, the device will use operationalState = “Signaling” when a signal event has occurred. To confirm that BotWay has received a “Signaling” message, BotWay will send an “Ack” action message after receiving the “Signaling” statusReport. If the device does not receive an “Ack” from BotWay after sending a “Signaling” message, the device should resend the message. The full topic name for each device’s statusReport will be prefixed by that device’s deviceType & deviceSerialNumber. 
6. BotWay begins publishing heartbeat action messages to each connected robot/device.
7. Each robot/device replies to the heartbeat with a statusReport message.
8. BotWay processes the statusReport message and updates all affected logic.