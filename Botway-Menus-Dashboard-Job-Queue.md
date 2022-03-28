Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Job Queue](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Job-Queue)
## Summary
The [Job Queue]() is an essential part of BotWay that allows [Routes]() to be queued and sent to vehicles at a specific Tag/Route Location. Operators and Admins can Add/Remove jobs manually. Jobs can also be queued with Buttons or Foot Pedals. There are also 3 different Job Types. Job types can be Concurrent, Consecutive or Exclusive.

### What are Jobs?
* BotWay uses Jobs to queue routes to be sent to [Robots]() that arrive at a specific location.
* Jobs MUST have a Job Type, Starting Tag, Route to Start On, End Tag, End Route and a Status at End Tag
    * Job Types
        * Consecutive
        * Concurrent
        * Exclusive
    * Starting Tag
        * The starting tag refers to the tag a [Robot]() must be stopped at to be able to receive the job.
        * The start tag is not tied to a specific Route #, any time a [Robot]() is stopped at the tag with a status of WAITING it can get the Job.

***

### Job Types Explained
* Consecutive - The next Job in the Queue can be started before this Job one is completed
* Concurrent - This Job MUST be completed before the next Job can be started
* Exclusive - Only one instance of the Job with this Job's attributes can be queued at once.

***