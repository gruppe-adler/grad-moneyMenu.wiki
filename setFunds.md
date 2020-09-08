## grad_moneymenu_fnc_setFunds
Sets funds of a unit. Effect is global.

## Syntax
`[unit, amount, setBankAccount] call grad_moneymenu_fnc_setFunds`

| Parameter | Explanation |
|-----|-----|
| unit | Object - The unit or storage object to set the funds of.   |
| amount | Number - The amount to set the funds of the unit to.  
| setBankAccount (optional) | Bool - (default: false). Use `true` to set the funds of the unit's bank account instead of his wallet.

## Example
```sqf
[soldier1, 2000] call grad_moneymenu_fnc_setFunds;
[soldier2, 1337, true] call grad_moneymenu_fnc_setFunds;
```
