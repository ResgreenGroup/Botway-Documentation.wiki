Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Accessories](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories)->[Pushbutton\Foot Pedal](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Pushbutton-Foot-Pedal)

## <a name="Pushbutton" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Pushbutton-Foot-Pedal">Pushbutton</a>



The Pushbutton device has five physical features: The power switch, the charging port, the wireless setup button, the OLED display and the functional button. 


#### 1. Power switch
The power switch is located on the left-hand side of the device. It turns the device on and off. When the side with the circle printed on it is pressed in, the device will turn on. When the side with the line printed on it is pressed in, the device will turn off.

<img align="center" width="40%" src="https://user-images.githubusercontent.com/90460701/186260397-590af633-e476-4e46-97ed-0357184ffcaf.jpg">

#### 2. Charging port and Charger
The charging port is located on the left-hand side of the device next to the power switch. It allows the device to be recharged. A charger will also be sold with the device. The charger takes in 100-240V AC current at 50 or 60 hertz and 500 mA and outputs 5V DC current at 2 Amps. The specific model sold with the device is CS-0502000. The charging port on the device accepts 5.5mm outer diameter barrel jacks, with an adapter included. The tip polarity is positive. 

<img width="30%" src="https://user-images.githubusercontent.com/90460701/186260354-3084a500-c804-470e-ac60-b48d404afb2c.jpg">

#### 3. Wireless Setup Button
The wireless setup button is on the right-hand side. It will be used when connecting the device to the wireless network and its use is detailed in the [wireless connection page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Wireless-Connection-Instructions).
 
<img width="30%" src="https://user-images.githubusercontent.com/90460701/186256858-206c87de-a777-4465-909a-c9e284fd5b23.jpg">

#### 4. OLED Display
The OLED display  is on the front of the device. It shows the status of the Pushbutton and other pieces of useful information. The date and time are on shown on the bottom of the screen. The associated software and number of recorded presses are on top of the screen; the button counter uses a handshake (sent/received) mechanism, with number of presses registered by the device on the left and the number of presses registered by the software on the right. The device’s name in BotWay and button press status is in the middle. Names are not yet changeable. 


#### 5. Functional Button
The Functional button is located on the front of the device underneath the display. It sends an “on” action to the software over the wireless network when pressed and released. 

<img width="30%" src="https://user-images.githubusercontent.com/90460701/186259656-4394ebc8-4f64-4adf-b4c6-0492b95856b5.jpg">


## <a name="Foot Pedal" href="https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accessories-Pushbutton-Foot-Pedal">Foot Pedal</a>
The Foot Pedal device is very similar in both form and function to the Pushbutton device. It has five physical features as well: the power switch, charging port, the wireless setup button, display, and foot  pedal. 



#### 1. Power switch
The power switch is located on the left-hand side of the device. It turns the device on and off. When the side with the circle printed on it is pressed in, the device will turn on. When the side with the line printed on it is pressed in, the device will turn off.

<img width="40%" src="https://user-images.githubusercontent.com/90460701/186259217-50f22712-3dc3-4adb-9dac-f8c24ecc52f6.jpg">

#### 2. Charging port and Charger
The charging port is located on the left-hand side of the device next to the power switch. It allows the device to be recharged. A charger will also be sold with the device. The charger takes in 100-240V AC current at 50 or 60 hertz and 500 mA and outputs 5V DC current at 2 Amps. The specific model sold with the device is CS-0502000. The tip is polarity positive.

#### 3. Wireless Setup Button
The wireless setup button is on the right-hand side. It will be used when connecting the device to the wireless network and its use is detailed in the [wireless connection page](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Wireless-Connection-Instructions). 

<img width="40%" src="https://user-images.githubusercontent.com/90460701/186259262-31424189-6418-470f-9136-d88a0ce58969.jpg">

#### 4. Foot Pedal
The foot pedal connects to the device via a cable located on the right-hand side of the device next to the wireless setup button. The function of the foot pedal is identical to the functional button on the Pushbutton device: it sends an “on” action when pressed and released. The cord is eight feet long and its exposed length can be change by loosening the hexagonal nut at the base of the cable, inserting or removing excess cable from the inside of the device, and re-tightening the hexagonal nut.

<img width="40%" src="https://user-images.githubusercontent.com/90460701/186259300-ddf9266e-99f5-4237-8ced-e4d2cdeb91ba.jpg">

#### 5. OLED Display
The OLED display  is on the front of the device. It shows the status of the Pushbutton and other pieces of useful information. The date and time are on shown on the bottom of the screen. The associated software and number of recorded presses are on top of the screen; the button counter uses a handshake (sent/received) mechanism, with number of presses registered by the device on the left and the number of presses registered by the software on the right. The device’s name in BotWay and button press status is in the middle. Names are not yet changeable.

<img width="40%" src="https://user-images.githubusercontent.com/90460701/186259953-4e35d793-5a92-42a7-948c-13cbffc8ef99.jpg">

### Interactions with Software, namely BotWay.



These devices are meant to be used with BotWay; however, any software that reads MQTT will be able to recognize the signals sent by these devices. These devices output “on” actions which need to be interpreted by the software. The response by the associated system needs to be tailored in the software. Example uses are detailed here.

### Examples

   1. Used to call a Robot over to a station
   2. Send a robot to a drop-off point
   3. Send a basic "on" and "off" actions