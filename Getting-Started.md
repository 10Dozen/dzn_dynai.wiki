#### What is it?
dzn_dynai (Dynamic AI) is the lite and user-friendly script tool to generate areas full of angry AI-controlled units. 

Features:
- Single- and multiplayer compatible
- Spawn infantry and vehicles with selected crew
- Units patrol their zones, call for reinforcements if they have loses or met more powerful force
- CQB units that hold positions in houses and advance when hostiles come close enough
- Caching of units placed far from players (270+ units per mission)
- Easy to set up zone via user-friendly html interface (using any modern web browser)
- Ability to create zone both via editor and during the mission via scripts
- Ability to control spawned units (behavior, assign new waypoints)

#### Installation
- Download latest <tt>master</tt> branch from repository
- Extract files to your mission folder

**dzn_dynai** also depends on **dzn_commonFunctions** (obligatory) and **dzn_gear** (not obligatory, but allows to easily gear up spawned units with custom gear).

#### Step 1: Editor objects
- Place single GameLogic object and name it - <tt>dzn_dynai_core</tt>.
- Add another GameLogic object with appropriate name (e.g. <tt>NATO_BasePatrol</tt>), use only english letters and avoid spaces and special symbols (except <tt>_</tt>).
- Synchronize GameLogic with <tt>dzn_dynai_core</tt> object.
- Place one or several triggers, that represent area where units will be spawned and what area they will patrol after.
- Synchronize trigger(s) with GameLogic.
- If you want to mark **keypoints** for zone (points that will be used to create waypoints for zone's groups) -- place several (2+) Location - Area objects (Location_Area_F) and sync them with zone's GameLogic. Keypoints may be placed outside the zone to make groups advance from their home zone to keypoints.
- If you want to mark **specific vehicle positions** for zone (points that will be used to initially place vehicles in 'vehicle hold'/'vehicle patrol'/'vehicle advance' behavior) -- place several Location - Outpost object (LocationOutpost_F)  and sync them with zone's GameLogic. 
- Synchronize Location Area(s) with zone's GameLogic.


#### Step 2: DynAI Helper
- Go to <tt>dzn_dynai/Tools</tt> and open <tt>DynAI-Helper.html</tt> file with any browser (e.g. Google Chrome).
- Populate all fields:
<br />    

         Name - a name of GameLogic object (e.g. NATO_BasePatrol)
         Side  - side of the zone. Default Arma3 unit classnames of selected side will be used at Unit References section.
         Is Zone Active - if Yes - activates zone on mission start. If No - activation condition should be given (or false for script activation)

         Speed Mode - speed of the units.
         Behavior - behavior settings for units.
         Combat Mode - combat settings for units (use Yellow or Red to make units faster in engaging).
         Formation - formation of groups.

         Group Templates - section that describe what groups will be spawned in zone:
                  Count of groups - number of the groups of given type that will be spawned in zone.
                  Edit Group - button to add infantry/vehicle to group template:
                           Class of unit - unit/vehicle classname, for unit - prepopulated if Side is chosen.
                           Kit for unit - name of dzn_gear kit that will be assigned to this unit.
                           Patrol/In building/In Vehicle - type of unit behavior. Patrol - unit will move on foot, In building - unit will hold position inside buildings, In Vehicle - unit will take specified role in vehicle.                     
         

- Click <tt>Get SQF</tt> button and copy generated array to <tt>dzn_dynai\Zones.sqf</tt> file.
- If there are several zones - do not forget to separate arrays with comma

#### Step 3: Setup of dzn_dynai settings
Open <tt>dzn_dynai\Settings.sqf</tt> file
- <tt>dzn_dynai_allowGroupResponse</tt> - if true - groups can call and provide reinforcement to each other.
- <tt>dzn_dynai_forceGroupResponse</tt> - if true - all editor-placed groups will call and provide reinforcements.
- <tt>dzn_dynai_responseDistance</tt> - max. distance for groups to response to reinforcement call.
- <tt>dzn_dynai_makeZoneAlertOnRequest</tt> - if true - all zone's groups will be alerted if any reinforcement request will be sent.
- <tt>dzn_dynai_complexSkill</tt> - if true - <tt>dzn_dynai_skill</tt> will use detailed skill values, if false - single number will be used to define units skill.
- <tt>dzn_dynai_allowedHouses</tt> - list of allowed buildings for Indoor unit behaviour (units will be spawned in the buildings of listed types).
- <tt>zn_dynai_restrictedBuildingClasses</tt> - list of restricted buildings for Indoor unit behaviour (units will not be spawned in the buildings of listed types).
- <tt>dzn_dynai_enableCaching</tt> - if true - unit caching will be used.
- <tt>dzn_dynai_cacheDistance</tt> - max. distance from players where units are not cached, all units outside this distance will be cached
- <tt>dzn_dynai_enableZeusCompatibility</tt> - if true - add Dynai Zeus tool for GameMasters (invoke special menu via T/Ctrl+T/Alt+T keys in Zeus mode)

#### Step 4: Scripting
Wait until dzn_dynai become initialized by <tt>waitUntil { !isNil "dzn_dynai_initialized" && { dzn_dynai_initialized } };</tt> expression.
<br />After dzn_dynai is initialized - you can use functions like <tt>dzn_fnc_dynai_activateZone</tt>.
<br />
<br />When using Behaviour functions (like dzn_fnc_dynai_moveGroups) wait until zone become activated and then additional 20-30 seconds before calling any Behaviour functions (we should wait until all groups became spawned and their waypoints added)
