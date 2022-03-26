Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Tutorials](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials)->[BotWay Initial Configuration](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Tutorials-BotWay-Initial-Configuration)

## Summary
BotWay requires some basic configuration when it is first installed and run. You should change the Admin and Operator passwords in the [Settings Menu](#) from the default passwords. Then you should set the [Network Settings](#) in the "botway.properties" file and confirm proper connectivity to the Network and MQTT. Further down the page is a step by step guide for each of these procedures. For more information about specifics of the [Settings Menu](#) visit it's individual page.

### Step 1. Setting Access Level <a name="AccessLevels">Passwords</a>

#### What are the Access Levels and Privilege's?
Access Levels are used in Botway to limit the access to settings or features to specific users. When you first install a fresh copy of Botway you will find the edit and settings menus are locked (greyed) out. This is because there are 3 levels of access for users. By default Botway starts in Monitor Mode. The table below shows the various features of each access level.

| Privilege | Admin  | Operator | Monitor |
| ------------- | ------------- | ------------- | ------------- |
| Dashboard Tab | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark: |
| Monitor Tab | :heavy_check_mark: | :heavy_check_mark:  | :heavy_check_mark: |
| Logs  | :heavy_check_mark:  | :heavy_check_mark: | :heavy_check_mark: |
| Send Go, Stop, Route | :heavy_check_mark: | :heavy_check_mark: | ❌ |
| Take Robot Offline | :heavy_check_mark: | :heavy_check_mark: | ❌ |
| Add/Remove Job. | :heavy_check_mark: | :heavy_check_mark: | ❌ |
| Tag Layout | :heavy_check_mark: | ❌ | ❌ |
| Edit Buttons | :heavy_check_mark: | ❌ | ❌ |
| Edit Trigger | :heavy_check_mark: | ❌ | ❌ |
| Edit Cycle Defs. | :heavy_check_mark: | ❌ | ❌ |
| Settings Menu | :heavy_check_mark: | ❌ | ❌ |

In order to change the default password, edit tags, triggers, etc you need to login as Admin. The login menu is located under File/Login. The default Admin password is **RGGI!!**

1. Select Login

![BotwayLoginSmall](https://user-images.githubusercontent.com/90460540/158836515-4db6150e-c579-4157-95d6-e674094f7430.PNG)
![BotwayLoginSmall Shadow](https://user-images.githubusercontent.com/90463213/160250335-3e5e9d87-3ef1-4355-8435-229d5f80c844.png)

2. Enter the Admin access level password 

![BotwayLoginDefault](https://user-images.githubusercontent.com/90460540/158836558-0d6c2cc7-33ee-4e15-8247-728018988301.PNG)
![BotwayLoginDefault Shadow](https://user-images.githubusercontent.com/90463213/160250423-11379ae7-1f31-4776-bbaf-0227e7d0335b.png)

3. Check that Settings and Edit menu are now unlocked and accessible

![BotwayLoginAdminSuccess](https://user-images.githubusercontent.com/90460540/158836604-cc327d26-4696-44e1-b5d1-00706fc20274.PNG)

![BotwaySettingsMenu](https://user-images.githubusercontent.com/90460540/158838315-afff6b60-0524-4c87-9cce-cc502acb53f6.PNG)

4. Change the default Admin password by entering and confirming a new password under the Admin Login section and click OK to save it.

![LoginPasswordChange](https://user-images.githubusercontent.com/90460540/158838345-d942a77e-ca41-40d5-a784-e33634917411.PNG)
***

### Step 2. Changing Properties and <a name="PropsSettings">Settings</a>

#### Changing Settings
BotWay has a graphical settings menu that can safely edit many of the properties stored in "botway.properties". If you prefer to change the file manually skip this section. However we recommend using the settings menu.
#### 1. Make sure you are logged in as Admin. The Login menu is located under File/Login.
![BotwayLoginAdminSuccess](https://user-images.githubusercontent.com/90460540/158839544-976f8cbf-f72b-4867-9329-48d4f241f1fe.PNG)
#### 2. Click Settings under File/Settings
![BotwaySettingsDefault](https://user-images.githubusercontent.com/90460540/158839791-8fa42a44-198f-4ecb-9c85-6be093c2b0c4.PNG)
#### 3. Change the Settings
Below is an explanation for each of the settings you can control from the settings menu.
* Logo Image
    * You can change the Logo that is displayed in the upper section of BotWay.
* Map Image
    * You can change the Map image that is displayed behind your Tags on the Dashboard Tab.
    * Instructions here: [Changing Map Images](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Changing-Map-Images)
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
    * More Information: [Setting Access Level Passwords](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Setting-Access-Level-Passwords)


#### Changing the "botway.properties" File
1. "botway.properties" is an XML file used to control the configuration of Botway. Some items are also controllable via the File/Settings menu in Botway. You can edit either way.
    - NOTE: If you manually edit the file, outside of Botway, please restart Botway to see your changes reflected.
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
        - ![layout-3aWhiteBG](https://user-images.githubusercontent.com/73597118/158663554-abdd87a1-fbaf-4536-bc5a-fb2e0227f44c.png)
2. Add the image to the images folder in your Botway<Version Num> folder.
    - Example File Path: C:\Users\RGGI\Desktop\BotWay.V2.4.0\images\
    - ![MapSaveLocation](https://user-images.githubusercontent.com/73597118/158664136-ab1aaf38-c9d8-4618-8f5a-7665faa5dff7.PNG)
3. Change the map image under File/Settings in Botway to match your new map file name. 
    - ![MapSettings](https://user-images.githubusercontent.com/73597118/158664556-7ac8a93e-7bfe-453c-9f75-a82fd335e2cc.PNG)
4. Click OK to load your new map file as the background image in Botway.
    - NOTE: You must re-adjust your Tag locations on screen after changing your background image.
***

### Step 4. Confirming Nwtwork/Server <a name="ConfirmNetwork">Communication</a>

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

***