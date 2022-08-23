Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Accessories](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accesories)->[Pushbutton](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Accesories-Pushbutton)

### Pushbutton

The pushbutton device has five features. The power switch and charging port are on the left side. The wireless setup button is on the right side. On the forward face is the status display and the actual button. The button momentarily sends an on signal when pressed and released. The display has several pieces of information on it: the date and time are on the bottom of the screen, associated software and number of presses are on top, and the device’s name in Botway and button press status is in the middle. Names are not yet changeable. The button counter uses a handshake (sent/received) mechanism, with number of presses registered by the device on the left and the number of presses registered by the software on the right.

### Foot Pedal.

The Foot Pedal device is very similar in both form and function to the pushbutton device. It has five features as well. The power switch and charging port are on the left side, the wireless setup button is on the right side and the display is on the front face. The display is also the same format as the pushbutton display and the output form is the same, a momentary “on” pulse. The only difference is that the pushbutton device has its button on the front face with the display while the Foot Pedal has a cable linked to a Foot Pedal on the right side next to the wireless setup button. The cord is eight feet long and its exposed length can be change by loosening the hexagonal nut at the base of the cable, inserting or removing excess cable from the inside of the device, and re-tightening the hexagonal nut.

### Interactions with Software, namely Botway.

These devices are meant to be used with Botway; however, any software that reads MQTT will be able to recognize the signals sent by these devices. These devices output momentary “on” pulses which need to be interpreted by the software. The response by the associated system needs to be tailored in the software. RGGI's Wireless Pushbuttons and Foot Pedals work with BotWay over MQTT and be used to signal [Robots](), Start Jobs, Pause/Resume Staging areas, and much more. Pushbuttons can be configured for use with BotWay or just base MQTT communication. Firmware is updateable OTA and configured easily through an Internet Browser. Example uses are detailed here.

### Examples

  1. Used to call a robot to a station.
  2. Send a robot to a drop-off point.
  3. Send basic signal of "on" or "off."