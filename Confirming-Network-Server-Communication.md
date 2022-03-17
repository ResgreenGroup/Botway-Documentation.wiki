## Setting a MQTT Broker address for Botway
1. Access the "botway.properties" file in your Botway folder
    - More Information Here: [Changing Properties and Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Changing-Properties-and-Settings)
    - Confirm or edit the IP address and Port listed under the <mqtt> tag
    - NOTE: If your Broker and Botway are located on the same computer the default address of 127.0.0.1 (localhost) will work. Otherwise you must change the "host" tag to your Broker computer's IP address.
    - ```
      <mqtt>
        <host>127.0.0.1</host>
        <port>1883</port>
        <user/>
        <pass/>
      </mqtt>
      ```
2. Save the file and restart Botway.
3. Look for the connection confirmation in the Monitor Tab
![BotwayMqttConnect Success](https://user-images.githubusercontent.com/90460540/158850322-6cd73182-8c2a-4485-baff-ee73c82baeaa.PNG)


![324751](https://user-images.githubusercontent.com/73597118/158660490-20482ed3-a171-4d34-91c3-5084571937a4.png)