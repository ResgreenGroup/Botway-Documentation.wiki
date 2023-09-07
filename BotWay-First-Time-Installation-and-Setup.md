Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[First Time Setup](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-First-Time-Installation-and-Setup)

## BotWay Associated Software Installation
If you are using a preconfigured Computer Image or Kiosk from RGGI it will be preconfigured already and tested. Otherwise, follow the instructions listed below. 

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

## BotWay Initial Setup

### Step 1. Setting Access Level <a name="AccessLevels">Passwords</a>

#### What are the Access Levels and Privilege's?
Access Levels are used in Botway to limit the access to settings or features to specific users. When you first install a fresh copy of Botway you will find the edit and settings menus are locked (greyed) out. This is because there are 3 levels of access for users. By default Botway starts in Monitor Mode. The table below shows the various features of each access level.

| Privilege | Admin  | Operator | Monitor <br />(logged out)|
| ------------- | :-------------: | :-------------: | :-------------: |
| Settings Menu | :heavy_check_mark: | ❌ | ❌ |
| Show Monitor | :heavy_check_mark: | :heavy_check_mark:| ❌ |
| Send Go| :heavy_check_mark:  | ❌ | ❌ |
| Send Stop| :heavy_check_mark:  | ❌ | ❌ |
| Send Route| :heavy_check_mark:  | ❌ | ❌ |
| Take Robot Offline| :heavy_check_mark:  | ❌ | ❌ |
| Show Logs| :heavy_check_mark:  | ❌ | ❌ |
| Rename Robot/Device| :heavy_check_mark:  | ❌ | ❌ |
| Remove Robot/Device| :heavy_check_mark:  | ❌ | ❌ |
| Add Job| :heavy_check_mark:  | :heavy_check_mark:| ❌ |
| Remove Job| :heavy_check_mark:  | :heavy_check_mark:| ❌ |
| Set Job Status| :heavy_check_mark:  | :heavy_check_mark:| ❌ |
| Set Job Priority| :heavy_check_mark:  | :heavy_check_mark:| ❌ |
| Set Staging Status| :heavy_check_mark:  | :heavy_check_mark:| ❌ |
| Tag Layout| :heavy_check_mark:  | ❌ | ❌ |
| Edit Tags| :heavy_check_mark:  | ❌ | ❌ |
| Edit Routes| :heavy_check_mark:  | ❌ | ❌ |
| Edit Buttons| :heavy_check_mark:  | ❌ | ❌ |
| Edit Triggers| :heavy_check_mark:  | ❌ | ❌ |
| Edit Cycles| :heavy_check_mark:  | ❌ | ❌ |
| Close BotWay| :heavy_check_mark:  | :heavy_check_mark:| :heavy_check_mark:|

In order to change the default password, edit tags, triggers, etc you need to login as Admin. The login menu is located under File/Login. The default Admin password is **RGGI!!**

1. Select Login

