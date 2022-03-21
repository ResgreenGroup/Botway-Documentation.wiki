Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Tutorials](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials)->[Downloads and Install](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-Downloads-and-Install)

## Summary
In order for BotWay to work properly there is some initial setup needed. If you are using a preconfigured Computer Image or Kiosk from RGGI it will be preconfigured already and tested.

### Step 1. Java 8 Install Instructions

[Download Java 8 from Oracle](https://www.oracle.com/java/technologies/downloads/#jre8-windows)
- This will require you to sign into an Oracle Account. This is normal for JRE installation. You can create an account for free!
- Run through the default installation procedure
Image: Java Installation Screenshot

![image-20210616154846-8_1623829859642l](https://user-images.githubusercontent.com/73597118/158655985-33d46dd0-0f6d-45a3-be49-3001a593f303.png)
***

### Step 2. Mosquitto Broker Install Instructions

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

### Step 3. MQTT Explorer Install Instructions

[Download Java 8 from Oracle](https://www.oracle.com/java/technologies/downloads/#jre8-windows)
- This will require you to sign into an Oracle Account. This is normal for JRE installation. You can create an account for free!
- Run through the default installation procedure
Image: Java Installation Screenshot

![image-20210616154846-8_1623829859642l](https://user-images.githubusercontent.com/73597118/158655985-33d46dd0-0f6d-45a3-be49-3001a593f303.png)
***