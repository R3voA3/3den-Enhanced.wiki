<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#date">Date</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#visual-settings">Visual Settings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#respawn">Respawn</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#dynamic-groups">Dynamic Groups</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#dynamic-ai-skill-settings">Dynamic AI Skill Settings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#camera">Camera</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#interface">Interface</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#debug-options">Debug Options</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#misc">Misc</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#airdrop">Airdrop</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#ambient-flyby">Ambient Flyby</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#briefing">Briefing</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#establishing-shot">Establishing Shot</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#intro-text">Intro Text</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#custom-mission-endings">Custom Mission Endings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#music,-sound-&-radio-settings">Music, Sound & Radio Settings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Scenario-Attributes#single-player-respawn">Single Player Respawn</a> 
</p>


_**Number of added entries: 90**_
___


# Date

## Time Multiplier
Description: Set how fast the time will pass.

Property: ```ENH_timeMultiplier```

DefaultValue: ```1```

# Visual Settings

## View Distance
Description: Keep in mind that this setting can be limited bei either the server or the player's visual settings. Additionally, the object view distance cannot be higher than the view distance.

Property: ```ENH_viewDistance```

DefaultValue: ```-1```

## Object View Distance
Description: Keep in mind that this setting can be limited bei either the server or the player's visual settings. Additionally, the object view distance cannot be higher than the view distance.

Property: ```ENH_objViewDistance```

DefaultValue: ```-1```

## Terrain Detail
Description: Sets the terrain detail.

Property: ```ENH_terrainDetail```

DefaultValue: ``````

# Respawn

## Respawn Tickets BLUFOR
Description: Respawn Tickets BLUFOR

Property: ```ENH_respawnTickets_west```

DefaultValue: ```0```

## Respawn Tickets OPFOR
Description: Respawn Tickets OPFOR

Property: ```ENH_respawnTickets_east```

DefaultValue: ```0```

## Respawn Tickets INDFOR
Description: Respawn Tickets INDFOR

Property: ```ENH_respawnTickets_independent```

DefaultValue: ```0```

## Respawn Tickets CIVFOR
Description: Respawn Tickets CIVFOR

Property: ```ENH_respawnTickets_civilian```

DefaultValue: ```0```

## Save Loadout
Description: Restores the loadout on respawn.

Property: ```ENH_saveLoadout```

DefaultValue: ```false```

# Dynamic Groups

## Enable
Description: Enable the Dynamic Groups system.

Property: ```ENH_dynamicGroups```

DefaultValue: ```false```

# Dynamic AI Skill Settings

## Subcategory (Used for describing the following attributes)
Description: Calculates AI skill based on player count and set base values. Skill will be dynamically changed when a player connects or disconnects. Works for up to four players only!
## Dynamic AI Skill Settings
Description: Dynamic AI Skill Settings

Property: ```ENH_dynamicSkill```

DefaultValue: ```[false, 0.5, 0.3, 0.8, 0.5, 0.5, 0.3, 0.8, 0.5, 0.5, 0.3, 0.8, 0.5, 0.3, 0.3, 0.8, 0.5]```

# Camera

## Enable Dynamic View Distance
Description: View distance and object view distance will be changed according to camera height. This option might cause performance issues on weak systems.

Property: ```ENH_DynamicViewDistance```

DefaultValue: ```false```

# Interface

## Collapse Asset Browser on Start
Description: Collapse Asset Browser on Start

Property: ```ENH_CollapseAssetBrowser```

DefaultValue: ```false```

## Collapse Entity List on Start
Description: Collapse Entity List on Start

Property: ```ENH_CollapseEntityList```

DefaultValue: ```false```

## Show Left Panel on Start
Description: Show Left Panel on Start

Property: ```ENH_ShowPanelLeft```

DefaultValue: ```false```

## Show Right Panel on Start
Description: Show Right Panel on Start

Property: ```ENH_ShowPanelRight```

DefaultValue: ```false```

## Show Entity Counter
Description: Show Entity Counter

Property: ```ENH_Statusbar_EntityCounter```

DefaultValue: ```true```

## Menu Strip Entries
Description: Uncheck entries to hide them. Unchecking folders will cause all entries in the folder to get removed.\nChanges require a restart of Eden Editor to take effect!

Property: ```ENH_MenuStrip_Blacklist```

DefaultValue: ```true```

# Debug Options

## Subcategory (Used for describing the following attributes)
Description: These settings help you test your scenarios during preview. They will not be saved in the mission.sqm so they won't effect your scenario when you publish it. Disabled in multiplayer.
## Enable Arsenal
Description: Enable Arsenal

Property: ```ENH_DebugOptions_Arsenal```

DefaultValue: ```false```

