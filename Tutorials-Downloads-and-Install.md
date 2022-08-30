Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Tutorials](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials)->[Downloads and Install](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-Downloads-and-Install)

## Summary
In order for BotWay to work properly there is some initial setup needed. If you are using a preconfigured Computer Image or Kiosk from RGGI it will be preconfigured already and tested.

### Step 1. Java 8 Install <a name="Java">Instructions</a>

[Download Java 8 from Oracle](https://www.oracle.com/java/technologies/downloads/#jre8-windows)
- This will require you to sign into an Oracle Account. This is normal for JRE installation. You can create an account for free!
- Run through the default installation procedure
Image: Java Installation Screenshot

![image-20210616154846-8_1623829859642l](https://user-images.githubusercontent.com/73597118/158655985-33d46dd0-0f6d-45a3-be49-3001a593f303.png)
***

### Step 2. Mosquitto Broker Install <a name="Mosquitto">Instructions</a>

1. Download Mosquitto Broker from the link below
    - [https://mosquitto.org/download/](https://mosquitto.org/download/)
    - Select the appropriate version (probably windows x64)
2. Install the Mosquitto broker software
    - No settings need to be changed
3. Open and edit the mosquitto.conf file
    - Usual location: C:\Program Files\mosquitto\
    - Open desired text editor in administrator mode.
    - We need to edit our file to have the following lines uncommented or added.
         - NOTE: The default file is very long but it is all commented out. You can choose to just copy and paste the settings below overwriting everything or just add the 7 lines below under the section titled Listeners
         - ```
           listener 1883 0.0.0.0
           protocol mqtt
           allow_anonymous true

           listener 9001
           protocol websockets
           socket_domain ipv4
           allow_anonymous true
           ```
    - Save this file
4. Open services (windows only) to restart the Mosquitto broker manually to get the updated configuration

Image: Screenshot of Services in Windows to confirm Mosquitto Broker is running

![BW Mosquitto Broker Service](https://user-images.githubusercontent.com/90463213/160257602-b760fd63-b996-4231-9fde-8b247b953edb.png)
***

### Step 3. MQTT Explorer Install <a name="Explorer">Instructions</a>

1. Download and install MQTT Explorer
    - https://github.com/thomasnordquist/MQTT-Explorer/releases/download/v0.3.5/MQTT-Explorer-Setup-0.3.5.exe
2. Start MQTT Explorer
    
    ![BW MqttExplorerSetup1](https://user-images.githubusercontent.com/90463213/160257694-5c448ab9-d2e1-4a33-a4ff-b7821a055275.png)
    - Be sure to fill in a Name for the connection, the Host IP (if MQTT explorer is running on the same computer as Mosquitto Broker or your Custom Broker you can use localhost or 127.0.0.1 for the host address)
        - Hit connect
             - You should now be connected to your MQTT broker and see $SYS
             
             ![BW MqttExplorerSetup2 Shadow](https://user-images.githubusercontent.com/90463213/160257760-fb88ca6e-0ffe-4b03-a0e5-2087351b9e35.png)
             - All new MQTT messages, topics, etc will show up here in explorer.
             - You can select a topic by clicking on it to view more data. More extensive video guide for MQTT Explorer here:
                 - [http://mqtt-explorer.com/video.mp4](http://mqtt-explorer.com/video.mp4)
***