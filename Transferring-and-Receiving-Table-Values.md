# WIP
The code for this if fairly similar regardless of what language you are using.  
## Java (roboRio code)
```java 
NetworkTable visionTable = NetworkTableInstance.getDefault().getTable("Vision Table");
``` 
this will return a table that we can use to place entries in.  To add an entry, simply do:
```java
NetworkTableEntry xLoc = visionTable.getEntry("XLocation");
```
To set the entry to a value, do: 
```java
xLoc.setBoolean(true);
```
To retrieve a value, do 
```java
xLoc.getBoolean(boolean bool); 
```
where ```bool``` is the default return value.
I am currently working on a class that makes handling network tables easier, so stay tuned.
## Python (client code)
This code can be ran on any co-processor
Pre-requisites: 
    * Be connected to the robot router.  This can be done via ethernet or wifi.
    * pynetworktables must be installed
```python
from networktables import NetworkTables

#follow FIRST ip naming conventions
#if team # is 4488, ip is 10.44.88.2

ip = '10.64.43.2'
NetworkTables.initialize(ip)
table = NetworkTables.getTable('SmartDashboard')
while True:
table.putNumber('arbitraryEntryName', 4488)
```

When actually using real code, you'll be pushing new values every time the loop is called, in which case just repeat the last line.

 
