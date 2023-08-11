Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Botway Menus](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus)->[Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard)->[Traffic Status](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard-Traffic-Status)

## Summary
The Traffic Status table is part of the [Dashboard](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Botway-Menus-Dashboard) in BotWay. The table shows all current [Traffic Stops](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic#Creating-a-new-Traffic-Stop) that BotWay is handling. It is broken up into columns and rows to keep data organized. Each row contains tag IDs with the leftmost ID denoting the traffic stop and all other entries in that row denoting the dependent tags that BotWay will check when a robot arrives at that row's traffic stop. The cells will change colors based on the current Traffic Status at each tag; red means that there is a robot present for dependent tags and it means that the robot will stop at the traffic stop for the actual traffic stop tag. Green means the robot will proceed because the locklist did not have any robots at any of its tags. [Click Here](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Traffic) to learn about creating traffic stops.

Image: The Traffic Status Table

![BW Traffic Status New Example Shadow](https://user-images.githubusercontent.com/90463213/160253299-124e8bc6-1f6a-44d4-b58b-35ee490bb764.png)
***

### Table and Key
The Traffic Status table uses 4 colors that correspond with the Traffic Stops icon color. 

| Traffic Stop Status  | Traffic Stop Color |
| ------------- | ------------- |
| Traffic Empty  | White Background  |
| Traffic Clear  | Green Background  |
| Traffic Warning  | Yellow Background  |
| Traffic Stopped  | Red Background  |
