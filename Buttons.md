# Buttons

All buttons are located on the left side of the window and are used to control various file dialogues, settings, and convenient features. 

### New Path button
This button is used to clear all generated profiles, and all waypoints on the field. 

***

### Export button
This button exports the profiles as JSON files. 
They will be saved in a folder labeled "waypoints", in the project directory
The file contains a list of waypoints JSON objects, starting with the first waypoint in the path. Each waypoint contains an x, y, and angle value. X and Y are in inches, and angle is in degrees. 

***

### Load Path button
This button loads waypoint JSON files from the field_layouts directory. 
These are automatically generated whenever a file is [saved](#save-button).
When you click on the Load Paths button a file selector dialog will open. Select your desired path from those listed.

***

### Save button
This button will save the current path and that trajectory's max velocity, max acceleration, and max voltage. The generated file will contain an array of the path's waypoints, max velocity, max acceleration, max voltage, and reverse flag. The max velocity, acceleration, voltage, and reverse are the last element in the array. 

***

### Mirror button
This button is used to mirror waypoints over the line y = 13.5 (halfway across the field). This feature is useful for quickly duplicating a path for starting points on opposite sides of the field. 

NOTE: The mirrored path is not automatically saved, so make sure to do so before creating a new path.

***

### Open Settings button
This will open a settings panel on the main window which can be closed by pressing the same button which will not be labelled "Close Settings". It will also reveal the save settings button.

***

### Save settings button
This button will save the settings currently displayed in the settings text fields. Settings will NOT be saved until this button is pressed, so make sure to save your changes. 