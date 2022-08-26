Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Job Queue](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue)
## Summary
The Job Queue is an essential part of BotWay that allows [Routes](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Routes) to be queued and sent to vehicles at a specific Tag/Route Location. Operators and Admins can Add/Remove jobs manually. Jobs can also be queued with Buttons or Foot Pedals. There are also 3 different Job Types. Job types can be Concurrent, Consecutive or Exclusive.

Image: Job Queue

![BW Job Queue Example](https://user-images.githubusercontent.com/73597118/160467745-4b3c1fbe-6159-470f-9d57-1eed3487e1d7.PNG)
***

### <a name="What are Jobs?" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue">What are Jobs?</a>
* BotWay uses Jobs to queue routes to be sent to [Robots](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Robots) that arrive at a specific location.
* Jobs MUST have a Job Type, Starting Tag, Route to Start On, End Tag, End Route and a Status at End Tag
    * Job Types
        * Consecutive - The next Job in the Queue can be started before this Job one is completed
        * Concurrent - This Job MUST be completed before the next Job can be started
        * Exclusive - Only one instance of the Job with this Job's attributes can be queued at once
    * Starting Tag
        * The starting tag refers to the tag a [Robot]() must be stopped at to be able to receive the job.
        * The start tag is not tied to a specific Route #, any time a [Robot]() is stopped at the tag with a status of WAITING it can get the Job.
    * Route to Start On
        * When a Job is sent to a [Robot]() it is really being sent a route change and a GO command.
        * This starts the [Robot]() on the correct [Route]() and it will follow the route commands for that [Route]().
    * End Tag
        * The end tag is used to know when the Job is complete.
        * Your end tag can be any tag that the [Robot]() will eventually reach when the job is complete.
    * End Route
        * The end route is used together with the end tag to specify what route the job ends on.
        * Your end route should eventually be run by the [Robot]() handling the Job.
        * Example: 
            * Assume Route 10 the the "Route to Start On".
            * Route 10 jumps to Route 20 before passing the "End Tag" of the Job.
            * The "End Route" will be Route 20, not Route 10.
    * Status at End Tag
        * When a [Robot]() passes the "End Tag" and "End Route", the Job completes.
        * The Status of the Job can either be Completed, or Staged.
        * Completed finishes the Job entirely letting the Queue move on
        * Staged requires an additional Completer to signal BotWay after the [Robot]() passes the "End Tag" and "End Route".

***