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
Description: Opens the Steam changelog.

Weblink: https://steamcommunity.com/sharedfiles/filedetails/changelog/623475643

## Credits
Description: Shows all contributors.

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki/Credits

## Documentation
Description: Opens the 3den Enhanced documentation.

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki

## Help Translating
Description: Opens 3den Enhanced documentation about translating.

Weblink: https://github.com/R3voA3/3den-Enhanced/wiki/Translation

## Steam
Description: Open 3den Enhanced Steam page.

Weblink: https://steamcommunity.com/sharedfiles/filedetails/?id=623475643

# Community Wiki

## Code Optimisation
Description: Open commmunity wiki page about code optimisation.

Weblink: https://community.bistudio.com/wiki/Code_Optimisation

## Commands by Functionality
Description: Open commmunity wiki page about commands.

Weblink: https://community.bistudio.com/wiki/Category:Scripting_Commands_by_Functionality

## Description.ext
Description:  Open commmunity wiki page about code description.ext.

Weblink: https://community.bistudio.com/wiki/Description.ext

## Functions by Functionality
Description:  Open commmunity wiki page about functions.

Weblink: https://community.bistudio.com/wiki/Category:Functions_by_Functionality

## Mission Optimisation
Description:  Open commmunity wiki page about mission optimisation.

Weblink: https://community.bistudio.com/wiki/Mission_Optimisation

## Mission Presentation
Description:  Open commmunity wiki page about mission presentation.

Weblink: https://community.bistudio.com/wiki/Mission_Presentation

## Multiplayer Scripting
Description:  Open commmunity wiki page about multiplayer scripting.

Weblink: https://community.bistudio.com/wiki/Multiplayer_Scripting

# Debug Tools

## Clear Chat
Description: Clears all system messages from the chat window.

Action: ```clearRadio```

## Create Object
Description: Opens a GUI which allows you to spawn objects normally not available in Eden Editor. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_CreateObject'```

## Log Game Info
Description: Logs various information about the game.

Action: ```call ENH_fnc_productInfo```

## Recompile Functions
Description: Recompiles all functions. See BIS_fnc_recompile on the community wiki.

Action: ```1 call BIS_fnc_recompile; ['ENH_actionPerformed'] call BIS_fnc_3DENNotification```

## RPT Viewer
Description: Opens the RPT Viewer. See GUI documentation for detailed information.

Action: ```'open' call ENH_fnc_RPTViewer```

## Show Map IDs
Description: *TBD*

Action: ```call ENH_fnc_toggleMapIDs```

## Variable Viewer
Description: Opens the Variable Viewer. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_VariableViewer'```

# GUI Tools

## Export GUI Base Classes
Description: Open a GUI to export GUI base classes. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_ExportGUIDefines'```

## Open GUI Test Grids
Description: Opens a GUI for testing different UI grids.

Action: ```findDisplay 313 createDisplay 'RscTestGrids'```

## View Control Styles
Description: Opens a GUI that shows control styles.

Action: ```findDisplay 313 createDisplay 'RscTestControlStyles'```

## View Control Types
Description: Opens a GUI that shows control types.

Action: ```findDisplay 313 createDisplay 'RscTestControlTypes'```

# Loadout Tools

## Apply Loadout/s
Description: Apply copied loadout to all selected entities.

Action: ```'apply' call ENH_fnc_loadoutTool```

## Copy Loadout/s
Description: Copies loadout of all selected entities.

Action: ```'copy' call ENH_fnc_loadoutTool```

## Export Loadout (CfgRespawnInventory)
Description: Exports loadout in CfgRespawnInventory format. 

Action: ```false call ENH_fnc_exportLoadout```

## Export Loadout (Config)
Description: Exports loadout in config format.

Action: ```true call ENH_fnc_exportLoadout```

## Remove Everything
Description: Clear inventory of all selected entities.

Action: ```7 call ENH_fnc_removeGear```

