## grad_moneymenu_fnc_setCanTakeFromDead
Sets if unit can take money from dead units. Overwrites default value from config. Effect is global.

## Syntax
`[unit, canTake] call grad_moneymenu_fnc_setCanTakeFromDead`

unit: Object - The unit to allow/disallow taking money from the dead.  
canTake: Bool - Allow or disallow taking money from the dead.

## Example
```sqf
[this, false] call grad_moneymenu_fnc_setCanTakeFromDead;
[player, true] call grad_moneymenu_fnc_setCanTakeFromDead;
```