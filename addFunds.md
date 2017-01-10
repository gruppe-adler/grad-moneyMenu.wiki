## grad_moneymenu_fnc_addFunds
Adds funds to or detracts funds from a unit. Effect is global.

## Syntax
`[unit, amount] call grad_moneymenu_fnc_addFunds`

unit: Object - The unit or storage object to add or detract from.  
amount: Number - The amount to add. Negative value to detract. Total funds will never go below 0.

## Example
```sqf
[this, -2000] call grad_moneymenu_fnc_addFunds;
[storageBox, 100] call grad_moneymenu_fnc_addFunds;
```