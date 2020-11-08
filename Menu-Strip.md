_**Number of added entries: 83**_
___


# About 3den Enhanced
### Forums
Weblink: https://forums.bistudio.com/topic/188312-3den-enhanced/

### Changelog
Weblink: https://steamcommunity.com/sharedfiles/filedetails/changelog/623475643

### Steam
Weblink: https://steamcommunity.com/sharedfiles/filedetails/?id=623475643

### Help Translating (GitHub)
Weblink: https://github.com/RevoArma3/3den-Enhanced

### Documentation
Weblink: https://github.com/R3voA3/3den-Enhanced/wiki

### Credits
Weblink: https://github.com/R3voA3/3den-Enhanced/wiki/Credits

# Placement Tools
### Placement Tool
Action: ```call ENH_fnc_placementTools_createDisplay```

### 

### Randomise Direction
Action: ```-1 call ENH_fnc_setOrientation```

### Reverse Direction
Action: ```-2 call ENH_fnc_setOrientation```

### 

### Orientate North
Action: ```0 call ENH_fnc_setOrientation```

### Orientate East
Action: ```90 call ENH_fnc_setOrientation```

### Orientate South
Action: ```180 call ENH_fnc_setOrientation```

### Orientate West
Action: ```270 call ENH_fnc_setOrientation```

# Debug Tools
### Log Game Info
Action: ```call ENH_fnc_productInfo```

### Recompile Functions
Action: ```1 call BIS_fnc_recompile; ['ENH_actionPerformed'] call BIS_fnc_3DENNotification```

### Show Map IDs
Action: ```call ENH_fnc_toggleMapIDs```

### Clear Chat
Action: ```clearRadio```

### View Latest RPT
Action: ```findDisplay 313 createDisplay 'ENH_RPT'```

# Loadout Tools
### Vehicle Inventory Manager
Action: ```call ENH_fnc_IM_open```

### Copy Loadout/s
Action: ```'copy' call ENH_fnc_loadoutTool```

### Apply Loadout/s
Action: ```'apply' call ENH_fnc_loadoutTool```

### Export Loadout (Config)
Action: ```true call ENH_fnc_exportLoadout```

### Export Loadout (CfgRespawnInventory)
Action: ```false call ENH_fnc_exportLoadout```

### 

### Remove NVGs
Action: ```2 call ENH_fnc_removeGear```

### Remove Vests
Action: ```3 call ENH_fnc_removeGear```

### Remove Goggles
Action: ```0 call ENH_fnc_removeGear```

### Remove Headgear
Action: ```1 call ENH_fnc_removeGear```

### Remove Weapons
Action: ```4 call ENH_fnc_removeGear```

# GUI Tools
### Export GUI Base Classes (All)
Action: ```'' call BIS_fnc_exportGUIBaseClasses; ['ENH_DataCopied'] call BIS_fnc_3DENNotification```

### Export GUI Base Classes (Default)
Action: ```'Default' call BIS_fnc_exportGUIBaseClasses; ['ENH_DataCopied'] call BIS_fnc_3DENNotification```

### Export GUI Base Classes (Eden only)
Action: ```'3DEN' call BIS_fnc_exportGUIBaseClasses; ['ENH_DataCopied'] call BIS_fnc_3DENNotification```

### 

### Open GUI Test Grids
Action: ```findDisplay 313 createDisplay 'RscTestGrids'```

### View Control Styles
Action: ```findDisplay 313 createDisplay 'RscTestControlStyles'```

### View Control Types
Action: ```findDisplay 313 createDisplay 'RscTestControlTypes'```

# Utilities
### CfgDisabled Commands Template Generator
Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_cfgDisabledCommands.sqf'```

### Jukebox
Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_jukebox.sqf'```

### Moon Phases
Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_moonPhases.sqf'```

### Print Config
Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_printConfig.sqf'```

### Script Commands
Action: ```[] execVM 'A3\Functions_F\Debug\Utilities\utility_scriptCommands.sqf'```

