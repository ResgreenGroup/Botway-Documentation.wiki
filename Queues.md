Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->Queues

## Summary
Job queues are the way BotWay distributes jobs to robots. When a job is added to a queue, BotWay gives the job to a robot that is waiting at one of the queue's stations. Stations are tags that, when robots are held at them, allows BotWay to distribute a job from the station's associated queue or queues When a robot receives a job, its route changes and it will either embark immediately, or it will wait in a "Staged" mode until an external source sets the job to "active." 

## Making Queues
Queues can be added, removed, or modified from the "Queues" menu. Log in as Admin, then click edit, click options, then click queues from the dropdown menu. This opens a dialogue window to interact with queues. The Queues Dialogue window is split in half. The top half is called "Queues" and the bottom half is called "Stations." The Queues half allows for creating, modifying, and deleting queues. These actions are associated with the "Add," "Edit," and "Remove" buttons along the top of the section. 

1. The "Add" button will enable the two fields on the right side of the Queues section. Fill in the name of the queue in the "Name" field, then select how jobs will be distributed from the "Type" dropdown menu. "List" mode will distribute a job to the first free robot located at a station; BotWay will check the stations in descending order based on how stations are added to the queue in a later step. "Random" type will distribute jobs randomly among available robots. "RR" type queues give robots priority based on how recently they took a job; when a robot receives a job, it moves to the bottom of the priority list. BotWay will descend the priority list from and give the first available robot the new job. To finalize the new queue, click the "Save" button located where the "Edit" button was previously.

2. The "Edit' and "Remove" buttons are disabled until an existing queue is selected from the list on the left side of the window. Selecting a queue and clicking "Remove" will open a confirmation window to verify deletion. Click "Yes" and the queue will be deleted. 

3. Select a queue and press the "Edit" Button to change its name or its list type, then press save in the toolbar at the top of the dialogue window.

The "Stations" half of the dialogue window allows for assignment of tags to each queue. A queue can have multiple stations associated with it, and a tag can be a station for multiple queues. Queues distribute jobs, essentially route changes, to robots that are held at their stations according to their list type.

1. Select a queue from the top half of the dialogue window to display its stations in the bottom half of the window. For a new queue this lower window will be empty. Click the "Add" button to enable the fields on the right side of the "Stations" section. Enter the name of the tag and the return route in the associated fields. BotWay uses return routes to send robots from wherever a job is completed back to the station to take another job.

2. Select a queue, then select a station in the stations window, then click the "Edit" button to change the tag name or return route. Finally, click 