## Enable Virtual Garage
Description: Enable Virtual Garage

Property: ```ENH_DebugOptions_Garage```

DefaultValue: ```false```

## Show FPS
Description: Show FPS

Property: ```ENH_DebugOptions_FPS```

DefaultValue: ```false```

## Kill Units (BLUFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillBLUFOR```

DefaultValue: ```false```

## Kill Units (OPFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillOPFOR```

DefaultValue: ```false```

## Kill Units (INDFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillINDFOR```

DefaultValue: ```false```

## Kill Units (CIVFOR)
Description: Adds an entry to the action menu during scenario preview which instantly kills all units of given side.

Property: ```ENH_DebugOptions_KillCIVFOR```

DefaultValue: ```false```

## Kill Cursor Target
Description: Adds an entry to the action menu during scenario preview which instantly kills the unit the player is looking at.

Property: ```ENH_DebugOptions_KillCursor```

DefaultValue: ```false```

## Delete Corpses
Description: Delete Corpses

Property: ```ENH_DebugOptions_DeleteCorpse```

DefaultValue: ```false```

## Teleport
Description: Allows for teleportation in 3D scene. Player is always teleported to the position at the center of the screen.

Property: ```ENH_DebugOptions_Teleport```

DefaultValue: ```false```

## Variable Viewer
Description: Variable Viewer

Property: ```ENH_DebugOptions_VariableViewer```

DefaultValue: ```false```

## Log active Scripts
Description: All active scripts and mission event handlers will be logged into the .rpt file.

Property: ```ENH_DebugOptions_ActiveScripts```

DefaultValue: ```false```

## Subcategory (Used for describing the following attributes)
Description: Player
## Enable Invulnerability
Description: Enable Invulnerability

Property: ```ENH_DebugOptions_Invulnerability```

DefaultValue: ```false```

## Enable Captive Mode
Description: Unit will behave neutral and will join the civilian side.

Property: ```ENH_DebugOptions_Captive```

DefaultValue: ```false```

## Disable Stamina
Description: Disable Stamina

Property: ```ENH_DebugOptions_Stamina```

DefaultValue: ```false```

## Enable Bullet Tracking
Description: Activates bullet tracing for player unit during scenario preview.

Property: ```ENH_DebugOptions_BulletTracking```

DefaultValue: ```false```

## Enable Zeus
Description: Enable Zeus

Property: ```ENH_DebugOptions_Zeus```

DefaultValue: ```false```

## Disable Weapon Recoil
Description: Disable Weapon Recoil

Property: ```ENH_DebugOptions_NoRecoil```

DefaultValue: ```false```

## Disable Weapon Sway
Description: Disable Weapon Sway

Property: ```ENH_DebugOptions_NoSway```

DefaultValue: ```false```

## Enable Unlimited Ammunition
Description: Enable Unlimited Ammunition

Property: ```ENH_DebugOptions_UnlimitedAmmo```

DefaultValue: ```false```

## Disable Reload Time
Description: Disable Reload Time

Property: ```ENH_DebugOptions_NoReload```

DefaultValue: ```false```

## Subcategory (Used for describing the following attributes)
Description: Draw
## Draw Trigger Areas
Description: Trigger areas will be drawn during preview. Small triggers areas are not drawn.

Property: ```ENH_DebugOptions_DrawTriggers```

DefaultValue: ```false```

## Debug Path
Description: Debug Path

Property: ```ENH_DebugOptions_DebugPath```

DefaultValue: ```0```

## Show Units
Description: All units and their movement will be visible on the map during scenario preview.

Property: ```ENH_DebugOptions_ShowUnits```

DefaultValue: ```false```

## Draw Unit Icons
Description: Draws information of nearby units and vehicles.

Property: ```ENH_DebugOptions_DrawIcons```

DefaultValue: ```false```

## Show Waypoints
Description: Shows the waypoints of all groups on the map.

Property: ```ENH_DebugOptions_ShowWaypoints```

DefaultValue: ```false```

## Draw View Direction
Description: Draws the view- and aiming position of nearby units.

Property: ```ENH_DebugOptions_DrawViewDirection```

DefaultValue: ```false```

## Subcategory (Used for describing the following attributes)
Description: Environment
## Skip Time
Description: Skip Time

Property: ```ENH_DebugOptions_SkipTime```

DefaultValue: ```false```

## Time Multiplier
Description: Time Multiplier

Property: ```ENH_DebugOptions_TimeMultiplier```

DefaultValue: ```false```

# Misc

## Editable Objects (Zeus)
Description: Checks all alive objects (except logics) every 60 seconds and makes them available for editing for all curators.\nIf no curators are in game, the attribute will not work.

