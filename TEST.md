_**Total number of Attributes: 165**_
___


# Attributes - Group

## State

#### Patrol
Description: Makes the group of the selected unit patrol an area. The value defines the max. distance between two patrol waypoints.\n\n0 deactivates the patrol.

Property: ```ENH_TaskPatrol```

DefaultValue: ```0```

### Group Marker

Description: Shows the groups position on the map. The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.

#### Group Marker
Description: Shows the groups position on the map. The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.

Property: ```ENH_groupMarker```


DefaultValue: ```['', 'Default', '', true, true]```

# Attributes - Marker

## Transformation

#### Priority
Description: Sets marker draw priority. Higher priority markers are drawn on top. Default priority is 0.

Property: ```ENH_markerDrawPriority```

DefaultValue: ```0```

## Hide on Start

#### Hide on Start
Description: Hides the marker at the start of the mission.

Property: ```ENH_markerHideOnStart```

DefaultValue: ```false```

#### Condition
Description: Repeatedly calculated condition, must return boolean expression. When true, marker will be shown.

Property: ```ENH_markerShowOnCondition```


DefaultValue: ```''```

# Attributes - Object

## Transformation

#### Scale
Description: Scales the size of the object. Only works for objects without simulation. Disabled in multiplayer.

Property: ```ENH_objectScaling```

DefaultValue: ```1```

#### Unladen Weight
Description: Change the original mass value from 0% - 100%. Keep in mind that too low values can cause unwanted behaviour.

Property: ```ENH_setMass```


DefaultValue: ```1```

## States

#### Visibility
Description: Defines the visibility of the object.

Property: ```ENH_featureTypeNew```

DefaultValue: ``````

#### Add Flag
Description: Forces a flag texture onto a flag carrier (unit, vehicle or flag pole). No flag holder is required.

Property: ```ENH_forceFlag```


DefaultValue: ```''```

## Special States

#### Enable Captive Mode
Description: The unit will not be attacked and will join the civilian side. The unit will still attack enemies!

Property: ```ENH_setCaptive```

DefaultValue: ```false```

#### Allow Sprinting
Description: Unit can't sprint if unchecked.

Property: ```ENH_allowSprint```


DefaultValue: ```true```

#### Force Walking
Description: Force Walking

Property: ```ENH_forceWalk```


DefaultValue: ```false```

#### Make Hostage
Description: Makes the unit a hostage and adds a 'Free Hostage' action. Whether the unit is still hostage can be checked with _unitName getVariable 'ENH_isHostage';

Property: ```ENH_makeHostage```


DefaultValue: ```false```

#### Start in Parachute
Description: When activated the unit will start the mission in a parachute. Start height is always 150 m.

Property: ```ENH_parachute```


DefaultValue: ```false```

#### Enable Headlights
Description: Will enable headlights of selected EMPTY vehicle.

Property: ```ENH_enableHeadlights```


DefaultValue: ```false```

#### Forbid Disembarking
Description: Crew stays in vehicle even though the vehicle is disabled.

Property: ```ENH_allowCrewInImmobile```


DefaultValue: ```false```

#### Engine on/off
Description: Engine on/off

Property: ```ENH_engineOn```


DefaultValue: ```false```

#### Disable NVG Equipment
Description: If enabled, night vision optics can no longer be used.

Property: ```ENH_disableNVGEquipment```


DefaultValue: ```false```

#### Disable Thermal Optics
Description: If enabled, thermal optics can no longer be used.

Property: ```ENH_disableTIEquipment```


DefaultValue: ```false```

#### Speed Limit
Description: Limit speed of given vehicle or person to given value (in km/h). Does only work for AI controlled vehicles.

Property: ```ENH_limitSpeed```


DefaultValue: ```-1```

#### Stay on position
Description: Prevents AI from moving into formation at mission start.

Property: ```ENH_doStop```


DefaultValue: ```false```

#### Disable Deletion on Death
Description: The object won't be deleted after death or destruction.

Property: ```ENH_removeFromRemainsCollector```


DefaultValue: ```false```

#### Single Player Respawn Tickets
Description: Every unit can respawn as long as it has not run out of tickets.

Property: ```ENH_SPR_Tickets```


DefaultValue: ```0```

## Equipment Storage

#### Add Gun Light
Description: Forces unit to have gun light turned on.

