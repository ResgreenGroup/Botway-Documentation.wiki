## Changing Settings
Botway has a graphical settings menu that can safely edit many of the properties stored in "botway.properties". If you prefer to change the file manually skip this section. However we recommend using the settings menu.
#### 1. Make sure you are logged in as Admin. The Login menu is located under File/Login.
![BotwayLoginAdminSuccess](https://user-images.githubusercontent.com/90460540/158839544-976f8cbf-f72b-4867-9329-48d4f241f1fe.PNG)
#### 2. Click Settings under File/Settings
![BotwaySettingsDefault](https://user-images.githubusercontent.com/90460540/158839791-8fa42a44-198f-4ecb-9c85-6be093c2b0c4.PNG)
#### 3. Change the Settings
Below is an explanation for each of the settings you can control from the settings menu.
* Logo Image
    * You can change the Logo that is displayed in the upper section of Botway.
    * ![LogoSetting](https://user-images.githubusercontent.com/90460540/158840598-0c7bfa63-c18e-420b-a584-0b515ae78a85.PNG)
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


## Changing the "botway.properties" File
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


![324751](https://user-images.githubusercontent.com/73597118/158660490-20482ed3-a171-4d34-91c3-5084571937a4.png)