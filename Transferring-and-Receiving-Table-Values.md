# WIP
The code for this if fairly similar regardless of what language you are using.  
*Java*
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
 
