
These are the white boxes located to the left of the window. They are used mostly for settings and file generation.

## Input fields

### Profile Name
This is where you enter the name of your profile. This needs to be done before you [export](https://github.com/team401/MP-Generator/wiki/Buttons/#export-button), but does not need to be done for a profile to be generated. If you attempt to export a profile without a name, these field will turn red, and the export button will say you need a name. This will not clear until a name is entered. 

![Name](https://github.com/team401/MP-Generator/blob/master/img/NameField.png)

## Settings
These are values needed to generate a profile, but stay consistent between one path and the next. The values for these can be edited in the software, or manually by editing the config.cfg file at the project's root. 

### Robot Width
This is the track width of your robot for the purposes of profile generation in feet. It is recommended that you use empirical track width, not theoretical track width for this (See [this](https://www.chiefdelphi.com/forums/showthread.php?t=161828&page=2) for more information).

![Robot Width](https://github.com/team401/MP-Generator/blob/master/img/WidthField.png)

***

### Timestep
This is the amount of time between each point or line in the profile. This is measured in milliseconds and will be included in the generated .csv file.

![Timestep](https://github.com/team401/MP-Generator/blob/master/img/TimestepField.png)

***

### Max Velocity
This is the highest velocity the profile can reach, in meters.
NOTE: In the current version of pathfinder, the max velocity can be exceeded in turns.

![Max Velocity](https://github.com/team401/MP-Generator/blob/master/img/MaxVelocityField.png)

***

### Max Acceleration
This is the highest value the robot can accelerate at, in meters. 

![Max Acceleration](https://github.com/team401/MP-Generator/blob/master/img/MaxAccelField.png)

*** 

### Max Jerk
This the highest value the robot can increase acceleration by, in meters. 

![Max Jerk](https://github.com/team401/MP-Generator/blob/master/img/MaxJerkField.png)

***

## File Path
This is the file path that the profiles will export to. Use the [File Path Button](https://github.com/team401/MP-Generator/wiki/Buttons/#file-path-button) to enter this path, and it will be displayed in this text field, or you can enter it manually. 
NOTE: This resets upon closing the window. Remember to set this correctly before you start exporting profiles.

![Path](https://github.com/team401/MP-Generator/blob/master/img/FilePathField.png)