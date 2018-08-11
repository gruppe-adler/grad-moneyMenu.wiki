## grad_moneymenu_fnc_setStorage
Makes an object a money storage. Effect is global. Players will be able to store money in and take money from this object.

## Syntax
`[unit, owner] call grad_moneymenu_fnc_setStorage`

unit: Object - The object to make a money storage.  
owner (optional): Object or String - Unit that owns this storage. Only owner will be able to use the storage. If no owner is set, everyone will have access. If string is used, this has to be the unit's UID.

## Example
```sqf
[this] call grad_moneymenu_fnc_setStorage;
[box1, soldier1] call grad_moneymenu_fnc_setStorage;
[box2, "76561198653320063"] call grad_moneymenu_fnc_setStorage;
```

## Additional information
If you want to use the `player` variable, this function will only work if player is not null. This means that you can't use it during mission initialization.