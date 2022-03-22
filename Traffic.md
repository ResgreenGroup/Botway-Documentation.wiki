Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Traffic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic)
## Summary
BotWay [Tags]() can be transformed into a **Traffic Stop** with a few simple clicks. Traffic occurs when multiple robots are working together on overlapping paths. In situations where 2 AGVs meet without traffic both will become gridlocked and bumper stopped. BotWay acts like a traffic cop stopping a robot at a [Tag]() if any other [Tags]() in the **Locklist** have [Robots]() currently. The **Locklist** is a list of [Tags]() that have priority over the **Traffic Stop**. Below is an example of the Traffic process with 2 AGVs:

1. AGV1 is at [Tag]() 100. AGV2 is arriving at [Tag]() 200. 
    * [Tags] 100 and 200 are just before at a merge point of two different paths.
    * NOTE: Any [Tag]() that is a **Traffic Stop** must have a Route Command of Hold or Stop at that same [Tag]() for Traffic to work properly.
2. BotWay checks if a **Locklist** exists for [Tag]() 200.
3. If a **Locklist** exists BotWay checks the [Tag] numbers in the **Locklist**.
4. [Tag]() 100 is in [Tag]() 200's **Locklist**.
5. The [Robot]() at [Tag]() 200 will remain Holding/Stopped until cleared to "Go" by BotWay
5. BotWay sends a GO to the Robot at 200 after all [Tags]() in 200's **Locklist** are Clear of all [Robots]().