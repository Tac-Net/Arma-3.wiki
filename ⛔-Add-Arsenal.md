# Usage

Attach an ACE Arsenal to an object.  
Write the command in the `init`-line of your object.
```
 * 0: Box <OBJECT>
 * 1: Unit to open ACE Arsenal on <OBJECT>
 * 2: Ignore virtual items and fill ACE Arsenal <BOOL> (optional)
 ```
## Single Arsenal
```sqf
[myObject, true] call ace_arsenal_fnc_initBox;
```
## Multiple Arsenals

```sqf
{
    [_x, true] call ace_arsenal_fnc_initBox;
} forEach [my,object,list];
```

```sqf
myObjectList = [lots, of, objects];

{
    [_x, true] call ace_arsenal_fnc_initBox;
} forEach [myObjectList];
```

## Whitelisted Arsenal

```sqf
[myObject, ["array", "of", "items"]] call ace_arsenal_fnc_initBox;
```

## Player Arsenal
Opens ACE Arsenal for yourself 
```sqf
[player, player, true] call ace_arsenal_fnc_openBox;
```