Property: ```ENH_addGunLight```

DefaultValue: ```false```

#### Arsenal
Description: Adds an Arsenal with all items to the object.

Property: ```ENH_virtualArsenal```


DefaultValue: ```false```

### Advanced Damage

Description: Allows to add damage to all available hit points of this entity. Some hitpoints might not have an effect!

#### Advanced Damage
Description: Allows to add damage to all available hit points of this entity. Some hitpoints might not have an effect!

Property: ```ENH_AdvancedDamage```


DefaultValue: ```if (getAllHitPointsDamage _this isNotEqualTo []) then {str [getAllHitPointsDamage _this # 0, getAllHitPointsDamage _this # 2]} else {str [[], []]}```

### Ambient Animations

Description: Plays a selected animation set. The gear needs to be set up manually.

#### Ambient Animations
Description: Ambient Animations

Property: ```ENH_AmbientAnimations```


DefaultValue: ```['', [], false, false]```

### AI

Description: Skill

#### Aiming Shake
Description: Affects how steadily the AI can hold a weapon (Higher value = less weapon sway).

Property: ```ENH_aimingShake```


DefaultValue: ```0.5```

#### Aiming Speed
Description: Affects how quickly the AI can rotate and stabilize its aim (Higher value = faster, less error).

Property: ```ENH_aimingSpeed```


DefaultValue: ```0.5```

#### Aiming Accuracy
Description: Affects how precise an AI will shoot (Higher value = higher precision).

Property: ```ENH_aimingAccuracy```


DefaultValue: ```0.5```

#### Commanding
Description: Affects how quickly recognized targets are shared with the group (Higher value = faster reporting).

Property: ```ENH_commanding```


DefaultValue: ```0.5```

#### Courage
Description: Affects unit's subordinates' morale (Higher value = more courage).

Property: ```ENH_courage```


DefaultValue: ```0.5```

#### General
Description: Affects the AI's decision making.

Property: ```enh_general```


DefaultValue: ```0.5```

#### Reload Speed
Description: Affects the delay between switching or reloading a weapon. (Higher value = less delay).

Property: ```ENH_reloadingSpeed```


DefaultValue: ```0.5```

#### Spot Distance
Description: Affects the AI's ability to spot targets within it is visual or audible range and also affects the accuracy of the information (Higher value = better spotting, more accurate information).

Property: ```ENH_spotDistance```


DefaultValue: ```0.5```

#### Spot Time
Description: Affects how quick the AI react to death, damage or observing an enemy (Higher value = quicker reaction).

Property: ```ENH_spotTime```


DefaultValue: ```0.5```

#### Fleeing Coefficient
Description: Sets the cowardice level (the lack of courage or bravery) of the unit. The more cowardice the unit has, the sooner it will start fleeing. 0 means maximum courage, while 1 means always fleeing.

Property: ```ENH_allowFleeing```


DefaultValue: ```0.5```

#### All Features
Description: Disables all features including the ones below.

Property: ```ENH_disableAI_all```


DefaultValue: ```false```

#### Move
Description: Disables AI's ability to move.

Property: ```ENH_disableAI_move```


DefaultValue: ```false```

#### Target
Description: Disables AI's ability to target.

Property: ```ENH_disableAI_target```


DefaultValue: ```false```

#### Cover
Description: Disables AI's ability to take cover.

Property: ```ENH_disableAI_cover```


DefaultValue: ```false```

#### Autotarget
Description: Disables AI's ability automatically assign targets.

Property: ```ENH_disableAI_autotarget```


DefaultValue: ```false```

#### Animation
Description: Disables animations.

Property: ```ENH_disableAI_anim```


DefaultValue: ```false```

#### FSM
Description: Disable the execution of AI behaviour scripts.

Property: ```ENH_disableAI_FSM```


DefaultValue: ```false```

#### Aiming Error
Description: Prevents AI's aiming from being distracted by its shooting, moving, turning, reloading, hit, injury, fatigue, suppression or concealed/lost target.

Property: ```ENH_disableAI_aimingError```


DefaultValue: ```false```

#### Team Switch
Description: AI disabled because of Team Switch.

Property: ```ENH_disableAI_teamswitch```


DefaultValue: ```false```

#### Suppression
Description: Prevents AI from being suppressed.

Property: ```ENH_disableAI_suppression```


DefaultValue: ```false```

