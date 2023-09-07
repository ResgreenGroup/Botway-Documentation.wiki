Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Job Queue](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue)
## Summary
BotWay may display multiple Job Queues. Each queue can be filled with jobs that will be dispensed at each queue's stations (tags associated with a particular queue). A BotWay Job is simply a request for a Robot to begin a specified Route. Job queues allows BotWay to schedule multiple requests to be handed out to the next available Robot. 

When the robot receives a job it does one of two things: it will either start the job immediately (when Starting State = "Active") or it will sit and wait for an external factor like a button to release it (when Starting State = "Staged"). When logged-in, a user can Add/Remove jobs manually. Jobs can also be queued with Buttons or Foot Pedals. 

There are 3 different Job Types: Concurrent, Consecutive or Exclusive. Concurrent jobs may be run simultaneously. Consecutive jobs will wait for the previous job to complete before starting a new Consecutive job. Exclusive jobs allow only one Exclusive job, per Route, to be queue at a time. When a job is configured, an end tag and end route must be provided. 

When the robot reaches the end tag while on the end route, it signals the end of the job. A job's status at end can be configured to be Completed or Staged.  If Status at End = "Completed", the job will complete when the Robot reaches the end tag/route.  If the Status at End = "Staged" the job status will change to "Staged" when the Robot reaches the end tag/route. In this case, the job is not completed until a completor button is pressed. This is used in cases where an secondary process (such as a fork truck pickup/drop-off) is needed before the job can be finished.

Image: Job Queue

![JobQueue2](https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/5865a5db-3880-4159-b07b-26446eec1b51)

***

### <a name="The Job Queue" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue">The Job Queue</a>
* BotWay uses a Job queue to automatically assign Jobs to [Robots](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) that are available without active input from an operator. A group of tags are set up as stations within a queue. Any robot that arrives at a station may take the job if it is free to do so. Jobs can be added to a queue by using the "add" button in the queue's toolbar or by using any devices that add a job to the queue when pressed. Buttons and footpedals can be configured to add jobs to a queue in the "Edit Buttons" window: [Click Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Buttons) to visit the Buttons page for more information on how to configure a button to add a job. Job queues can only be modified manually in the jobData.xml file.

* Initializing a Job Queue
    * Job queues are created in jobData.xml. Using a text editor like Notepad++, create a queue and any desired stations following the format shown below. This example has jobs that have already been inserted into the queue. DO NOT modify individual jobs after they have been created in jobData.xml. First, initialize a queue like on line 4; the name can be anything. The queue is completed on line 36. inside the queue, create a number of stations. Stations require a tag and a return route to be initialized. When a robot reaches the end tag of a job while on the end route of that job, it will register the job as complete. Then, the robot will be instructed to embark on the station's return route. This example has only one station shown on line 5, but any number of tags can be made to be stations. Furthermore, multiple queues may be created, but each needs its own end statement. Stations do not need an end statement. When a queue is initialized and jobs are placed in it, any robot that arrives at any of the queue's stations may be assigned the job.

Image: jobData.xml example.

![jobData screenshotpng](https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/66e0cd21-e7a4-44f2-89a6-e353d4972b9e)


* What's in a Job Queue?
    * Toolbar
        * Add button: opens a menu that allows for addition of jobs to the queue. Operator may choose job type, start route and tag, end route and tag, start status, and end status.
        * Remove Button: Deletes jobs from the queue. The user must select a job or jobs and then press this button to do so.
        * Status: when a job in the queue is selected, allows the operator to change the job status to QUEUED, ACTIVE, STAGED, or COMPLETE.
        * Set Priority Button: when a job in the queue is selected, moves job to the top of the queue, meaning it will be the next one taken.
        * Pause/Paused: halts disbursement of jobs from the queue when pressed and changes to "Paused." When pressed again, Resumes distribution of jobs and changes to "Pause."
    * Job List: displays up to nine columns based on how wide the queue is made
        * ID: the identification number assigned to the job.
        * Status: the current condition of the job. 
        * Type: How inclusive the job is. Can be concurrent, consecutive, or exclusive. Concurrent jobs are taken as soon as any robot reaches a station in the queue, consecutive jobs are only taken when the job above them is complete. Exclusive jobs are jobs where only one job that sends a robot on a particular route is allowed to be active at any time.
        * Start route: what the route of the robot accepting the job is changed to.
        * Start tag: the tag where the job is taken.
        * End route: the route the robot is taking when it reaches the end tag.
        * End tag: the tag where the job is changed to complete.
        * Vehicle name.
        * Note: contains a note that can be configured for any job
***