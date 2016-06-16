### DynAI Basic Functions
- [dzn_fnc_dynai_activateZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_activatezone)
- [dzn_fnc_dynai_isActive](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_isactive)
- [dzn_fnc_dynai_moveZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_movezone)
- [dzn_fnc_dynai_addNewZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_addnewzone)
- [dzn_fnc_dynai_getZoneKeypoints](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getzonekeypoints)
- [dzn_fnc_dynai_setZoneKeypoints](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_setzonekeypoints)
- [dzn_fnc_dynai_getGroupTemplates](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getgrouptemplates)
- [dzn_fnc_dynai_setGroupTemplates](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_setgrouptemplates)
- [dzn_fnc_dynai_getZoneVar](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getzonevar)
- [dzn_fnc_dynai_getGroupVar](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getgroupvar)

### DynAI Behavior Functions

***
### DynAI Basic Functions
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
<br /><br />Return true if zone was already activated.

##### dzn_fnc_dynai_moveZone
`[@Zone, @Pos3d, @Direction] call dzn_fnc_dynai_moveZone`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: POS3d or OBJECT	- New position of the zone as Pos3d or object`
<br />`2: NUMBER	- (Optional) New direction of the zone (zone will be rotated on given angle)`
<br />`OUTPUT: NULL`
<br /><br />Moves inactive zone to new position. Zone can be rotated on given angle

##### dzn_fnc_dynai_addNewZone 
`[@Name, @Side, @IsActive, @Area, @Keypoints, @Tamplates, @Behaviour] spawn dzn_fnc_dynai_addNewZone `
<br /><br />`INPUT:`
<br />`0: STRING	- Zone's name`
<br />`1: STRING	- Zone's side (e.g. "west", "east", "resistance", "civilian")`
<br />`2: BOOLEAN	- true - active, false - inactive on creation`
<br />`3: ARRAY	- List of Locations or Triggers or [Pos3d, WidthX, WidthY, Direction, IsSquare(true/false)]`
<br />`4: ARRAY or STRING	- Keypoints (array of Pos3ds) or "randomize" to generate waypoints from zone's area`
<br />`5: ARRAY	- Groups templates for zone`
<br />`6: ARRAY	- Behavior settings in format [Speed mode, Behavior, Combat mode, Formation]`
<br />`OUTPUT: NULL`
<br /><br />Creates new DynAI zone according to passed parameters.

##### dzn_fnc_dynai_getZoneKeypoints
`@List of Keypoints = @Zone call dzn_fnc_dynai_getZoneKeypoints`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: ARRAY (List of POS3d)`
<br /><br />Returns the list of zone's keypoints (Pos3d)

##### dzn_fnc_dynai_setZoneKeypoints
`[@Zone, @List of Keypoint] call dzn_fnc_dynai_getZoneKeypoints`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: ARRAY	- List of POS3d of new keypoints (e.g. [[100,100,0], [200,200,0]])`
<br />`OUTPUT: NULL`
<br /><br />Updates zone's keypoints with new values. If zone already activated - force zone's groups to acquire new waypoints.

##### dzn_fnc_dynai_getGroupTemplates
`@Templates = @Zone call dzn_fnc_dynai_getGroupTemplates`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: ARRAY (List of zone's groups templates)`
<br /><br />Returns the list of the zone's groups templates

##### dzn_fnc_dynai_setGroupTemplates
`[@Zone, @Templates] call dzn_fnc_dynai_setGroupTemplates`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: ARRAY	- List of the new group templates`
<br />`OUTPUT: NULL`
<br /><br />Update zone with new group templates. For active zone - does nothing, but for inactive zone - allows to change what units will be spawned in zone.

##### dzn_fnc_dynai_getZoneVar
`@Property = [@Zone, @PropertyName] call dzn_fnc_dynai_getZoneVar`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: STRING	- Property name (e.g. "isactive", "groups")`
<br />`OUTPUT: @Property value (can be any format)`
<br /><br />Returns value of the given property. Properties are: "list" - (array) list of all available properties; "area" - (array) list of zone's locations; "kp"/"points"/"keypoints" - (array) list of zone's keypoints (Pos3ds); "isactive" - (boolean) is zone was activated; "prop"/"properties" - (array) list of zone's basic properties (that were set up with DynAI tool); "init"/"initialized" - (boolean) is zone initialized; "groups" - (array) list of zone's groups  

##### dzn_fnc_dynai_getGroupVar
`@Property = [@Group, @PropertyName] call dzn_fnc_dynai_getGroupVar`
<br /><br />`INPUT:`
<br />`0: GROUP	- Zone's group`
<br />`1: STRING	- Property name (e.g. "wpSet", "units")`
<br />`OUTPUT: @Property value (can be any format)`
<br /><br />Returns value of the given property. Properties are: "list" - (array) list of all available properties; "home" - (object) home zone's game logic; "units" - (array) list of group's units; "vehicles" - (array) list of group's vehicles; "wpset" - (boolean) is group already has waypoints


***
### DynAI Behavior Functions