# LoRa Based Devices
**LoRa:** LoRa (Long Range) Radios allow long distance (about 2KM) data links between devices. It is used in environments where WIFI may be less stable due to distances, interference, low coverage, high traffic... etc.   
**LoRa Gateway Device:** A USB device that serves as the hub for all LoRa devices. This device connects to any computer that is on the same network as the MQTT broker and relays LoRa packets to the LoRa Gateway App.   
**LoRa Gateway App:** A Java app that translates LoRa packets into MQTT messages allowing the LoRa devices to be recognized by BotWay.

## LoRa Net Configuration

![LoRaNet1](https://user-images.githubusercontent.com/90463213/207430232-2a975125-fffc-494b-aa9a-af64ee9b0f87.png)

Multiple LoRa devices all talk to a single Gateway that connects to MQTT via the Gateway App.  

# Botway LoRa Gateway App
![LoRaGatewayApp1](https://user-images.githubusercontent.com/90463213/207438312-9a62c418-d2ec-4715-a14a-0ee8bf058ab1.png)

The LoRa Gateway App is the go-between connection from LoRa devices to BotWay. It's settings are controlled by the loraGateway.properties file described below.

## LoRa Gateway App Properties File
This file defines operational parameters for the LoRa Gateway app. 
```xml
<properties rev="1">
   <confirmExit>Yes</confirmExit>
   <monitorLimit>1000</monitorLimit>
   <mqtt>
      <host>127.0.0.1</host>
      <port>1883</port>
      <user/>
      <pass/>
   </mqtt>
   <gateway>
      <port>COM3</port>
      <baud>19200</baud>
   </gateway>
</properties>
```
```<properties rev="1"\>```
Delineates a list of properties.  The rev is used to track changes.

```<confirmExit>Yes</confirmExit>```
   Specifies whether to ask user if they are sure they want to exit app when closing the app.

```<monitorLimit>1000</monitorLimit>```
   Specifies the number of lines to record in the monitor panel.

```<mqtt>```
   Delineates the MQTT properties

```<host>127.0.0.1</host>```
   Specifies the IP Address of the computer running the MQTT Broker. If the Gateway app is on the same computer, 127.0.0.1 can be used.

```<port>1883</port>```
   Specifies the network port assigned to the MQTT Broker.  Default is 1883

```<user/>```
   Specifies the username for connecting to the MQTT Broker.  Not used by default. 

```<pass/>```
   Specifies the password for connecting to the MQTT Broker.  Not used by default. 

```<gateway>```
   Delineates the Gateway Device properties

```<port>COM3</port>```
   Specifies the serial communications port that the Gateway Device is plugged into. See Device Manager section for further information.

```<baud>19200</baud>```
   Specifies the "speed" of the serial port.  Not used by default. See Device Manager section for further information. 

# Botway LoRa Switch Box
The Botway LoRa Switch Box is a wirelessly controlled outlet containing two 120V outlets.  A 120V device such as a fan, light, alarm... etc can be plugged into the switch box's outlet and turned on or off via BotWay Triggers.

# Connecting the Gateway Device
The Gateway Device simply needs to be plugged into USB port.  However, the computer may need a software driver to support the USB-to-Serial device. The appropriate driver can be downloaded directly here: [USB-Serial Driver](https://www.silabs.com/documents/public/software/CP210x_Windows_Drivers.zip)   
Once the driver is installed, the plugged-in Gateway device will show up in the Windows Device Manager under Ports (COM & LPT). The driver should be listed as "Silicon Labs CP210x USB to UART Bridge (COM?)" where ? will depend on the computer.  

**Determining the Port:**
The "port" is listed in parenthesis at the end of the driver entry. In the below image, it is COM3. Ensure that the "port" setting in the loraGateway.properties file matches this name.  

![DeviceManager](https://user-images.githubusercontent.com/90463213/207442492-894f0b63-8902-461a-9089-73ed8dee4c69.png)

**Setting the Baud:**
To set the "baud" rate of the port, double-click the "Silicon Labs CP210x USB to UART Bridge (COM3)" entry to display the Properties dialog box.  Move to the Port Settings tab and select the "Bits per second" that match the "baud" entry in the loraGateway.properties file.  It is recommended that 19200 is used for both.

![PortSettings](https://user-images.githubusercontent.com/90463213/207445926-455004d7-7bcd-49c5-99cb-d15c9bf2375e.png)

# Running the LoRa Gateway App
Once the loraGateway.properties file settings are saved and the port is configured, run the LoRa Gateway App by double-clicking the LoRaGatway.jar file in the Botway folder. Data will be listed in the monitor to help with trouble shooting.

# Connecting a LoRa Switch Box
![LoRaSwitchBox](https://user-images.githubusercontent.com/90463213/207450213-65060348-1d47-45c2-9564-a0947b34b4b0.jpg)

The LoRa Switch Box must be plugged into 120V to operate. Once plugged in, it will alternately flash the two indicator lights indicating that it is attempting to connect to the LoRa Gateway.  if it is unable to connect with in 10 seconds, it will wait between 5 and 15 seconds to attempt again.  During the wait time, the both lights will flash in unison.  Once a connection is established, both lights will turn off.  During operation, the indicator lights will illuminate anytime to power for the outlets are turned on.  