### 

### 3DEN Radio
Action: ```findDisplay 313 createDisplay 'ENH_3DENRadio'```

### 3DEN Camera Positions
Action: ```findDisplay 313 createDisplay 'ENH_3DENCamPositions'```

### Scenario Attributes Manager
Action: ```findDisplay 313 createDisplay 'ENH_ScenarioAttributesManager'```

### CfgSentences Browser
Action: ```findDisplay 313 createDisplay 'ENH_CfgSentencesBrowser'```

### Texture Finder
Action: ```findDisplay 313 createDisplay 'ENH_TextureFinder'```

### Variable Viewer
Action: ```findDisplay 313 createDisplay 'ENH_VariableViewer'```

### 

### Briefing Editor
Action: ```findDisplay 313 createDisplay 'ENH_briefingEditor'```

### Action Creator
Action: ```findDisplay 313 createDisplay 'ENH_ActionCreator'```

### Batch Replace
Action: ```call ENH_fnc_batchReplace_createDisplay```

### Name Objects
Action: ```findDisplay 313 createDisplay 'ENH_NameObjects'```

# Miscellaneous Tools
### Delete Empty Layers
Action: ```call ENH_fnc_deleteEmptyLayers```

### Export Mission Parameters
Action: ```copyToClipboard loadFile '3denEnhanced\missionParameters.hpp'; ['ENH_DataCopied'] call BIS_fnc_3DENNotification```

### Generate Steam Mission Description
Action: ```[] spawn ENH_fnc_generateSteamMissionDescription```

### Switch Time
Action: ```call ENH_fnc_switchTime```

### 

### Toggle Grass
Action: ```[] spawn ENH_fnc_toggleGrass```

### Toggle Simple Object
Action: ```[['Object'],'objectIsSimple'] call ENH_fnc_toggleAttribute```

### Toggle Simulation
Action: ```[['Object'],'enableSimulation'] call ENH_fnc_toggleAttribute```

### Toggle Dynamic Simulation
Action: ```[['Object','Group'],'dynamicSimulation'] call ENH_fnc_toggleAttribute```

### Toggle Drawing of Building Positions
Action: ```call ENH_fnc_toggleDrawBuildingPositions```

### Toggle Drawing of DLC Icons
Action: ```call ENH_fnc_toggleDrawDLCIcons```

### Toggle AI Features
Action: ```call ENH_fnc_toggleAIFeatures```

# Community Help
### KK's Blog
Weblink: http://killzonekid.com/

### Script Examples by Kylania
Weblink: http://www.kylania.com/ex/

### Scripting for Beginners
Weblink: https://forums.bohemia.net/forums/topic/216796-arma-3-scripting-tutorials-from-gokitty1199im-sorry-buffaloboth-me/

### Guide: Mission & Campaign making
Weblink: https://forums.bistudio.com/topic/190820-thegens-guide-to-mission-campaign-making/

### Focker's Scripting Tutorial
Weblink: http://www.armaholic.com/page.php?id=20465

### Scripting Examples by Foxhound International
Weblink: http://foxhound.international/development.html

### AI Compilation List by Gunter Severloh
Weblink: https://forums.bistudio.com/topic/165560-ai-compilation-list-of-addonsmodsscripts-misc/

# Community Wiki
### Functions Overview
Weblink: https://community.bistudio.com/wiki/Functions_by_Functionality

### Mission Presentation
Weblink: https://community.bistudio.com/wiki/Mission_Presentation

### Description.ext
Weblink: https://community.bistudio.com/wiki/Description.ext

### Code Optimisation
Weblink: https://community.bistudio.com/wiki/Code_Optimisation

### Mission Optimisation
Weblink: https://community.bistudio.com/wiki/Mission_Optimisation

### Multiplayer Scripting
Weblink: https://community.bistudio.com/wiki/Multiplayer_Scripting

