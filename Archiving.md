Current Location: [Home](https://github.com/ResgreenGroup/Botway-Documentation/wiki/)->[Customizing BotWay](https://github.com/ResgreenGroup/Botway-Documentation/wiki/Customizing-BotWay)->Archiving

# BotWay Archiving
Botway can create copies of important files and store them in zip files. This process can be customized in the BotWay Properties file and a detailed description of how to archive files is provided below. This is done so that, when a change is made to BotWay that leads to a malfunction or a slowdown, BotWay can be restored to an earlier version that was working and keep operations running.
## botway_properties.xml file
The ```<archives>``` section lists and controls the archiving process.  It has the following format:
```xml
   <archives>
      <archive>
         <enabled>true</enabled>
         <name>bw</name>
         <dest>C:/Archive</dest>
         <count>1</count>
         <days>0</days>
         <nextDate>20221031-152110</nextDate>
         <src>
            <path>%dataPath%</path>
            <pattern>*.xml</pattern>
         </src>
      </archive>
   </archives>
```

```<archives\>```
Delineates a list of one or more archives.

```<archive\>```
Defines an Archive. Multiple archives may be created for different uses.

```<enabled\>```
Enables/Disables the archive. If set to "false", the archiver will skip this archive.

```<name\>```
Controls the name of the folder that will hold a copy of the archived files.

```<dest\>```
The folder location where archived files will be created.

```<count\>```
Number of backups of the files to maintain. If more than "count" copies have been created, archiving will remove all copies older than the most recent "count" copies. For example, if set to 3, archiving will keep the most recent 3 archives of the files and delete any older copies.  

```<days\>```
This controls how often, in days, the archive is to be run. For example, if set to 7, archiving will take place every 7 days from last archive. _Note: A value of zero (0) will cause the archive to be run, once and only once, every time Botway is restarted._

```<nextDate\>```
The date of the next archive run. This will be in the form(YYYYMMDD-HHMMSS).  This date only needs to be set once and then is maintained by the archiver.

```<src\>```
Src will hold the path and pattern. These will point to and specify which files you would like to archive.

```<path\>```
Specifies the folder location of the files to be archived. _Note: using %dataPath% will set the path to the same as the "dataPath" entry set at the top of this properties file. Additionally using . or .. refers to the BotWay working folder or the parent of the BotWay working folder, respectively._ 

```<pattern\>```
Specifies the type of files to be archived by name and wildcards. The asterisk (*) and question mark (?) are used as wildcard characters, as they are in Windows and Linux. The asterisk matches any sequence of characters, whereas the question mark matches any single character. For example, a pattern of *.xml would archive all files having an xml extension.

## Sample Archives Section
Below is a sample of a typical archive setup:
```xml
   <archives>
      <archive>
         <enabled>true</enabled>
         <name>settings</name>
         <dest>C:/Archive</dest>
         <count>10</count>
         <days>0</days>
         <nextDate>20221031-152110</nextDate>
         <src>
            <path>%dataPath%</path>
            <pattern>*.xml</pattern>
         </src>
         <src>
            <path>.</path>
            <pattern>*.properties</pattern>
         </src>
      </archive>
      <archive>
         <enabled>true</enabled>
         <name>reports</name>
         <dest>C:/Archive</dest>
         <count>3</count>
         <days>10</days>
         <nextDate>20221212-090100</nextDate>
         <src>
            <path>%dataPath%</path>
            <pattern>*.csv</pattern>
         </src>
      </archive>
      <archive>
         <enabled>true</enabled>
         <name>logs</name>
         <dest>C:/Archive</dest>
         <count>8</count>
         <days>1</days>
         <nextDate>20221212-090200</nextDate>
         <src>
            <path>%dataPath%</path>
            <pattern>monitor.log</pattern>
         </src>
      </archive>
   </archives>
```
The above example has 3 distinct archives: "settings", "reports", "logs". Each archive is described below:

**settings:** This archive has two different sources.  One is set to archive all files in the "data" folder that have an .xml extension. The other is set to archive all files in the BotWay folder that have a .properties extension.  Each source will be archived each time BotWay runs.  BotWay will maintain the most recent 10 copies of these files.

**reports:** set to archive all files in the "data" folder that have an .csv extension every 10 days. BotWay will maintain the most recent 3 copies of these files.

**logs:** set to archive just the monitor.log file in the "data" folder every day. BotWay will maintain the most recent 8 copies of this file.



