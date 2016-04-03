Group can be added to Group Reaction System (GRS) via several ways. After they were added, groups will call for reinforcements or reinforce other groups.

*Be adviced:* At least 1 DynAI zone should exist!

#### Adding Groups to GRS

##### Force Editor-placed units
To include all editor-placed untis to GRS, set <tt>dzn_dynai_forceGroupResponse = true;</tt> variable at <tt>dzn_dynai/dzn_dynai_init.sqf</tt>.

##### Set Unit Variable
Add next code to unit's init in the editor:
<tt>this setVariable ["dzn_dynai_canSupport",true];</tt>
It's enough to set variable to single unit from group.

##### Synchronize with GameLogic
Place GameLogic object and add next code to it's init in the editor:
<tt>this setVariable ["dzn_dynai_canSupport",true];</tt>
Now synchronize all units you want to include to GRS with this GameLogic. It's enough to synchronize single unit from group.

##### Call Function
<tt>@Unit or @Group call dzn_fnc_dynai_addGroupAsSupporter</tt> -- where single argument is Unit or Group. You are free to spawn this function.

