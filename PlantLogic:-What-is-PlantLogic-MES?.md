Current Location: [RGR Products](https://github.com/ResgreenGroup/Botway-Documentation/wiki/RGR-Products)->[PlantLogic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/PlantLogic-Home)-> What is PlantLogic MES?

## Summary

This page describes PlantLogic MES and what it should be used for.

## What is PlantLogic?

PlantLogic is an MES produced by RGRobotix to be used for management of trigger logic. PlantLogic is a logic structure that takes in information from structures called roots, evaluates trigger logic in branches, then when a branch's logic evaluates to true, executes methods associated with structures called leafs.

When coordinating operations between multiple devices or resources, PLantLogic can be used as a centralized control protocol. Devices and resources can communicate with PlantLogic through a variety of means, including MQTT, API, OPC, and SQL. Information is fed to PlantLogic's datastore through data structures called roots. Users then create branches. Each branch has boolean logic associated with it; when a branch's logic evaluates to true, its associated leafs will execute. Leafs trigger updates in roots that they are linked to.

PlantLogic can be used in a variety of cases; 