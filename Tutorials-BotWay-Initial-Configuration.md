Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Tutorials](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials)->[BotWay Initial Configuration](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-BotWay-Initial-Configuration)

## Summary
BotWay requires some basic configuration when it is first installed and run. You should change the Admin and Operator passwords in the [Settings Menu](#) from the default passwords. Then you should set the [Network Settings](#) in the "botway.properties" file and confirm proper connectivity to the Network and MQTT. Further down the page is a step by step guide for each of these procedures. For more information about specifics of the [Settings Menu](#) visit it's individual page.

### Step 1. Setting Access Level <a name="AccessLevels">Passwords</a>

In order to change the default password or edit tags, triggers, etc you need to login. The login menu is located under File/Login. The default Admin password is **RGGI!!**

1. Select Login

![BotwayLoginSmall](https://user-images.githubusercontent.com/90460540/158836515-4db6150e-c579-4157-95d6-e674094f7430.PNG)

2. Enter the access level password for Admin

![BotwayLoginDefault](https://user-images.githubusercontent.com/90460540/158836558-0d6c2cc7-33ee-4e15-8247-728018988301.PNG)

3. Check that Settings and Edit menu are now unlocked and accessible

![BotwayLoginAdminSuccess](https://user-images.githubusercontent.com/90460540/158836604-cc327d26-4696-44e1-b5d1-00706fc20274.PNG)

![BotwaySettingsMenu](https://user-images.githubusercontent.com/90460540/158838315-afff6b60-0524-4c87-9cce-cc502acb53f6.PNG)

4. Change the default Admin password by entering and confirming a new password under the Admin Login section and click OK to save it.

![LoginPasswordChange](https://user-images.githubusercontent.com/90460540/158838345-d942a77e-ca41-40d5-a784-e33634917411.PNG)

![324751](https://user-images.githubusercontent.com/73597118/158660490-20482ed3-a171-4d34-91c3-5084571937a4.png)
***

### Step 2. Mosquitto Broker Install <a name="Mosquitto">Instructions</a>

1. Download Mosquitto Broker from the link below
    - [https://mosquitto.org/download/](https://mosquitto.org/download/)
    - Select the appropriate version (probably windows x64)
2. Install the Mosquitto broker software
    - No settings need to be changed
3. Open and edit the mosquitto.conf file
    - Usual location: C:\Program Files\mosquitto\
    - We need to edit our file to have the following lines uncommented or added.
         - NOTE: The default file is very long but it is all commented out. You can choose to just copy and paste the settings below overwriting everything or just add the 3 lines below under the section titled Listeners
         - ```
           listener 1883 0.0.0.0
           protocol mqtt
           allow_anonymous true
           ```
    - Save this file
4. Open services (windows only) to restart the Mosquitto broker manually to get the updated configuration

Image: Screenshot of Services in Windows to confirm Mosquitto Broker is running

![Screenshot of Services in Windows to confirm Mosquitto Broker is running](https://user-images.githubusercontent.com/73597118/158651367-8f8c71d8-3e98-4b2c-93f0-c4cd28656b73.png)
***

### Step 3. MQTT Explorer Install <a name="Explorer">Instructions</a>

1. Download and install MQTT Explorer
    - https://github.com/thomasnordquist/MQTT-Explorer/releases/download/v0.3.5/MQTT-Explorer-Setup-0.3.5.exe
2. Start MQTT Explorer
    ![MqttExplorerSetup1](https://user-images.githubusercontent.com/73597118/158654301-f021764c-dd20-4c4c-b219-4f4fa615a7ec.png)
    - Be sure to fill in a Name for the connection, the Host IP (if MQTT explorer is running on the same computer as Mosquitto Broker or your Custom Broker you can use localhost or 127.0.0.1 for the host address)
        - Hit connect
             - You should now be connected to your MQTT broker and see $SYS
             ![MqttExplorerSetup2](https://user-images.githubusercontent.com/73597118/158654331-9dab2f7f-7d71-4b5b-b84f-fe14c3bbf483.png)
             - All new MQTT messages, topics, etc will show up here in explorer.
             - You can select a topic by clicking on it to view more data. More extensive video guide for MQTT Explorer here:
                 - [http://mqtt-explorer.com/video.mp4](http://mqtt-explorer.com/video.mp4)
***
