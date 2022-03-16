# MQTT Explorer Setup
1. Download and install MQTT Explorer
    - https://github.com/thomasnordquist/MQTT-Explorer/releases/download/v0.3.5/MQTT-Explorer-Setup-0.3.5.exe
2. Start MQTT Explorer
    - ![MqttExplorerSetup1](https://user-images.githubusercontent.com/73597118/158654301-f021764c-dd20-4c4c-b219-4f4fa615a7ec.png)
    - Be sure to fill in a Name for the connection, the Host IP (if MQTT explorer is running on the same computer as Mosquitto Broker or your Custom Broker you can use localhost or 127.0.0.1 for the host address)
        - Hit connect
             - You should now be connected to your MQTT broker and see $SYS
             - ![MqttExplorerSetup2](https://user-images.githubusercontent.com/73597118/158654331-9dab2f7f-7d71-4b5b-b84f-fe14c3bbf483.png)
             - All new MQTT messages, topics, etc will show up here in explorer.
             - You can select a topic by clicking on it to view more data. More extensive video guide for MQTT Explorer here:
                 - [http://mqtt-explorer.com/video.mp4](http://mqtt-explorer.com/video.mp4)

