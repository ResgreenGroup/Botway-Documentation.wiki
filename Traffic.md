Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Traffic](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic)
## Summary
BotWay [Tags]() can be transformed into a **Traffic Stop** with a few simple clicks. Traffic occurs when multiple robots are working together on overlapping paths. In situations where 2 AGVs meet without traffic both will become gridlocked and bumper stopped. BotWay acts like a traffic cop stopping a robot at a [Tag]() if any other [Tags]() in the **Locklist** have [Robots]() currently. The **Locklist** is a list of [Tags]() that have priority over the **Traffic Stop**. Below is an example of the Traffic process with 2 AGVs:

1. AGV1 is at [Tag]() 100. AGV2 is arriving at [Tag]() 200. 
    * [Tags] 100 and 200 are just before at a merge point of two different paths.
    * 200's **Locklist** only has 1 dependent [Tag]() which is number 100.
    * NOTE: Any [Tag]() that is a **Traffic Stop** must have a Route Command of Hold or Stop at that same [Tag]() for Traffic to work properly.
2. BotWay checks if a **Locklist** exists for [Tag]() 200.
3. If a **Locklist** exists BotWay checks the [Tag] numbers in the **Locklist**.
4. [Tag]() 100 is in [Tag]() 200's **Locklist**.
5. AGV2 will remain Holding/Stopped until cleared to "Go" by BotWay
6. AGV1 arrives at it's next location and [Tag]() 100 is clear of all [Robots]()
5. BotWay sends a GO Command to AGV2.
6. Repeat every-time Any AGV arrives at [Tag]() 200.

### Creating a New Traffic Stop
