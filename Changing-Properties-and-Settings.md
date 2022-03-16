# Changing the "botway.properties" File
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