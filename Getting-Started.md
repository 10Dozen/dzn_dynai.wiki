#### What is it?
dzn_dynai (Dynamic AI) is the lite and user-friendly script tool to generate areas full of angry AI-controlled units. 

Features:
- Single- and multiplayer compatible
- Spawn infntry and vehicles with selected crew
- Units patrol their zones, call for reinforcements if they have loses or met more powerful force
- CQB units that hold positions in houses and advance when hostiles come close enough
- Caching of units placed far from players (270+ units per mission)
- Easy to set up zone via simple html interface (using any modern web browser)
- Ability to create zone both via editor and during the mission via scripts
- Ability to control spawned units (behavior, assign new waypoints)

#### Installation
- Download latest master branch from repository
- Extract file to your mission folder

**dzn_dynai** also includes dzn_commonFunctions (obligatory) and dzn_gear (not obligatory, but allows to easilygear up spawned units with custom gear).

#### Step 1: Editor objects
- Place single GameLogic object and name it - <tt>dzn_dynai_core</tt>.
- Add another GameLogic object with appropriate name (e.g. <tt>NATO_BasePatrol</tt>), use only english letters and avoid spaces and special symbols (except <tt>_</tt>).
- Synchronize GameLogic with <tt>dzn_dynai_core</tt> object.
- Place one or several triggers, that represent area where units will be spawned and what area they will patrol after.
- Synchronize trigger(s) with GameLogic.

#### Step 2: DynAI Helper
- Go to <tt>tools</tt> and open <tt>xmlDynai.html</tt> file with any browser (e.g. Google Chrome).
- 
