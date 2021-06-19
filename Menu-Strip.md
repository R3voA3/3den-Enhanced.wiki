<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#about-3den-enhanced">About 3den Enhanced</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#community-wiki">Community Wiki</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#debug-tools">Debug Tools</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#gui-tools">GUI Tools</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#loadout-tools">Loadout Tools</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#miscellaneous-tools">Miscellaneous Tools</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#placement-tools">Placement Tools</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Menu-Strip#utilities">Utilities</a> 
</p>

_**Number of added entries: 84**_
___

# About 3den Enhanced

## Changelog
Description: *TBD*

Weblink: https://steamcommunity.com/sharedfiles/filedetails/changelog/623475643

## Credits
Description: *TBD*

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki/Credits

## Documentation
Description: *TBD*

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki

## Help Translating
Description: *TBD*

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki/Translation

## Steam
Description: *TBD*

Weblink: https://steamcommunity.com/sharedfiles/filedetails/?id=623475643

# Community Wiki

## Code Optimisation
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Code_Optimisation

## Commands by Functionality
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Category:Scripting_Commands_by_Functionality

## Description.ext
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Description.ext

## Functions by Functionality
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Category:Functions_by_Functionality

## Mission Optimisation
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Mission_Optimisation

## Mission Presentation
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Mission_Presentation

## Multiplayer Scripting
Description: *TBD*

Weblink: https://community.bistudio.com/wiki/Multiplayer_Scripting

# Debug Tools

## Clear Chat
Description: *TBD*

Action: ```clearRadio```

## Create Object
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_CreateObject'```

## Log Game Info
Description: *TBD*

Action: ```call ENH_fnc_productInfo```

## Recompile Functions
Description: *TBD*

Action: ```1 call BIS_fnc_recompile; ['ENH_actionPerformed'] call BIS_fnc_3DENNotification```

## RPT Viewer
Description: *TBD*

Action: ```'open' call ENH_fnc_RPTViewer```

## Show Map IDs
Description: *TBD*

Action: ```call ENH_fnc_toggleMapIDs```

## Variable Viewer
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_VariableViewer'```

# GUI Tools

## Export GUI Base Classes
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_ExportGUIDefines'```

## Open GUI Test Grids
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'RscTestGrids'```

## View Control Styles
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'RscTestControlStyles'```

## View Control Types
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'RscTestControlTypes'```

# Loadout Tools

## Apply Loadout/s
Description: *TBD*

Action: ```'apply' call ENH_fnc_loadoutTool```

## Copy Loadout/s
Description: *TBD*

Action: ```'copy' call ENH_fnc_loadoutTool```

## Export Loadout (CfgRespawnInventory)
Description: *TBD*

Action: ```false call ENH_fnc_exportLoadout```

## Export Loadout (Config)
Description: *TBD*

Action: ```true call ENH_fnc_exportLoadout```

## Remove Everything
Description: *TBD*

Action: ```7 call ENH_fnc_removeGear```

## Remove Goggles
Description: *TBD*

Action: ```0 call ENH_fnc_removeGear```

## Remove Headgear
Description: *TBD*

Action: ```1 call ENH_fnc_removeGear```

## Remove NVGs
Description: *TBD*

Action: ```2 call ENH_fnc_removeGear```

## Remove Vests
Description: *TBD*

Action: ```3 call ENH_fnc_removeGear```

## Remove Weapons
Description: *TBD*

Action: ```4 call ENH_fnc_removeGear```

## Vehicle Inventory Manager
Description: *TBD*

Action: ```call ENH_fnc_VIM_open```

# Miscellaneous Tools

## Create Trigger (Whole Map Coverage)
Description: *TBD*

Action: ```private _trigger = create3DENEntity ['Trigger', 'EmptyDetectorArea10x10', [worldSize / 2, worldSize / 2, 0]]; _trigger set3DENAttribute ['size3', [worldSize / 2, worldSize / 2, 0]]; ['ENH_ActionPerformed'] call BIS_fnc_3DENNotification```

## Delete Empty Layers
Description: *TBD*

Action: ```call ENH_fnc_deleteEmptyLayers```

## Export Mission Parameters
Description: *TBD*

Action: ```call ENH_fnc_exportMissionParams```

## Generate Steam Mission Description
Description: *TBD*

Action: ```[] spawn ENH_fnc_generateSteamMissionDescription```

## Switch Time
Description: *TBD*

Action: ```call ENH_fnc_switchTime```

## Toggle AI Features
Description: *TBD*

Action: ```call ENH_fnc_toggleAIFeatures```

## Toggle Drawing of Building Positions
Description: *TBD*

Action: ```call ENH_fnc_toggleDrawBuildingPositions```

## Toggle Drawing of DLC Icons
Description: *TBD*

Action: ```call ENH_fnc_toggleDrawDLCIcons```

## Toggle Drawing of Vehicle Hitpoints
Description: *TBD*

Action: ```call ENH_fnc_toggleDrawHitpoints```

## Toggle Dynamic Simulation
Description: *TBD*

Action: ```[['Object', 'Group'], 'dynamicSimulation'] call ENH_fnc_toggleAttribute```

## Toggle Grass
Description: *TBD*

Action: ```[] spawn ENH_fnc_toggleGrass```

## Toggle Marker Alpha
Description: *TBD*

Action: ```call ENH_fnc_toggleMarkerAlpha```

## Toggle Playable State
Description: *TBD*

Action: ```[['Object'], 'ControlMP'] call ENH_fnc_toggleAttribute```

## Toggle Simple Object
Description: *TBD*

Action: ```[['Object'], 'objectIsSimple'] call ENH_fnc_toggleAttribute```

## Toggle Simulation
Description: *TBD*

Action: ```[['Object'], 'enableSimulation'] call ENH_fnc_toggleAttribute```

# Placement Tools

## Orientate East
Description: *TBD*

Action: ```90 call ENH_fnc_setOrientation```

## Orientate North
Description: *TBD*

Action: ```0 call ENH_fnc_setOrientation```

## Orientate South
Description: *TBD*

Action: ```180 call ENH_fnc_setOrientation```

## Orientate West
Description: *TBD*

Action: ```270 call ENH_fnc_setOrientation```

## Placement Tool
Description: *TBD*

Action: ```call ENH_fnc_placementTools_createDisplay```

## Randomise Direction
Description: *TBD*

Action: ```-1 call ENH_fnc_setOrientation```

## Reverse Direction
Description: *TBD*

Action: ```-2 call ENH_fnc_setOrientation```

# Utilities

## 3DEN Camera Positions
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_3DENCamPositions'```

## 3DEN Radio
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_3DENRadio'```

## Action Creator
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_ActionCreator'```

## Batch Replace
Description: *TBD*

Action: ```call ENH_fnc_batchReplace_createDisplay```

## Briefing Editor
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_briefingEditor'```

## CfgDisabled Commands Template Generator
Description: *TBD*

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_cfgDisabledCommands.sqf'```

## CfgSentences Browser
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_CfgSentencesBrowser'```

## Jukebox
Description: *TBD*

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_jukebox.sqf'```

## Manage Zeus Addons
Description: *TBD*

Action: ```call ENH_fnc_zeusAddons```

## Moon Phases
Description: *TBD*

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_moonPhases.sqf'```

## Name Objects
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_NameObjects'```

## Print Config
Description: *TBD*

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_printConfig.sqf'```

## Scenario Attributes Manager
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_SAM'```

## Script Commands
Description: *TBD*

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_scriptCommands.sqf'```

## Texture Finder
Description: *TBD*

Action: ```findDisplay 313 createDisplay 'ENH_TextureFinder'```

