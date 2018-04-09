# Buttons

### Generate Path button
This button is used to actually generate the motion profiles from the waypoints on the field.
If you wish to revise your path after generating the profile, simply click the now renamed "Waypoints" button. This will take you back to your waypoints for adjustment. To regenerate the profile, simply click "Generate Path" again.

NOTE : This does not export the profiles. All it does is generate them. For exporting see [Export button](#export-button).

![Generate Path button](https://github.com/team401/MP-Generator/blob/master/img/GeneratePathButton.png)

***

### New Path button
This button is used to clear all generated profiles, and all waypoints on the field. 


![New Path button](https://github.com/team401/MP-Generator/blob/master/img/NewPathButton.png)

***

### Export button
This button exports the profiles as .csv files. 
They will be saved in whatever directory is in the File Path text field and are named whatever in entered in the Name text field.
The format is as follows - 

Total position (inches), Velocity (in/s), Timestep (milliseconds), Acceleration (i/s/s), Heading (degrees)

![Export button](https://github.com/team401/MP-Generator/blob/master/img/ExportButton.png)

***

### Load Path button
This button loads waypoint .csv files from the Waypoints directory. 
These are automatically generated whenever a file is [generated](#generate-path-button).
When you click on the Load Paths button a file selector dialog will open. Select your desired path from those listed.

This button can also be used for mass file exports. This can be useful if you have changed one or more of your settings, and now need to re-generate all of your profiles. To use this feature, simply hold the shift key down while pressing the load button. A folder selector dialoug should appear. Navigate to the folder containing your waypoint files and click "Ok". The program will now re-generate and export all of your files to the directory specified in the [directory text field]

![Load Path button](https://github.com/team401/MP-Generator/blob/master/img/LoadPathButton.png)

***

### Save button
This button is used to save settings that will remain constant from once instance of the program to the next. They are usually characteristics of each robot. These settings can be found in the config.cfg file.

NOTE: Despite what values in the Settings text fields may say, they are not update until Save is clicked. Make it a habit to click Save after any changes are made to the settings. 

![Save button](https://github.com/team401/MP-Generator/blob/master/img/SaveButton.png)

***

### File Path button
This button opens a folder selector dialog that allows a user to select a custom folder to export the profile .csv files to. This is useful for [exporting](#export-button) directly into a robot project directory. It will display this new path in the File Path text field.
If this button is not utilized, the profiles will export into the profilecsv directory located in the project's home directory. 
![File Path button](https://github.com/team401/MP-Generator/blob/master/img/FileButton.png)

***

### Velocity button
This button switches the view from the Field to Velocity graphs. By using the Center, Left, and Right velocity buttons, users can view all available graphs of the robots motion.

While in Velocity mode, this button will display "Path" and can be clicked to return to the field view. 
 
This button cannot be pressed until a path is [generated](#generate-path-button). 

![Velocity button](https://github.com/team401/MP-Generator/blob/master/img/VelocityButton.png)

***

### Mirror button
This button is used to mirror waypoints over the line x = 13.5 (halfway across the field). This feature is useful for quickly duplicating a path for starting points on opposite sides of the field. 

NOTE: This does not effect the profiles once they are generated! To use this feature it must be in waypoint editing mode. Also this feature will not rename your profile, so you must be sure to do this before exporting the mirrored path. 

![Mirror button](https://github.com/team401/MP-Generator/blob/master/img/MirrorButton.png)