#### Raycasts
Description: Disables visibility raycasts.

Property: ```ENH_disableAI_checkVisible```


DefaultValue: ```false```

#### Autocombat
Description: Disables autonomous switching to COMBAT when in danger.

Property: ```ENH_disableAI_autocombat```


DefaultValue: ```false```

#### Path
Description: Stops the AIâ€™s movement but not the target alignment.

Property: ```ENH_disableAI_path```


DefaultValue: ```false```

#### Mine Detection
Description: Mine Detection

Property: ```ENH_disableAI_mineDetection```


DefaultValue: ```false```

#### Weapon Aim
Description: Weapon Aim

Property: ```ENH_disableAI_weaponAim```


DefaultValue: ```false```

#### Night Vision Goggles
Description: Night Vision Goggles

Property: ```ENH_disableAI_NVG```


DefaultValue: ```false```

#### Lights
Description: Lights

Property: ```ENH_disableAI_lights```


DefaultValue: ```false```

#### Radio Protocol
Description: Stops AI from talking and texting while still being able to issue orders.

Property: ```ENH_disableAI_radioProtocol```


DefaultValue: ```false```

## Unit Traits

#### Is Medic?
Description: Defines whether the unit can fully heal other units.

Property: ```ENH_unitTraits_medic```

DefaultValue: ```_this getUnitTrait 'Medic'```

#### Is Engineer?
Description: Defines whether or not the unit can repair vehicles.

Property: ```ENH_unitTraits_engineer```


DefaultValue: ```_this getUnitTrait 'Engineer'```

#### Is Explosive Specialist?
Description: Defines whether the unit can defuse explosives.

Property: ```ENH_unitTrait_explosiveSpecialist```


DefaultValue: ```_this getUnitTrait 'ExplosiveSpecialist'```

#### Is UAV Hacker?
Description: Defines whether the unit can hack hostile UAVs.

Property: ```ENH_unitTrait_UAVHacker```


DefaultValue: ```_this getUnitTrait 'UAVHacker'```

#### Camouflage Coefficent
Description: The camouflage coefficent determines how easy an unit can be spotted by AI. A lower value means it is more difficult to spot it.

Property: ```ENH_unitTraits_camouflage```


DefaultValue: ```1```

#### Audible Coefficient
Description: The audible coefficient determines how easy a unit can be heard by AI. A lower value means it is more difficult to hear it.

Property: ```ENH_unitTraits_audibleCoef```


DefaultValue: ```1```

#### Load Coefficient
Description: The load coefficient determines how much influence the unit's loadout weight has on it is stamina. A higher value means the weight has a higher influence.

Property: ```ENH_unitTraits_loadCoef```


DefaultValue: ```1```

### Hold Action

Description: Adds a hold action to this entity. Once the action was completed it is removed for all clients.

#### Hold Action
Description: Adds a hold action to this entity. Once the action was completed it is removed for all clients.

Property: ```ENH_HoldAction```


DefaultValue: ```['', '\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_revive_ca.paa', '\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_revive_ca.paa', 'true', 'true', '', '', '', '', 10, 1000, false, true]```

# Attributes - Trigger

# Attributes - Waypoint

# Attributes - Logic

# Attributes - Comment

# Attributes - GargabeCollection

# Attributes - Intel

## Date

#### Time Multiplier
Description: Sets how fast the time will pass.

Property: ```ENH_timeMultiplier```

DefaultValue: ```1```

## Visual Settings

#### View Distance
Description: Defines the view distance in meters. Keep in mind that this setting can be limited by either the server or the player's visual settings.

Property: ```ENH_viewDistance```

DefaultValue: ```-1```

#### Object View Distance
Description: Defines the object view distance in meters. Keep in mind that this setting can be limited by either the server or the player's visual settings. Additionally, the object view distance cannot be higher than the view distance.

Property: ```ENH_objViewDistance```


DefaultValue: ```-1```

#### Terrain Detail
Description: Terrain Detail

Property: ```ENH_terrainDetail```


DefaultValue: ```-1```

# Attributes - Multiplayer

## Respawn

#### Respawn Tickets BLUFOR
Description: Respawn Tickets BLUFOR

Property: ```ENH_respawnTickets_west```

DefaultValue: ```0```

#### Respawn Tickets OPFOR
Description: Respawn Tickets OPFOR

