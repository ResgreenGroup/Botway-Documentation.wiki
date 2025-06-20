Current Location: [RGR Products](https://github.com/ResgreenGroup/Botway-Documentation/wiki/RGR-Products)->[PlantLogic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/PlantLogic-Home)-> What is PlantLogic MES?

## Summary

This page describes PlantLogic MES and what it should be used for.

## What is PlantLogic?

PlantLogic is an MES produced by RGRobotix to be used for management of trigger logic. PlantLogic takes in information from structures called roots, evaluates trigger logic in branches, then when a branch's logic evaluates to true, executes functions called leafs.

When coordinating operations between multiple devices or resources, PLantLogic can be used as a centralized control protocol. Devices and resources can communicate with PlantLogic through a variety of means, including file reading and writing, MQTT, API, OPC, and SQL. Information is fed to PlantLogic's datastore through data structures called roots. Users then create branches. Each branch has boolean logic associated with it; when a branch's logic evaluates to true, its associated leafs will execute. Leafs trigger updates in roots that they are linked to.

PlantLogic can be used in a variety of cases; some examples include error proofing during manufacturing, triggering job assignment to AGVs / AMRs, end-to-end traceability reports for safety concerns, or inventory management. PlantLogic can receive data from sensors, scanners, scales, cameras, thermometers, databases, and more. The user makes logic in branches; one branch could fire if temperature is too high, one could fire for a product being too heavy, one could fire for visible defects, one could fire for inventory dropping below a certain threshold, etc. When a branch fires, all of its associated leafs execute their defined functions. Leafs can trigger robot arms to move, AGVs to depart, reports to be written, databases to be updated, emails to be sent, POs to be created, and more. The possibilities when using PlantLogic are boundless. Use PlantLogic whenever communication between multiple steps of a process requires trigger logic. Contact RGRobotix Inc. for a quote by visiting our website [here.](https://www.rgrobotix.com/)

<figure>
<img src= "https://github.com/user-attachments/assets/7fe6e208-35ea-4592-856d-0d15a279b25c">
<br/><figcaption> Sample PlantLogic Project 
</figure>
<br/>