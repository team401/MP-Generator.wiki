# Controls

## Buttons

### Generate Path button
This button is used to actually generate the motion profiles from the waypoints on the field.
Once you generate the profiles, you will not be able to revise your waypoints without creating a new path (see [New Path button](#new-path-button))

NOTE : This does not export the profiles. All it does is generate them. For exporting see [Export button](#export-button).

![Generate Path button](https://github.com/team401/MP-Generator/blob/master/img/GeneratePathButton.png)

***

### New Path button
This button is used to clear all generated profiles, and all waypoints on the field. 
This is the only way to revise waypoints after generating a profile without exporting the profiles.

![New Path button](https://github.com/team401/MP-Generator/blob/master/img/NewPathButton.png)

***

### Export button
This button exports the profiles as .csv files. 
They will be saved in whatever directory is in the File Path text field and are named whatever in entered in the Name text field.
The format is as follows - 

Total position (revolutions), Velocity (rpm), Timestep (milliseconds), Acceleration (rpm), Heading (degrees)

![Export button](https://github.com/team401/MP-Generator/blob/master/img/ExportButton.png)

***

### Load Path button
This button loads waypoint .csv files from the Waypoints directory. 
These are automatically generated whenever a file is [generated](#generate-path-button).
When you click on the Load Paths button a file selector dialog will open. Select your desired path from those listed.

![Load Path button](https://github.com/team401/MP-Generator/blob/master/img/LoadPathButton.png)

***

### Save button
This button is used to save settings that will remain constant from once instance of the program to the next. They are usually characteristics of each robot. 

NOTE: Despite what values in the Settings text fields may say, they are not update until Save is clicked. Make it a habit to click Save after any changes are made to the settings. 

![Save button](https://github.com/team401/MP-Generator/blob/master/img/SaveButton.png)

***

### File Path button
This button opens a folder selector dialog that allows a user to select a custom folder to export the profile .csv files to. This is useful for [exporting](#export-button) directly into a robot project directory. It will display this new path in the File Path text field.
If this button is not utilized, the profiles will export into the profilecsv directory located in the project's home directory. 
![File Path button](https://github.com/team401/MP-Generator/blob/master/img/FileButton.png)

***

### Blue Alliance button
This button will switch the color of the platform to represent the blue alliance. It does not effect the generation of profiles in any way.


### Red Alliance button
This button will switch the color of the platform to represent the red alliance. It does not effect the generation of profiles in any way.


### Velocity button
This button switches the view from the Field to Velocity graphs. By using the Center, Left, and Right velocity buttons, users can view all available graphs of the robots motion.

While in Velocity mode, this button will display "Path" and can be clicked to return to the field view. 
 
This button cannot be pressed until a path is [generated](#generate-path-button). 



