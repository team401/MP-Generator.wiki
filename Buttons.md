# Buttons

### New Path button
This button is used to clear all generated profiles, and all waypoints on the field. 


![New Path button](https://github.com/team401/MP-Generator/blob/master/img/NewPathButton.png)

***

### Export button
This button exports the profiles as JSON files. 
They will be saved in a folder labeled "waypoints", in the project directory
The file contains a list of waypoints JSON objects, starting with the first waypoint in the path. Each waypoint contains an x, y, and angle value. X and Y are in inches, and angle is in degrees. 

![Export button](https://github.com/team401/MP-Generator/blob/master/img/ExportButton.png)

***

### Load Path button
This button loads waypoint JSON files from the field_layouts directory. 
These are automatically generated whenever a file is [saved](#generate-path-button).
When you click on the Load Paths button a file selector dialog will open. Select your desired path from those listed.

![Load Path button](https://github.com/team401/MP-Generator/blob/master/img/LoadPathButton.png)

***

### Save button
This button will save the current path and that trajectory's max velocity, max acceleration, and max voltage. The generated file will contain an array of the path's waypoints, max velocity, max acceleration, max voltage, and reverse flag. The max velocity, acceleration, voltage, and reverse are the last element in the array. 

![Save button](https://github.com/team401/MP-Generator/blob/master/img/SaveButton.png)

***

### Mirror button
This button is used to mirror waypoints over the line y = 13.5 (halfway across the field). This feature is useful for quickly duplicating a path for starting points on opposite sides of the field. 

NOTE: The mirrored path is not automatically saved, so make sure to do so before creating a new path.

![Mirror button](https://github.com/team401/MP-Generator/blob/master/img/MirrorButton.png)