Property: ```ENH_respawnTickets_east```


DefaultValue: ```0```

#### Respawn Tickets Independent
Description: Respawn Tickets Independent

Property: ```ENH_respawnTickets_independent```


DefaultValue: ```0```

#### Respawn Tickets Civilian
Description: Respawn Tickets Civilian

Property: ```ENH_respawnTickets_civilian```


DefaultValue: ```0```

#### Save Loadout
Description: Restores the original loadout on respawn. Loadout can be changed by modifing ENH_SavedLoadout variable in player's namespace.

Property: ```ENH_saveLoadout```


DefaultValue: ```false```

## Dynamic Groups

#### Enable
Description: Enable the Dynamic Groups system.

Property: ```ENH_dynamicGroups```

DefaultValue: ```false```

### Dynamic AI Skill Settings

Description: Calculates AI skill based on player count and set base values. Skill will be dynamically changed when a player connects or disconnects. Works for up to four players only!

#### Dynamic AI Skill Settings
Description: Dynamic AI Skill Settings

Property: ```ENH_dynamicSkill```


DefaultValue: ```[false, 0.5, 0.3, 0.8, 0.5, 0.5, 0.3, 0.8, 0.5, 0.5, 0.3, 0.8, 0.5]```

# Attributes - Preferences

## Saving

#### Backup mission.sqm
Description: If enabled, a backup of the mission.sqm will be created when the scenario is saved or autosaved.\nThe backups are saved within the scenario folder.\n\nFor this backup mechanism to work the Pythia modification is required.\n\nMake sure to make a backup of your scenario before enabling this option for the first time!

Property: ```ENH_BackupMissionSQM```

DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_BackupMissionSQM', false]```

#### Path for mission backups
Description: If empty, save to .enh_mission_sqm_backups in the mission directory.\n\nTo save outside, use a full path, e.g. C:\\Arma 3 Mission Backups\n\nMake sure you have write permission in that directory!

Property: ```ENH_BackupMissionSQMPath```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_BackupMissionSQMPath', '']```

## Camera

#### Enable Dynamic View Distance
Description: View distance and object view distance will be changed according to camera height. This option might cause performance issues on weak systems.

Property: ```ENH_DynamicViewDistance```

DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DynamicViewDistance', false]```

## Interface

#### Collapse Asset Browser on Start
Description: Collapse Asset Browser on Start

Property: ```ENH_CollapseAssetBrowser```

DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_CollapseAssetBrowser', false]```

#### Collapse Entity List on Start
Description: Collapse Entity List on Start

Property: ```ENH_CollapseEntityList```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_CollapseEntityList', false]```

#### Show Left Panel on Start
Description: Show Left Panel on Start

Property: ```ENH_ShowPanelLeft```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_ShowPanelLeft', true]```

#### Show Right Panel on Start
Description: Show Right Panel on Start

Property: ```ENH_ShowPanelRight```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_ShowPanelRight', true]```

#### Enable Minimap
Description: Enable Minimap

Property: ```ENH_MinimapEnabled```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_MinimapEnabled', false]```

#### Minimap Size
Description: Minimap Size

Property: ```ENH_MinimapSize```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_MinimapSize', 2]```

#### Minimap Scale Multiplier
Description: Minimap Scale Multiplier

Property: ```ENH_MinimapScaleMultiplier```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_MinimapScaleMultiplier', 1]```

#### Show Entity Counter
Description: Show Entity Counter

Property: ```ENH_Statusbar_EntityCounter```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_ShowPanelLeft', true]```

#### Menu Strip Entries
Description: Uncheck entries to hide them. Unchecking folders will cause all entries in the folder to get removed.\nChanges require a restart of Eden Editor to take effect!

Property: ```ENH_MenuStrip_Blacklist```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_Interface_ShowPanelLeft', true]```

### Debug Options

Description: These settings help you test your scenarios during preview. They will not be saved in the mission.sqm so they won't effect your scenario when you publish it. Disabled in multiplayer.

#### Enable Arsenal
Description: Enable Arsenal

Property: ```ENH_DebugOptions_Arsenal```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Arsenal', false]```

#### Enable Virtual Garage
Description: Enable Virtual Garage

Property: ```ENH_DebugOptions_Garage```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Garage', false]```

#### Kill Units (BLUFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillBLUFOR```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_KillBLUFOR', false]```

