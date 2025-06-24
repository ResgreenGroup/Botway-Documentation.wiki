Current Location: [RGR Products](https://github.com/ResgreenGroup/Botway-Documentation/wiki/RGR-Products)->[PlantLogic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/PlantLogic-Home)-> Roots, Branches, and Leafs

## Summary

This page describes the main structure of PlantLogic. PlantLogic's input and output data structures are called roots. Roots read from and write to the datastore. Once data is in the datastore, it can be used in comparisons for the trigger logic in the branches. Branches do not need to be associated with a root. When the condition associated with a branch evaluates to true, all the leafs on that branch will execute.  Branches have toggleable options that allow for rising edge logic and continue-on-fail. Leafs must be associated with a root; each leaf can only be associated with one root, but one root can be used by multiple leafs. Leafs cause keys in the datastore to be modified through their linked roots.

## Roots

Roots are data structures responsible for listening to external resources and updating the datastore. Any communication that occurs from PlantLogic to another device or resource must go through a root. There are 6 types of roots: MQTT, OPC, API, SQL, File Read, and File Write.

### MQTT Root

These roots listen to topics hosted by an MQTT broker. PlantLogic is not sold with an MQTT broker. Click on the "Create New Root" button in the main toolbar, then select an MQTT root type and click "Add." When creating a new MQTT root, PlantLogic should look like figure 1 below.

<figure>
<img src= "https://github.com/user-attachments/assets/637d1973-e32b-402e-8687-9e1e43885434">
<br/><figcaption> Figure 1: New MQTT root in sample PlantLogic Project. 
</figure>
<br/>
<br/>

Fill in the Host field with the MQTT IP address. Fill in the Port field with the channel that communications will come through. Fill in the client ID field with the name that PlantLogic will publish to the MQTT broker under. Go down to the details field and press the "add" button. Fill in the Topic field with the topic pathway, then press the "Save" button in the details section. A root can subscribe to multiple topics. When subscribing to a topic, all subtopics will be displayed. All of the MQTT topics that PlantLogic's MQTT root subscribes to will appear in the "Items" section. Click the "Save" button at the top of the "Settings" section. The MQTT root will now listen to all topics supplied to it and fill the datastore with label-value pairs. The label will be the topic path and the value will be whatever is published to the broker under that topic path. Best practice is to have one MQTT root per port. 
 
The MQTT root can be made to publish to the MQTT broker as well, but that is a property of Leafs. Reference the "MQTT Leaf" section of this wiki for instructions on publishing to the MQTT broker.

### API root
