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
 
The MQTT root can be made to publish to the MQTT broker as well, but that is a property of Leafs. Reference the "Leafs" section of this wiki for instructions on publishing to the MQTT broker.

### API root

The API root is used to communicate between PlantLogic and an external API. Create a new root and select the API option, then click "Add." Specify the port that communications will go through, and that is all that needs to be done for the API root; the "Last Sent" and "Last Received" fields will populate on their own and cannot be interacted with. Click save in the settings toolbar to finalize the root. This root needs no additional customization. This root relies on API leafs; the leafs contain the URL for external API calls and direct the root to make the calls. Reference the "API Leaf" section of the wiki for instructions on making external API calls. In addition, Plantlogic has its own API that can get values from the datastore or write values to the datastore. Reference the "Leafs" section of this wiki for instructions about performing an external API call.

### OPC root

PlantLogic is not sold with an OPC server; the OPC server must already be present in order to use the OPC root. The OPC root is used to communicate with external OPC servers. Create a new root, select the OPC root type, then click "Add." Fill in the Host field with the OPC server address, fill in the port field with the port of the server that is being contacted, fill in the client ID with the name that PlantLogic will publish to the OPC server under, and fill in the poll rate with the highest possible time that will still capture the desired data. Click the "Add" button in the "Details" toolbar, then fill in the "Tag" field with the topic or subtopic from the OPC server that is to be captured. Just like with the MQTT root, if a selected topic has several subtopics or several pieces of data, all of them will be added to the datastore. Finally, click the "Save" button in the "Details" toolbar, then click the "Save" button in the "Settings" toolbar. The "Items" field will populate with all tags associated with the OPC root and each root can be associated with several tags. Best practice is one root per server port. The root can now listen to the OPC server and fill the datastore with information. The OPC root can also publish to the OPC server. This is done using OPC leafs. Reference the "Leafs" section of this wiki for instructions to publish to OPC servers.

### MySQL root

SQL roots listen to and publish to databases. SQL databases are not sold with PlantLogic. Click on the "add root" button in the main toolbar, select the MySQL type, then select "Add." Fill out the "Connection" field with a valid server connection string. Click [here](https://www.connectionstrings.com) to see a list of valid connection string formats. Fill in the poll rate with the largest amount of time (in milliseconds) possible that will still catch changes in the data. <placeholder for statement field>. Last, click "Save" in the settings toolbar. Best practice is one root per database. PlantLogic can now listen to SQL databases and publish changes to them. In order to publish, PlantLogic needs a leaf linked to the SQL root. See the "Leafs" section of this wiki for instructions on publishing to a database using a leaf. 

### File Read root

File read roots can only read files with the formats json, xml, or csv.

### File Write root

