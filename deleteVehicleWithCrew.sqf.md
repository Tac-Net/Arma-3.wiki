# [Link to file](https://github.com/Tac-Net/Arma-3/blob/main/Scripts/Vehicles/General%20Vehicles/deleteVehicleWithCrew.sqf)
# Usage
This command is to be written into `init.sqf` or the desired `*.sqf`.  
Write in `[]` even if only one vehicle.

## Single vehicle
```sqf
[[helicopter]] execVM "scripts\deleteVehicleWithCrew.sqf";
```
## Multiple vehicles
```sqf
[[car, helicopter, boat]] execVM "scripts\deleteVehicleWithCrew.sqf";
```
## this
```sqf
[[this]] execVM "scripts\deleteVehicleWithCrew.sqf";
```