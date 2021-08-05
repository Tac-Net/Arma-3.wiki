# Add Door Breach
If you want to barricade a door with an object, but want to be able to blow it open, you need an event handler to do so.
# Usage

Add the following line to the `init`-line of an object.
```sqf
this addEventHandler ["Killed", { 
  params ["_unit"]; 
  deleteVehicle _unit; 
 bdg_1 animateSource ["Door_1_sound_source", 1]; 
}];
```