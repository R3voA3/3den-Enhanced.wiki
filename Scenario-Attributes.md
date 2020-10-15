_**Number of added entries: 36**_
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
Description: Terrain Detail

Property: ```ENH_terrainDetail```

DefaultValue: ```-1```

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

## Dynamic AI Skill Settings
Description: Dynamic AI Skill Settings

Property: ```ENH_dynamicSkill```

DefaultValue: ```[false,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5]```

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

## Dynamic AI Skill Settings
Description: Dynamic AI Skill Settings

Property: ```ENH_dynamicSkill```

DefaultValue: ```[false,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5,0.5,0.8,0.3,0.5]```

# Misc

## Debug Options
Description: Debug Options

Property: ```ENH_DebugOptions```

DefaultValue: ```profileNamespace getVariable ['ENH_DebugOptions_Settings',[]]```

# Interface

## Collapse Asset Browser on Start
Description: Collapse Asset Browser on Start

Property: ```ENH_CollapseAssetBrowser```

DefaultValue: ```profileNamespace getVariable ['ENH_CollapseAssetBrowser',false]```

## Collapse Entity List on Start
Description: Collapse Entity List on Start

Property: ```ENH_CollapseEntityList```

DefaultValue: ```profileNamespace getVariable ['ENH_CollapseEntityList',false]```

## Show Left Panel on Start
Description: Show Left Panel on Start

Property: ```ENH_ShowPanelLeft```

DefaultValue: ```profileNamespace getVariable ['ENH_ShowPanelLeft',true]```

## Show Right Panel on Start
Description: Show Right Panel on Start

Property: ```ENH_ShowPanelRight```

DefaultValue: ```profileNamespace getVariable ['ENH_ShowPanelRight',true]```

## Show Entity Counter
Description: Show Entity Counter

Property: ```ENH_Statusbar_EntityCounter```

DefaultValue: ```profileNamespace getVariable ['ENH_Statusbar_EntityCounter',true]```

# Misc

## Editable Objects (Zeus)
Description: Checks all alive objects (except logics) every 60 seconds and makes them available for editing for all curators.\nIf no curators are in game, the attribute will not work.

Property: ```ENH_dynamicGroups```

DefaultValue: ```false```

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

# Map Indicators

## Map Indicators
Description: Map Indicators

Property: ```ENH_mapIndicators```

DefaultValue: ```[false,false,false,false]```

# Ambient Flyby

## Ambient Flyby
Description: Ambient Flyby

Property: ```ENH_ambientFlyby```

DefaultValue: ```[[],[0,0,0],[0,0,0],500,'normal',west,300]```

# Airdrop

## Airdrop
Description: Airdrop

Property: ```ENH_Airdrop```

DefaultValue: ```[[],[0,0,0],'false',500,200,west]```

# Establishing Shot

## Establishing Shot
Description: Establishing Shot

Property: ```ENH_establisingShot```

DefaultValue: ```[[0,0,0],getText (configfile >> 'CfgWorlds' >> worldName >> 'description'),500,200,60,0]```

# Intro Text

## Intro Text
Description: Intro Text

Property: ```ENH_introText```

DefaultValue: ```[0,briefingName,'by ' + profileName,[daytime,'HH:MM'] call BIS_fnc_TimeToString,0]```

# Custom Mission Endings

## Mission Ending (Casualties)
Description: Mission Ending (Casualties)

Property: ```ENH_missionEnding_casualties```

DefaultValue: ```[5,'enddefault',false,civilian]```

# Single Player Respawn

## Single Player Respawn
Description: Single Player Respawn

Property: ```ENH_SPR```

DefaultValue: ```[0,20,false,false]```

