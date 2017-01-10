## grad_moneymenu_fnc_setCanTakeFromSurrendered
Sets if unit can take money from surrendered or captive units. Overwrites default value from config. Effect is global.

## Syntax
`[unit, canTake] call grad_moneymenu_fnc_setCanTakeFromSurrendered`

unit: Object - The unit to allow/disallow taking money from surrendered or captive units.  
canTake: Bool - Allow or disallow taking money from surrendered or captive units.

## Example
```sqf
[this, false] call grad_moneymenu_fnc_setCanTakeFromSurrendered;
[player, true] call grad_moneymenu_fnc_setCanTakeFromSurrendered;
```