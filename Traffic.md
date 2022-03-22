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

### Creating a New Traffic <a name="CreatingStops">Stop</a>
* You can create [Traffic Stops](#) by double clicking on any active [Tag](#) on the map while in Edit Mode.
* When a [Tag](#) is in Traffic Mode the [Tag](#) number is highlighted Blue.
* To exit Traffic Mode you single-click on the original [Tag](#) that started Traffic Mode.
* Below is a Step-by-Step example of creating a new [Traffic Group](#)
    * Double-click on the [Tag](#) that you want to become a [Traffic Stop](#).
                
    Image: Entering Traffic Mode for a [Tag](#)

    ![BW Map Traffic Start](https://user-images.githubusercontent.com/90460540/159091962-32ce8055-b443-4d15-859b-f5a8952fba06.PNG)
    * Single-click on any [Tags](#) that the original [Tag](#) will check for controlling the new [Traffic Stop](#).
                
    Image: Add a [Tag](#) to the [Locklist](#)

    ![BW Traffic Add](https://user-images.githubusercontent.com/90460540/159091973-adedc819-bbb9-4271-bf68-6f592eb70226.PNG)
    * Single-click on the original [Tag](#) to exit Traffic Mode.
                
    Image: Exit Traffic Mode and see the New Traffic Stop

    ![BW traffic New](https://user-images.githubusercontent.com/90460540/159091984-d31b1bc6-7ffc-4dd4-8d7b-1de9bac41006.PNG)
    * You can see the new [Traffic Stop](#) in the [Traffic Status](#) area of the Dashboard.
                
    Image: Traffic Status showing a new [Traffic Stop](#)

    ![BW Traffic Status New Example](https://user-images.githubusercontent.com/90460540/159092108-9c26fe61-2590-4182-a188-a78b659217b0.PNG)
***