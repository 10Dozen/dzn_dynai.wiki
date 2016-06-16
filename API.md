

***
##### dzn_fnc_dynai_activateZone
`@ZoneLogic call dzn_fnc_dynai_activateZone`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: NULL`
<br /><br />Activates given zone (spawn units, set group waypoints)

##### dzn_fnc_dynai_isActive
`@IsActive? = @ZoneLogic call dzn_fnc_dynai_isActive`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: BOOLEAN (true - if zone was activated, false - if zone is inactive)`
<br /><br />Return true if zone was already activated