### DynAI Basic Functions
- [dzn_fnc_dynai_activateZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_activatezone)
- [dzn_fnc_dynai_isActive](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_isactive)
- [dzn_fnc_dynai_moveZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_movezone)
- [dzn_fnc_dynai_addNewZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_addnewzone)
- [dzn_fnc_dynai_deactivateZone](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_deactivatezone)
- [dzn_fnc_dynai_getZoneKeypoints](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getzonekeypoints)
- [dzn_fnc_dynai_setZoneKeypoints](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_setzonekeypoints)
- [dzn_fnc_dynai_getGroupTemplates](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getgrouptemplates)
- [dzn_fnc_dynai_setGroupTemplates](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_setgrouptemplates)
- [dzn_fnc_dynai_getZoneVar](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getzonevar)
- [dzn_fnc_dynai_getGroupVar](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_getgroupvar)

### DynAI Behavior Functions
- [dzn_fnc_dynai_addGroupAsSupporter](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_addgroupassupporter)
- [dzn_fnc_dynai_addUnitBehavior](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_addunitbehavior)
- [dzn_fnc_dynai_moveGroups](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_movegroups)
- [dzn_fnc_dynai_setGroupsMode](https://github.com/10Dozen/dzn_dynai/wiki/API#dzn_fnc_dynai_setgroupsmode)

***
### DynAI Basic Functions
***
#### dzn_fnc_dynai_activateZone
`@ZoneLogic call dzn_fnc_dynai_activateZone`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: NULL`
<br /><br />Activates given zone (spawn units, set group waypoints)
<br />    

    PatrolZone call dzn_fnc_dynai_activateZone

***
#### dzn_fnc_dynai_isActive
`@IsActive? = @ZoneLogic call dzn_fnc_dynai_isActive`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: BOOLEAN (true - if zone was activated, false - if zone is inactive)`
<br /><br />Return true if zone was already activated.
<br />    

    private _isActive = PatrolZone call dzn_fnc_dynai_isActive

***
#### dzn_fnc_dynai_moveZone
`[@Zone, @Pos3d, @Direction] call dzn_fnc_dynai_moveZone`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: POS3d or OBJECT	- New position of the zone as Pos3dASL or object`
<br />`2: NUMBER	- (Optional) New direction of the zone (zone will be rotated on given angle)`
<br />`OUTPUT: NULL`
<br /><br />Moves inactive zone to new position. Zone can be rotated on given angle
<br />    

    [PatrolZone, [1024, 1024, 0], 0] call dzn_fnc_dynai_moveZone;
    [PatrolZone, getPosATL Base, 90] call dzn_fnc_dynai_moveZone;

***
#### dzn_fnc_dynai_addNewZone 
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
<br />    

    [
        "NewPatrolZone"
        , "EAST"
        , false
        , [ [1045,2000,0], 150, 150, 0, false ]
        , "randomize"
        , [ 
            [2,[["O_Soldier_F", [], "kit_nato_r"],["O_Soldier_F", [], "kit_nato_r"]] 
        ]
        , ["LIMITED","SAFE","RED","WEDGE"]
    ] call dzn_fnc_dynai_addNewZone;

***
#### dzn_fnc_dynai_deactivateZone
`[@Zone, (Optional)@Condition] call dzn_fnc_dynai_deactivateZone`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: CODE		- (optional) conditional code that returns BOOLEAN`
<br />`OUTPUT: NULL`
<br /><br />Deactivates zone and remove all zone's units/vehicles. It's possible to activate zone again. Optionally functions can add new condition for zone activation.
<br />    

    [Zone1, { time > 600 }] call dzn_fnc_dynai_deactivateZone;

***
#### dzn_fnc_dynai_getZoneKeypoints
`@List of Keypoints = @Zone call dzn_fnc_dynai_getZoneKeypoints`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: ARRAY (List of POS3d)`
<br /><br />Returns the list of zone's keypoints (Pos3d)
<br />    

    private _keypoints =  PatrolZone call dzn_fnc_dynai_getZoneKeypoints;

***
#### dzn_fnc_dynai_setZoneKeypoints
`[@Zone, @List of Keypoint] call dzn_fnc_dynai_setZoneKeypoints`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: ARRAY	- List of POS3d of new keypoints (e.g. [[100,100,0], [200,200,0]])`
<br />`OUTPUT: NULL`
<br /><br />Updates zone's keypoints with new values. If zone already activated - force zone's groups to acquire new waypoints.
<br />    

    [ PatrolZone, [[1024, 1024, 0], [2024, 2024, 0]] ] call dzn_fnc_dynai_setZoneKeypoints;
    [ PatrolZone, [getPosATL Base, getPosATL Bay] ] call dzn_fnc_dynai_setZoneKeypoints;

***
#### dzn_fnc_dynai_getGroupTemplates
`@Templates = @Zone call dzn_fnc_dynai_getGroupTemplates`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`OUTPUT: ARRAY (List of zone's groups templates)`
<br /><br />Returns the list of the zone's groups templates
<br />    

    private _templates =  PatrolZone call dzn_fnc_dynai_getGroupTemplates;

***
#### dzn_fnc_dynai_setGroupTemplates
`[@Zone, @Templates] call dzn_fnc_dynai_setGroupTemplates`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: ARRAY	- List of the new group templates`
<br />`OUTPUT: NULL`
<br /><br />Update zone with new group templates. For active zone - does nothing, but for inactive zone - allows to change what units will be spawned in zone.
<br />    

    [
        PatrolZone
        , [ 
            [2,[["O_Soldier_F", [], "kit_nato_r"],["O_Soldier_F", [], "kit_nato_r"]] 
        ] 
    ] call dzn_fnc_dynai_setGroupTemplates;

***
#### dzn_fnc_dynai_getZoneVar
`@Property = [@Zone, @PropertyName] call dzn_fnc_dynai_getZoneVar`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: STRING	- Property name (e.g. "isactive", "groups")`
<br />`OUTPUT: @Property value (can be any format)`
<br /><br />Returns value of the given property. Properties are: "list" - (array) list of all available properties; "area" - (array) list of zone's locations; "kp"/"points"/"keypoints" - (array) list of zone's keypoints (Pos3ds); "isactive" - (boolean) is zone was activated; "prop"/"properties" - (array) list of zone's basic properties (that were set up with DynAI tool); "init"/"initialized" - (boolean) is zone initialized; "groups" - (array) list of zone's groups
<br />    

    private _var = [PatrolZone, "area"] call dzn_fnc_dynai_getZoneVar;

***
#### dzn_fnc_dynai_getGroupVar
`@Property = [@Group, @PropertyName] call dzn_fnc_dynai_getGroupVar`
<br /><br />`INPUT:`
<br />`0: GROUP	- Zone's group`
<br />`1: STRING	- Property name (e.g. "wpSet", "units")`
<br />`OUTPUT: @Property value (can be any format)`
<br /><br />Returns value of the given property. Properties are: "list" - (array) list of all available properties; "home" - (object) home zone's game logic; "units" - (array) list of group's units; "vehicles" - (array) list of group's vehicles; "wpset" - (boolean) is group already has waypoints
<br />    

    private _groupVar = [group _unit, "vehicles"] call dzn_fnc_dynai_getGroupVar;


***
### DynAI Behavior Functions

***
#### dzn_fnc_dynai_addGroupAsSupporter
`@Unit call dzn_fnc_dynai_addGroupAsSupporter`
<br /><br />`INPUT:`
<br />`0: OBJECT or GROUP	- Unit or group to add as supporter`
<br />`OUTPUT: NULL`
<br /><br />Add unit's group to Reinforcement Response system
<br />    

    (group _unit) call dzn_fnc_dynai_addGroupAsSupporter;
    _unit call dzn_fnc_dynai_addGroupAsSupporter;

***
#### dzn_fnc_dynai_addUnitBehavior
`[@Unit, @Behavior] call dzn_fnc_dynai_addUnitBehavior`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Unit to add behavior`
<br />`1: STRING	- Behavior type (e.g. "indoor", "vehicle hold")`
<br />`OUTPUT: NULL`
<br /><br />Adds behavior script to unit. "Indoor" -- behavior for units inside the buildings/sentries; "Vehicle Hold" 	-- vehicle/turret behaviour (rotation);
<br />    

    [_unit, "Indoor"] call dzn_fnc_dynai_addUnitBehavior;
    [_vehicle, "Vehicle Hold"] call dzn_fnc_dynai_addUnitBehavior;

***
#### dzn_fnc_dynai_moveGroups
`[@Zone, [@Pos3d], @Type] call dzn_fnc_dynai_moveGroups`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's GameLogic`
<br />`1: ARRAY	- List of Pos3d. If [] - random points inside zone's area will be used.`
<br />`2: STRING	- Type of the movement ("PATROL","SAD","RANDOM SAD")`
<br />`OUTPUT: NULL`
<br /><br />Moves all zone's groups through given list of positions (or random points). Type: "PATROL" - random order of poses;  "SAD" - move through given poses and SAD on last one "RANDOM SAD" - SAD on random poses
<br />    

    [PatrolZone, [], "SAD"] call dzn_fnc_dynai_moveGroups;
    [PatrolZone, [ [1000,1000,0], [1050,1050,0] ], "PATROL"] call dzn_fnc_dynai_moveGroups;
    [PatrolZone, [ getPosATL Base, getPosATL Bay ], "PATROL"] call dzn_fnc_dynai_moveGroups;

***
#### dzn_fnc_dynai_setGroupsMode
`[@Zone, @Template or [@Behaviour, @Combat, @Speed]] call dzn_fnc_dynai_setGroupsMode`
<br /><br />`INPUT:`
<br />`0: OBJECT	- Zone's Game Logic`
<br />`1: STRING or ARRAY	- Name of the template or array of [Behavior, Combat mode, Speed mode]`
<br />`OUTPUT: NULL`
<br /><br />Changes group behavior settings. Templates: "SAFE" - move with limited speed, weapons down. Do not wait for enemy; "AWARE" - move with limited speed, weapons down, wait for enemy; "COMBAT" - move normal speed, weapon up, wait for enemy;
<br />    

    [PatrolZone, "AWARE"] call dzn_fnc_dynai_setGroupsMode;
    [PatrolZone, ["LIMITED","SAFE","RED"]] call dzn_fnc_dynai_setGroupsMode;