![BotwayLoginSmall Shadow](https://user-images.githubusercontent.com/90463213/160250524-644c3e52-5540-45a0-8f4d-fed43f40f7b9.png)

2. Enter the Admin access level password 

![BotwayLoginDefault Shadow](https://user-images.githubusercontent.com/90463213/160250674-275c388b-bf12-4aa0-8ff6-a7bf9bb75371.png)

3. Check that Settings and Edit menu are now unlocked and accessible

![BotwayLoginAdminSuccess Shadow](https://user-images.githubusercontent.com/90463213/160250809-5b8b791f-5efa-45fb-89f5-dbb115bca84e.png)

![BotwaySettingsMenu Shadow](https://user-images.githubusercontent.com/90463213/160250915-420442ee-fdcb-4d78-bcc6-5fa16d3444bb.png)

4. Change the default Admin password by entering and confirming a new password under the Admin Login section and click OK to save it.

![LoginPasswordChange Shadow](https://user-images.githubusercontent.com/90463213/160251012-e8675e9b-69ab-4ac3-b8fe-36c09f209a09.png)
***

### Step 2. Changing Properties and <a name="PropsSettings">Settings</a>

#### Changing Settings
#### BotWay has a graphical settings menu that can safely edit most of the properties stored in "botway.properties".
Note: A few properties, reserved for advanced settings, can only be change manually in the file. Only a qualified technician should edit the file directly._
#### 1. Make sure you are logged in as Admin. The Login menu is located under File/Login.
![BotwayLoginAdminSuccess Shadow](https://user-images.githubusercontent.com/90463213/160250809-5b8b791f-5efa-45fb-89f5-dbb115bca84e.png)
#### 2. Click Settings under File/Settings
![BotwaySettingsMenu Shadow](https://user-images.githubusercontent.com/90463213/160250915-420442ee-fdcb-4d78-bcc6-5fa16d3444bb.png)
#### 3. Change the Settings
Below is an explanation for each of the settings you can control from the settings menu.
* Logo Image
    * You can change the Logo that is displayed in the upper section of BotWay.
* Map Image
    * You can change the Map image that is displayed behind your Tags on the Dashboard Tab.
    * Instructions here: [Changing Map Images](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-First-Time-Installation-and-Setup#step-3-changing-map-images)
* Colors
    * You can change the Color of the text for Vehicles(robots) and Tags
* Job Queue
    * Completed Rows represents the number of Completed Jobs to be displayed at the top of the job queue.
    * Colors can be set for the various Job statuses Queued, Active, Staged or Completed.
* Monitor
    * The Monitor Tab can be enabled or disabled by the Show Monitor setting.
    * Lines controls the maximum number of lines to keep in the monitor window before throwing away the oldest messages (does NOT affect logs)
* Logs
    * Status Log Lines and Error Log Lines controls how many lines are visible in the log windows. The actual Log files do NOT truncate.
* Login
    * You can change the passwords for each access level under the Login section. You must type the new password and confirm it.
    * The OK button will be greyed out if the new password and confirmation do NOT match.
    * More Information: [Setting Access Level Passwords](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-First-Time-Installation-and-Setup#step-1-setting-access-level-passwords)


#### Changing the "botway.properties" File
1. "botway.properties" is an XML file used to control the configuration of Botway. Most items are controllable via the File/Settings menu in Botway. Direct editing of this file should only be done by qualified technicians.
    - NOTE: If you intend manually edit the file, make sure BotWay is closed before edits are made.
    - Example File Path: C:\Users\RGGI\Desktop\BotWay.V2.4.0\botway.properties
    - Default file: 
    - ```
      <properties rev="1">
          <cheatCode>1</cheatCode>
          <monitor>true</monitor>
          <monitorLimit>300</monitorLimit>
          <statusLogDisplayLines>55</statusLogDisplayLines>
          <errorLogDisplayLines>55</errorLogDisplayLines>
          <zoom>0.89</zoom>
          <mainRightSplit>1128</mainRightSplit>
          <logo>images\Logo.png</logo>
          <image>images\layout-3a.png</image>
          <mapHeaderColor>-16776961</mapHeaderColor>
          <mapFooterColor>-10066330</mapFooterColor>
          <jobsCompletedRows>5</jobsCompletedRows>
          <jobsQueuedColor>-3355444</jobsQueuedColor>
          <jobsActiveColor>-16711936</jobsActiveColor>
          <jobsStagedColor>-3342592</jobsStagedColor>
          <jobsCompletedColor>-6710887</jobsCompletedColor>
          <asar>true</asar>
          <asarRows>2</asarRows>
          <asarColumns>8</asarColumns>
          <asarInColor>-3342388</asarInColor>
          <asarOutColor>-3355393</asarOutColor>
          <mqtt>
              <host>127.0.0.1</host>
              <port>1883</port>
	      <user/>
	      <pass/>
          </mqtt>
          <robotInfo>
	      <robot>
	          <type>AGV</type>
	      </robot>
	      <robot>
		  <type>AMR</type>
	      </robot>
	      <robot>
		  <type>BigBuddy</type>
	      </robot>
	      <robot>
		  <type>PullBuddy</type>
	      </robot>
	      <robot>
		  <type>LilBuddy</type>
	      </robot>
	      <robot>
		  <type>Fred</type>
	      </robot>
          </robotInfo>
          <deviceInfo>
	      <devi ce>
		  <type>Button</type>
	      </device>
	      <device>
		  <type>StackLight</type>
	      </device>
	      <device>
		  <type>LedBar</type>
	      </device>
	      <device>
		  <type>Lift</type>
	      </device>
	      <device>
		  <type>ProxSensor</type>
	      </device>
          </deviceInfo>
      </properties> 
      ```
***

### Step 3. Changing Map <a name="MapImages">Images</a>

1. Create an image of your Tape/Map Layout in .png format.
    - Recommended Resolution for Maps should be 1250px x 700px, However Botway will leave your image aspect ratio as is so it will display, but may not fully fill in the screen space otherwise.
    - Example Map Below:
    -![layout-3aWhiteBG Shadow](https://user-images.githubusercontent.com/90463213/160251411-9ddaf09c-bb5f-4225-960f-f8d2fafe2555.png)
2. Add the image to the images folder in your Botway<Version Num> folder.
    - Example File Path: C:\Users\RGGI\Desktop\BotWay.V2.4.0\images\
    -![MapSaveLocation Shadow](https://user-images.githubusercontent.com/90463213/160251672-0fd1fbe8-bb81-4d7c-9984-c7f9cd6575ad.png)
3. Change the map image under File/Settings in Botway to match your new map file name. 
    - ![MapSettings Shadow](https://user-images.githubusercontent.com/90463213/160251791-a8be4d87-e8dd-4780-b91f-c9cbee77b5af.png)
4. Click OK to load your new map file as the background image in Botway.
    - NOTE: You must re-adjust your Tag locations on screen after changing your background image.
***

### Step 4. Confirming Network/Server <a name="ConfirmNetwork">Communication</a>

1. Access the "botway.properties" file in your Botway folder
    - More Information Here: [Changing Properties and Settings](https://github.com/ResgreenGroup/Botway-Documentation/wiki/BotWay-First-Time-Installation-and-Setup#step-2-changing-properties-and-settings)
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

![BotwayMqttConnectSuccess Shadow](https://user-images.githubusercontent.com/90463213/160251873-bc74f11a-e46e-4733-bed8-716e5032131c.png)
