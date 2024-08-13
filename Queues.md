Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->Queues

## Summary
Job queues are the way BotWay distributes jobs to robots. A job is a requested route to be executed by the next available robot. When a job is added to a queue, BotWay gives the job to a robot that is waiting at one of the queue's stations. Stations are tags; when robots are held at stations, BotWay distributes a job from the station's associated queue. When a robot receives a job, its route changes and it will either embark immediately, or it will wait in a "Staged" mode until an external source sets the job to "active." 

## Making Queues
Queues can be added, removed, or modified from the "Queues" menu. Log in as Admin, then click "Edit," click "Options," then click"Queues" from the dropdown menu. This opens a dialogue window to interact with queues, shown below. The Queue Configuration Dialogue window is split in half. The top half is called "Queues" and the bottom half is called "Stations." The Queues half allows for creating, modifying, and deleting queues. These actions are associated with the "Add," "Edit," and "Remove" buttons along the top of the section. 

<figure>
<img src= "https://github.com/user-attachments/assets/4b6f253a-892a-4acb-847b-5d0589a6a253">
<br/><figcaption> Figure 1: Queue Configuration dialogue window
</figure>
<br/>
<br/>

1. **"Add:"** The "Add" button will enable the two fields on the right side of the Queues section. Fill in the name of the queue in the "Name" field, then select how jobs will be distributed from the "Type" dropdown menu. "List" mode distributes jobs to the first available station in the order they are listed; a station is available if a robot is held at it. "Random" type will distribute jobs randomly among available stations. "RR"(Round Robin) type queues give robots priority based on how recently they took a job; when a robot receives a job, it moves to the bottom of the priority list. To finalize the new queue, click the "Save" button.

2. **"Remove:"** The "Remove" button is disabled until an existing queue is selected from the list on the left side of the window. Selecting a queue and clicking "Remove" will open a confirmation window to verify deletion. Click "Yes" and the queue will be deleted. 

3. **"Edit:"** Select a queue and press the "Edit" Button to change its name or its list type, then press save in the toolbar at the top of the dialogue window.

4. **"Cancel:"** The "Cancel" button is used to erase a queue in the process of being created; after the "Add" button has been clicked, press the "Cancel" button to exit out of queue creation without saving changes.

The "Stations" half of the dialogue window allows for assignment of stations to each queue. A queue can have multiple stations associated with it, and a tag can be a station for multiple queues. 

1. **"Add:"** Select a queue from the top half of the dialogue window to display its stations in the bottom half of the window. For a new queue this lower window will be empty. Click the "Add" button to enable the fields on the right side of the "Stations" section. Enter the name of the tag and the return route in the associated fields. BotWay uses return routes to send robots from wherever a job is completed back to the station to take another job.

2. **"Edit:"** Select a queue, then select a station in the "Stations" window, then click the "Edit" button to change the tag name or return route. Finally, click "Save" in the toolbar of the "Stations" section.

3. **"Remove:"** Select a queue, then a station, then the "Remove" button in the "stations" toolbar to remove a station. A confirmation window will appear to verify deletion.

4. **"Priority:"** Select a queue, then a station, then click the "Priority" button to switch the positions of the selected station and the station above it. This changes the order in which BotWay checks station availability when distributing jobs.

5. **"Cancel:"** The "Cancel" button is used to erase a station in the process of being created; after the "Add" button has been clicked, press the "Cancel" button to exit out of station creation without saving changes.

## Using Queues

Using a queue requires jobs to be defined. This is done in the Buttons menu. Creating a job using a button is described [Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Buttons). When making a Job Add button, a target queue must be selected. When this button is pressed, it will instruct BotWay to add a job to the target queue. For a description of the Job Queues in the BotWay dashboard, click [Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue).



