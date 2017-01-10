## grad_moneymenu_fnc_setCanSendDirectly
Sets if unit can send money directly to other players' wallets without the use of an ATM. Overwrites default value from config. Effect is global.

## Syntax
`[unit, canSend] call grad_moneymenu_fnc_setCanSendDirectly`

unit: Object - The unit to allow/disallow giving money.  
canSend: Bool - Allow or disallow giving money.

## Example
```sqf
[this, false] call grad_moneymenu_fnc_setCanSendDirectly;
[player, true] call grad_moneymenu_fnc_setCanSendDirectly;
```