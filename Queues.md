Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->Queues

## Summary
Job queues are the way BotWay distributes routes to robots. When a job is added to a queue, BotWay gives the job to a robot that is waiting at one of the queue's stations. Stations are special tags that tell BotWay to distribute jobs when robots are held at them. When a robot receives a job, its route changes and it will either embark immediately, or it will wait in a "Staged" mode until an external source sets the job to "active." Job Queues are the means that peripheral devices can communicate with Robots.

## Making Queues
Queues can be added, removed, or modified from the "Queues" menu. Log in as Admin, then click edit, click options, then click queues from the dropdown menu. This opens a dialogue window to interact with queues.

1. The Queues Dialogue window is split in half. The top half is called "Queues" and the bottom half is called "Stations"

2. The Queues half allows for creating, modifying, and deleting queues. These actions are associated with the "Add," "Edit," and "Remove" buttons along the top of the section. 

3. The "Add" button will enable the two fields on the right side of the Queues section. Fill in the name of the queue in the "Name" field, then select how jobs will be distributed from the "Type" dropdown menu. "List" mode will distribute a job to the first free robot located at a station; BotWay will check the stations in descending order based on how stations are added to the queue in a later step. "Random" type will distribute jobs randomly among available robots. "RR" type queues give robots priority based on how recently they took a job; when a robot receives a job, it moves to the bottom of the priority list. BotWay will descend the priority list from and give the first available robot the new job. To finalize the new queue, click the "Save" button located where the "Edit" button was previously.

