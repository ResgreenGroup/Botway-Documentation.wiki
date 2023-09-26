Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Job Queue](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue)
## Summary
BotWay may display multiple Job Queues. Each queue can be filled with jobs that will be dispensed at each queue's stations (tags associated with a particular queue). A BotWay Job is simply a request for a Robot to begin a specified Route. Job queues allows BotWay to schedule multiple requests to be handed out to the next available Robot. 

When the robot receives a job it does one of two things: it will either start the job immediately (when Starting State = "Active") or it will sit and wait for an external factor like a button to release it (when Starting State = "Staged"). When logged-in, a user can Add/Remove jobs manually. Jobs can also be queued via a BotWay button device. 

There are 3 different Job Types: Concurrent, Consecutive or Exclusive. Concurrent jobs may be run simultaneously. Consecutive jobs will wait for the previous job to complete before starting a new Consecutive job. Exclusive jobs allow only one Exclusive job, per Route, to be queued at a time. 

Each job is configured with an end tag and end route. When the robot reaches the end tag while on the end route, it signals the end of the job. A job's status at end can be configured to be Completed or Staged.  If Status at End = "Completed", the job will complete when the Robot reaches the end tag/route.  If the Status at End = "Staged" the job status will change to "Staged" when the Robot reaches the end tag/route. In this case, the job is not completed until a completor button is pressed. This is used in cases where an secondary process (such as a fork truck pickup/drop-off) is needed before the job can be finished.
 
   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/104447688/5865a5db-3880-4159-b07b-26446eec1b51">
      <br/><figcaption>Image: Job Queues</figcaption>
   </figure>
<br/>
<br/>

***
### <a name="The Job Queue" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue">The Job Queue</a>
BotWay uses a Job queue to automatically assign Jobs to available [Robots](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) without manual input from an operator. A group of tags are set up as stations within a queue. Any robot that arrives at a station may take the next job if it is free to do so. Jobs can be added to a queue by using the "add" button in the queue's toolbar or by using a BotWay Button device that can be configured to add a job to a specific queue when pressed. Buttons and can be configured to add jobs to a queue in the "Edit Buttons" window: [Click Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Buttons) to visit the Buttons page for more information on how to configure a button to add a job.

* Initializing a Job Queue  
Job queues are created in jobData.xml. Using a text editor like Notepad++, create a queue and any desired stations following the format shown below. This example has jobs that have already been inserted into the queue. DO NOT modify individual jobs after they have been created in jobData.xml. First, initialize a queue like on line 4; Then set the "name" attribute. This text will be displayed in the title are of the Job Queue Table in BotWay. The queue is completed on line 36. Next, inside the queue section, create one or more "station" sections that designate which tags a Robot must be at to be assigned a job from the specified queue. Multiple queues may be created by adding additional "queue" sections to the file. When a queue is initialized and jobs are placed in it, any robot that arrives at any of the queue's stations may be assigned the next job.

* Creating a job using the "Buttons" dialog window  
The "Add" button on the job queue will only work if a job has been defined in the "buttons" dialog section first. Log in as Admin, open edit mode and click the "buttons" option. Then, create a new button with the type set to "Job Add." It should be the default button. Fill out the fields required by the dialog window to create the new job, then save changes and exit edit mode. Now, when clicking the "Add" button in the job queue, A dialog window will appear that allows the user to choose one job type out of all the premade jobs from the job-add buttons.

   <figure>
      <img src="https://github.com/ResgreenGroup/Botway-Documentation/assets/138793687/66e0cd21-e7a4-44f2-89a6-e353d4972b9e">
      <br/><figcaption>Image: jobData.xml example.</figcaption>
   </figure>
<br/>
<br/>

* Elements of the Job Queue Display
    * Toolbar
        * Add button: opens a menu that allows for addition of jobs to the queue. Operator may choose job type and number of jobs only.
        * Remove Button: Deletes jobs from the queue. The user must select a job or jobs and then press this button to do so.
        * Status: when a job in the queue is selected, allows the operator to change the job status to QUEUED, ACTIVE, STAGED, or COMPLETE.
        * Set Priority Button: when a job in the queue is selected, moves job to the top of the queue, meaning it will be the next one taken.
        * Pause/Paused: halts disbursement of jobs from the queue when pressed and changes to "Paused." When pressed again, BotWay resumes distribution of jobs and changes the button text back to "Pause."
    * Job List: displays up to nine columns based on how wide the queue is made
        * ID: the identification number assigned to the job.
        * Status: the current condition of the job. 
        * Type: How inclusive the job is. Can be Concurrent, Consecutive, or Exclusive.
        * Start route: what the route of the robot accepting the job is changed to.
        * Start tag: the tag where the job is taken.
        * End route: the route the robot is taking when it reaches the end tag.
        * End tag: the tag where the job is changed to complete.
        * Vehicle name.
        * Note: contains a note that can be configured for any job
***