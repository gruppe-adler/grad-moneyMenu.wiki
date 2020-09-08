## grad_moneymenu_fnc_addFunds
Adds funds to or detracts funds from a unit. Effect is global.

## Syntax
`[unit, amount, addToBankAccount] call grad_moneymenu_fnc_addFunds`

unit: Object - The unit or storage object to add or detract from.  
amount: Number - The amount to add. Negative value to subtract. Total funds will never go below 0.  
addToBankAccount: Bool - Optional (default: false). Use `true` to directly add or subtract from the unit's bank account.

## Example
```sqf
[this, -2000] call grad_moneymenu_fnc_addFunds;
[storageBox, 100] call grad_moneymenu_fnc_addFunds;
[player, 1500, true] call grad_moneymenu_fnc_addFunds;
```