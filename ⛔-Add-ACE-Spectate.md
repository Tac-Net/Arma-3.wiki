# Color Picker

You may need an [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp) to define the color you want.  
Color" can be changed to a hex value of your choice

# Usage

Add the following line to the `init`-line of an object.
```sqf
this addAction ["<t color='#ff0000'>Zuschauen</t>",{[true, false, false] call ace_spectator_fnc_setSpectator}];
```