## Remove Goggles
Description: Removes goggles of all selected entities.

Action: ```0 call ENH_fnc_removeGear```

## Remove Headgear
Description: Removes headgear of all selected entities.

Action: ```1 call ENH_fnc_removeGear```

## Remove NVGs
Description: Removes NVG of all selected entities.

Action: ```2 call ENH_fnc_removeGear```

## Remove Vests
Description: Removes vest of all selected entities.

Action: ```3 call ENH_fnc_removeGear```

## Remove Weapons
Description: Removes weapons of all selected entities.

Action: ```4 call ENH_fnc_removeGear```

## Vehicle Inventory Manager
Description: Opes the Vehicle Inventory Manager. See GUI documentation for detailed information.

Action: ```call ENH_fnc_VIM_open```

# Miscellaneous Tools

## Create Trigger (Whole Map Coverage)
Description: Creates a trigger which covers exactly the whole map.

Action: ```private _trigger = create3DENEntity ['Trigger', 'EmptyDetectorArea10x10', [worldSize / 2, worldSize / 2, 0]]; _trigger set3DENAttribute ['size3', [worldSize / 2, worldSize / 2, 0]]; ['ENH_ActionPerformed'] call BIS_fnc_3DENNotification```

## Delete Empty Layers
Description: Removes all empty layers. Execute multiple times if empty sub-layers exist.

Action: ```call ENH_fnc_deleteEmptyLayers```