#### Kill Units (OPFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillOPFOR```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_KillOPFOR', false]```

#### Kill Units (Independent)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillIndependent```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_KillIndependent', false]```

#### Kill Units (Civilian)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DEBUGOPTIONS_KILLCIVILIAN```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_KillCivilian', false]```

#### Kill Cursor Target
Description: Adds an entry to the action menu during scenario preview which instantly kills the unit the player is looking at.

Property: ```ENH_DebugOptions_KillCursor```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_KillCursor', false]```

#### Delete Corpses
Description: Delete Corpses

Property: ```ENH_DebugOptions_DeleteCorpse```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_DeleteCorpse', false]```

#### Teleport
Description: Allows for teleportation in 3D scene. Player is always teleported to the position at the center of the screen.

Property: ```ENH_DebugOptions_Teleport```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Teleport', false]```

#### Variable Viewer
Description: Variable Viewer

Property: ```ENH_DebugOptions_VariableViewer```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Arsenal', false]```

#### Log active Scripts
Description: All active scripts and mission event handlers will be logged into the .rpt file.

Property: ```ENH_DebugOptions_ActiveScripts```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_ActiveScripts', false]```

#### Enable Invulnerability
Description: Enable Invulnerability

Property: ```ENH_DebugOptions_Invulnerability```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Invulnerability', false]```

#### Enable Captive Mode
Description: The unit will not be attacked and will join the civilian side. The unit will still attack enemies!

Property: ```ENH_DebugOptions_Captive```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Captive', false]```

#### Disable Stamina
Description: Disable Stamina

Property: ```ENH_DebugOptions_Stamina```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Stamina', false]```

#### Enable Bullet Tracking
Description: Activates bullet tracing for player unit during scenario preview.

Property: ```ENH_DebugOptions_BulletTracking```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_BulletTracking', false]```

#### Enable Zeus
Description: Enable Zeus

Property: ```ENH_DebugOptions_Zeus```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_Zeus', false]```

#### Disable Weapon Recoil
Description: Disable Weapon Recoil

Property: ```ENH_DebugOptions_NoRecoil```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_NoRecoil', false]```

#### Disable Weapon Sway
Description: Disable Weapon Sway

Property: ```ENH_DebugOptions_NoSway```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_NoSway', false]```

#### Enable Unlimited Ammunition
Description: Enable Unlimited Ammunition

Property: ```ENH_DebugOptions_UnlimitedAmmo```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_UnlimitedAmmo', false]```

#### Disable Reload Time
Description: Disable Reload Time

Property: ```ENH_DebugOptions_NoReload```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_NoReload', false]```

#### Show FPS
Description: Show FPS

Property: ```ENH_DebugOptions_FPS```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_FPS', false]```

#### Draw View Direction
Description: Draws the view- and aiming position of nearby units.

Property: ```ENH_DebugOptions_DrawViewDirection```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_DrawViewDirection', false]```

#### Dynamic Simulation
Description: Visualizes the behaviour of the dynamic simulation system on the map.

Property: ```ENH_DebugOptions_DynSimDebug```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_DynSimDebug', false]```

#### Show Groups
Description: All groups and information about them will be display in 3D and on the map. Additionally, groups can be deleted and their waypoints can be displayed.

Property: ```ENH_DebugOptions_ShowGroups```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_ShowGroups', false]```

#### Draw Trigger Areas
Description: Trigger areas will be drawn during preview. Small triggers areas are not drawn.

Property: ```ENH_DebugOptions_DrawTriggers```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_DrawTriggers', false]```

#### Debug Path
Description: Debug Path

Property: ```ENH_DebugOptions_DebugPath```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_DebugPath', 0]```

#### Skip Time
Description: Skip Time

Property: ```ENH_DebugOptions_SkipTime```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_SkipTime', false]```

#### Time Multiplier
Description: Time Multiplier

Property: ```ENH_DebugOptions_TimeMultiplier```


DefaultValue: ```profileNamespace getVariable ['ENH_EditorPreferences_DebugOptions_TimeMultiplier', false]```

# Attributes - Scenario

## Misc

#### Editable Objects (Zeus)
Description: Checks all alive objects (except logics) every 60 seconds and makes them available for editing for all curators.\nIf no curators are in game, the attribute will not work.

Property: ```ENH_AddObjectsToZeus```

