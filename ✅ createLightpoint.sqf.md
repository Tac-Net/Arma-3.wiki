# [Link to file](https://github.com/Tac-Net/Arma-3/blob/main/Scripts/L/fillMedicalCrate.sqf)
# Color Picker

You need an [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp) to define the color you want.

# Usage
A lightpoint is spawned at the position of another object.

Dieser Befehl ist in die `init.sqf` oder die gewünschte `*.sqf` zu schreiben.
```sqf
{ null = [examplePosition, 1, [255, 255, 255], [255,255,255], true] execVM "scripts\createLightpoint.sqf" } remoteExec ["call", -2];
```

## Parameters
```sqf
_lightPosition = set item name
_lightBrightness =  any number. The higher the brigher.
_lightColor = array [x,y,z] with rgb values between 0 and 255. This is for things like reflections on weapons. 
_lightAmbientColor = array [x,y,z] with rgb values between 0 and 255. This is the main visual color.
_boolDayLight = true or false if Lightpoint should be visible during the day.
```

## Information
The file needs to be remote executed via `["call", -2]` since [Lightpoint](https://community.bistudio.com/wiki/Lightpoint_Tutorial) requires local execution. `-2` forces execution everywhere except on the server.

## Colors
### Fire
```sqf
[burningVehicle, 0.07, [255, 20, 10], [255, 20, 0], true]
```