## Export Mission Parameters
Description: Exports mission parameters. See [Mission Parameters](https://community.bistudio.com/wiki/Mission_Parameters) for more information.

Action: ```call ENH_fnc_exportMissionParams```

## Generate Steam Mission Description
Description: Creates a generic mission description for Steam. Opens publish mission interface.

Action: ```[] spawn ENH_fnc_generateSteamMissionDescription```

## Switch Time
Description: Switches the time and weather in Eden Editor so editing can be done with best visibility. Changes are not applied to the scenario. Press again to revert.

Action: ```call ENH_fnc_switchTime```

## Toggle AI Features
Description: Will toggle all AI features (Inverse their state).

Action: ```call ENH_fnc_toggleAIFeatures```

## Toggle Drawing of Building Positions
Description: Draws building positions of nearby buildings.

Action: ```call ENH_fnc_toggleDrawBuildingPositions```

## Toggle Drawing of DLC Icons
Description: Draws DLC icons of all nearby entities.

Action: ```call ENH_fnc_toggleDrawDLCIcons```

## Toggle Drawing of Vehicle Hitpoints
Description: Draws hitpoints of selected entity.

Action: ```call ENH_fnc_toggleDrawHitpoints```

## Toggle Dynamic Simulation
Description: Toggles dynamic simulation of all selected entities.

Action: ```[['Object', 'Group'], 'dynamicSimulation'] call ENH_fnc_toggleAttribute```

## Toggle Grass
Description: Hides grass in Eden Editor.

Action: ```[] spawn ENH_fnc_toggleGrass```

## Toggle Marker Alpha
Description: Changes the marker alpha of markers to 1. That way they can be selected if marker alpha was 0 before. This change is applied to the scenario so make sure to undo the effect by using the tool again.

Action: ```call ENH_fnc_toggleMarkerAlpha```

## Toggle Playable State
Description: Toggles playable state of all selected entities.

Action: ```[['Object'], 'ControlMP'] call ENH_fnc_toggleAttribute```

## Toggle Simple Object
Description: Toggles simple object state of all selected entities.

Action: ```[['Object'], 'objectIsSimple'] call ENH_fnc_toggleAttribute```

## Toggle Simulation
Description: Toggles simulation of all selected entities.

Action: ```[['Object'], 'enableSimulation'] call ENH_fnc_toggleAttribute```

# Placement Tools

## Orientate East
Description: Orients all selected entities to east.

Action: ```90 call ENH_fnc_setOrientation```

## Orientate North
Description: Orients all selected entities to north.

Action: ```0 call ENH_fnc_setOrientation```

## Orientate South
Description: Orients all selected entities to south.

Action: ```180 call ENH_fnc_setOrientation```

## Orientate West
Description: Orients all selected entities to west.

Action: ```270 call ENH_fnc_setOrientation```

## Placement Tool
Description: Opens Placement Tool GUI. See GUI documentation for detailed information.

Action: ```call ENH_fnc_placementTools_createDisplay```

## Randomise Direction
Description: Randomises direction of all selected entities.

Action: ```-1 call ENH_fnc_setOrientation```

## Reverse Direction
Description: Reverses direction of all selected entities.

Action: ```-2 call ENH_fnc_setOrientation```

## Align to X+
Description: Aligns all selected entities with the farthest east entity.

Action: ```[0] call ENH_fnc_alignEntities```

## Align to X-
Description: Aligns all selected entities with the farthest west entity.

Action: ```[0, false] call ENH_fnc_alignEntities```

## Align to Y+
Description: Aligns all selected entities with the farthest north entity.

Action: ```[1] call ENH_fnc_alignEntities```

## Align to Y-
Description: Aligns all selected entities with the farthest south entity.

Action: ```[1, false] call ENH_fnc_alignEntities```

## Align to Z+
Description: Aligns all selected entities with the highest entity.

Action: ```[2] call ENH_fnc_alignEntities```

## Align to Z-
Description: Aligns all selected entities with the lowest entity.

Action: ```[2, false] call ENH_fnc_alignEntities```

## Space along X-Axis
Description: Spaces all selected entities equally along the X-axis.

Action: ```0 call ENH_fnc_spaceEqually```

## Space along Y-Axis
Description: Spaces all selected entities equally along the y-axis.

Action: ```1 call ENH_fnc_spaceEqually```

## Space along Z-Axis
Description: Spaces all selected entities equally along the z-axis.


# Utilities

## 3DEN Camera Positions
Description: Opens 3DEN Camera Positions GUI. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_3DENCamPositions'```

## 3DEN Radio
Description: Opens 3DEN Radio. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_3DENRadio'```

## Action Creator
Description: Opens Action Creator GUI. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_ActionCreator'```

## Batch Replace
Description: Opens Batch Replace GUI. See GUI documentation for detailed information.

Action: ```call ENH_fnc_batchReplace_createDisplay```

## Briefing Editor
Description: Opens the Briefing Editor. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_briefingEditor'```

## CfgDisabled Commands Template Generator
Description: See [Arma 3: Utilities](https://community.bistudio.com/wiki/Arma_3:_Utilities)

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_cfgDisabledCommands.sqf'```

## CfgSentences Browser
Description: Opens the CfgSentences Browser. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_CfgSentencesBrowser'```

## Jukebox
Description: See [Arma 3: Utilities](https://community.bistudio.com/wiki/Arma_3:_Utilities)

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_jukebox.sqf'```

## Manage Zeus Addons
Description: Opens the Mange Zeus Addons GUI. See GUI documentation for detailed information.

Action: ```call ENH_fnc_zeusAddons```

## Moon Phases
Description: See [Arma 3: Utilities](https://community.bistudio.com/wiki/Arma_3:_Utilities)

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_moonPhases.sqf'```

## Name Objects
Description: Opens the Name Objects GUI. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_NameObjects'```

## Print Config
Description: See [Arma 3: Utilities](https://community.bistudio.com/wiki/Arma_3:_Utilities)

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_printConfig.sqf'```

## Scenario Attributes Manager
Description: Opens the Scenario Attributes Manager. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_SAM'```

## Script Commands
Description: See [Arma 3: Utilities](https://community.bistudio.com/wiki/Arma_3:_Utilities)

Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_scriptCommands.sqf'```

## Texture Finder
Description: Opens the Texture Finder. See GUI documentation for detailed information.

Action: ```findDisplay 313 createDisplay 'ENH_TextureFinder'```