DefaultValue: ```false```

#### Map Indicators
Description: Map Indicators

Property: ```ENH_mapIndicators```


DefaultValue: ```[false, false, false, false]```

### Airdrop

Description: Creates an airdrop. Units with given classes and side are dropped once the condition returns true. The created units are stored in 'ENH_Airdrop_Units' variable which is available on the server machine.

#### Airdrop
Description: Airdrop

Property: ```ENH_Airdrop```


DefaultValue: ```[[], [0, 0, 0], 'false', 500, 200, west]```

### Ambient Flyby

Description: Spawns an air unit that moves from point A to point B, never engaging nor being engaged. It is set as captive and will despawn once it reaches its destination. Flybys can be stopped by setting 'ENH_AmbientFlyby_Enabled' to false on the server machine.

#### Ambient Flyby
Description: Ambient Flyby

Property: ```ENH_ambientFlyby```


DefaultValue: ```[[], [0, 0, 0], [0, 0, 0], 500, 'normal', west, 300]```

### Briefing

Description: BLUFOR

#### Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Situation```


DefaultValue: ```''```

#### Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Mission```


DefaultValue: ```''```

#### Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Execution```


DefaultValue: ```''```

#### Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Signal```


DefaultValue: ```''```

#### Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Situation```


DefaultValue: ```''```

#### Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Mission```


DefaultValue: ```''```

#### Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Execution```


DefaultValue: ```''```

#### Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Signal```


DefaultValue: ```''```

#### Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Independent_Situation```


DefaultValue: ```''```

#### Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Independent_Mission```


DefaultValue: ```''```

#### Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Independent_Execution```


DefaultValue: ```''```

#### Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Independent_Signal```


DefaultValue: ```''```

#### Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Civilian_Situation```


DefaultValue: ```''```

#### Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Civilian_Mission```


DefaultValue: ```''```

#### Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Civilian_Execution```


DefaultValue: ```''```

#### Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_Civilian_Signal```


DefaultValue: ```''```

### Establishing Shot

Description: Plays a fake UAV observational sequence which serves as an establishing shot.

#### Establishing Shot
Description: Establishing Shot

Property: ```ENH_establisingShot```


DefaultValue: ```[[0, 0, 0], getText (configfile >> 'CfgWorlds' >> worldName >> 'description'), 500, 200, 60, 0]```

### Intro Text

Description: Shows an animated text. Can be used to display mission name.

#### Intro Text
Description: Shows an animated text. Can be used to display mission name.

Property: ```ENH_introText```


DefaultValue: ```[0, briefingName, 'by ' + profileName, [daytime, 'HH:MM'] call BIS_fnc_TimeToString, 0]```

### Mission Ending (Casualties)

Description: Ends the mission with custom ending if a certain count of entities of given side was killed. Can be used to fail mission for civilian casualties. In Multiplayer, the mission will be ended for all clients. Custom briefing have to be define in mission config.

#### Mission Ending (Casualties)
Description: Ends the mission with custom ending if a certain count of entities of given side was killed. Can be used to fail mission for civilian casualties. In Multiplayer, the mission will be ended for all clients. Custom briefing have to be define in mission config.

Property: ```ENH_missionEnding_casualties```


DefaultValue: ```[5, 'enddefault', false, civilian]```

## Music, Sound & Radio Settings

#### Volume (Sound)
Description: Volume (Sound)

Property: ```ENH_soundVolume```

DefaultValue: ```1```

#### Volume (Music)
Description: Volume (Music)

Property: ```ENH_musicVolume```


DefaultValue: ```1```

#### Volume (Radio)
Description: Volume (Radio)

Property: ```ENH_radioVolume```


DefaultValue: ```1```

#### Volume (Environment)
Description: Volume (Environment)

Property: ```ENH_environmentVolume```


DefaultValue: ```1```

#### Random Music
Description: Will play randomly selected music at mission start. Input must look as follows: Classname_1 Classname_2 Classname_3 Classname_n.

Property: ```ENH_randomMusic```


DefaultValue: ```[]```

### Single Player Respawn

Description: Enables player and AI to respawn in single player scenarios. Only units with Single Player Respawn enabled in their attributes are affected. For multiplayer scenarios use the multiplayer respawn system.

#### Single Player Respawn
Description: Single Player Respawn

Property: ```ENH_SPR```


DefaultValue: ```[0, 20, false, false, '']```

