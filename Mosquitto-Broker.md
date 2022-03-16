# Mosquitto Broker Setup
1. Download mosquitto broker from the link below
    - [https://mosquitto.org/download/](https://mosquitto.org/download/)
    - Select the appropriate version (probably windows x64)
2. Install the mosquitto broker software
    - No settings need to be changed
3. Open and edit the mosquitto.conf file
    - Usual location: C:\Program Files\mosquitto\
    - We need to edit our file to have the following lines uncommented or added.
         - NOTE: The default file is very long but it is all commented out. You can choose to just copy and paste the settings below overwriting everything or just add the 3 lines below under the section titled Listeners
         - listener 1883 0.0.0.0
         - protocol mqtt
         - allow_anonymous true
    - Save this file
4. Open services (windows only) to restart the mosquitto broker manually to get the updated configuration
![Screenshot of Services in Windows to confirm Mosquitto Broker is running](https://user-images.githubusercontent.com/73597118/158651367-8f8c71d8-3e98-4b2c-93f0-c4cd28656b73.png)
![ServicesMosquitto](https://user-images.githubusercontent.com/73597118/158651367-8f8c71d8-3e98-4b2c-93f0-c4cd28656b73.png)