Property: ```ENH_AddObjectsToZeus```

DefaultValue: ```false```

## Map Indicators
Description: Map Indicators

Property: ```ENH_mapIndicators```

DefaultValue: ```[false, false, false, false]```

# Airdrop

## Subcategory (Used for describing the following attributes)
Description: Creates an airdrop. Units with given classes and side are dropped once the condition returns true. The created units are stored in 'ENH_Airdrop_Units' variable which is available on the server machine.
## Airdrop
Description: Airdrop

Property: ```ENH_Airdrop```

DefaultValue: ```[[], [0, 0, 0], 'false', 500, 200, west]```

# Ambient Flyby

## Subcategory (Used for describing the following attributes)
Description: Spawns an air unit that moves from point A to point B, never engaging nor being engaged. It is set as captive and will despawn once it reaches its destination. Flybys can be stopped by setting 'ENH_AmbientFlyby_Enabled' to false on the server machine.
## Ambient Flyby
Description: Ambient Flyby

Property: ```ENH_ambientFlyby```

DefaultValue: ```[[], [0, 0, 0], [0, 0, 0], 500, 'normal', west, 300]```

# Briefing

## Subcategory (Used for describing the following attributes)
Description: BLUFOR
## Situation
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Situation```

DefaultValue: ```''```

## Mission
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Mission```

DefaultValue: ```''```

## Execution
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Execution```

DefaultValue: ```''```

## Signal
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Signal```

DefaultValue: ```''```

## Subcategory (Used for describing the following attributes)
Description: OPFOR
## Situation
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Situation```

DefaultValue: ```''```

## Mission
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Mission```

DefaultValue: ```''```

## Execution
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Execution```

DefaultValue: ```''```

## Signal
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Signal```

DefaultValue: ```''```

## Subcategory (Used for describing the following attributes)
Description: Independent
## Situation
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Situation```

DefaultValue: ```''```

## Mission
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Mission```

DefaultValue: ```''```

## Execution
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Execution```

DefaultValue: ```''```

## Signal
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Signal```

DefaultValue: ```''```

## Subcategory (Used for describing the following attributes)
Description: Civilian
## Situation
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Situation```

DefaultValue: ```''```

## Mission
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Mission```

DefaultValue: ```''```

## Execution
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Execution```

DefaultValue: ```''```

## Signal
Description: These briefings work in singleplayer, multiplayer and for JIP players. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Signal```

DefaultValue: ```''```

# Establishing Shot

## Subcategory (Used for describing the following attributes)
Description: Plays a fake UAV observational sequence which serves as an establishing shot.
## Establishing Shot
Description: Establishing Shot

Property: ```ENH_establisingShot```

DefaultValue: ```[[0, 0, 0], getText (configfile >> 'CfgWorlds' >> worldName >> 'description'), 500, 200, 60, 0]```

# Intro Text

## Subcategory (Used for describing the following attributes)
Description: Shows an animated text. Can be used to display mission name.
## Intro Text
Description: Shows an animated text. Can be used to display mission name.

Property: ```ENH_introText```

DefaultValue: ```[0, briefingName, 'by ' + profileName, [daytime, 'HH:MM'] call BIS_fnc_TimeToString, 0]```

# Custom Mission Endings

## Subcategory (Used for describing the following attributes)
Description: Ends the mission with custom ending if a certain count of entities of given side was killed. Can be used to fail mission for civilian casualties. In Multiplayer, the mission will be ended for all clients. Custom briefing have to be define in mission config.
## Mission Ending (Casualties)
Description: Mission Ending (Casualties)

Property: ```ENH_missionEnding_casualties```

DefaultValue: ```[5, 'enddefault', false, civilian]```

# Music, Sound & Radio Settings

## Volume (Sound)
Description: Volume (Sound)

Property: ```ENH_soundVolume```

DefaultValue: ```1```

## Volume (Music)
Description: Volume (Music)

Property: ```ENH_musicVolume```

DefaultValue: ```1```

## Volume (Radio)
Description: Volume (Radio)

Property: ```ENH_radioVolume```

DefaultValue: ```1```

## Random Music
Description: Will play randomly selected music at mission start. Input must look as follows: Classname_1 Classname_2 Classname_3 Classname_n.

Property: ```ENH_randomMusic```

DefaultValue: ```[]```

# Single Player Respawn

## Subcategory (Used for describing the following attributes)
Description: Enables player and AI to respawn in single player scenarios. Only units with Single Player Respawn enabled in their attributes are affected. For multiplayer scenarios use the multiplayer respawn system.
## Single Player Respawn
Description: Single Player Respawn

Property: ```ENH_SPR```

DefaultValue: ```[0, 20, false, false]```

