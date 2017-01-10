## grad_moneymenu_fnc_setTransferToSides
Sets the sides that a unit can do a bank transfer to in addition to its own side. Will overwrite default values ffrom config. Global effect.

## Syntax
`[unit, sides] call grad_moneymenu_fnc_setTransferToSides`

unit: Object - The unit that this applies to.  
sides: Array - The sides that this unit will be able to transfer to. If array is empty, unit will only be able to do transfers to own side.

## Example
```sqf
[this,[]] call grad_moneymenu_fnc_setTransferToSides;
[player, [east,west,independent,civilian]] call grad_moneymenu_fnc_setTransferToSides;
```