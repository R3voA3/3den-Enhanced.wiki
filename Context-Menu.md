_**Number of added entries: 14**_
___


# Log Faction Names to Clipboard
Action: ```'FACTIONS' call ENH_fnc_log```

Condition Show: ```hoverObject```
# Log Classes as String to Clipboard
Action: ```'CLASSES' call ENH_fnc_log```

Condition Show: ```selectedObject + selectedWaypoint + selectedLogic + selectedMarker```
# Log Positions (3D) to Clipboard
Action: ```'3D' call ENH_fnc_log```

Condition Show: ```selected - selectedMarker```
# Log Positions (2D) to Clipboard
Action: ```'2D' call ENH_fnc_log```

Condition Show: ```selected```
# Log Grid Position to Clipboard
Action: ```'GRIDPOS' call ENH_fnc_log```

Condition Show: ```1```
# Log 3DEN Entity IDs to Clipboard
Action: ```'IDS' call ENH_fnc_log```

Condition Show: ```selected```
# Log Variable Names to Clipboard
Action: ```'VARNAMES' call ENH_fnc_log```

Condition Show: ```selected```
# Log Object Info
Action: ```'OBJECTINFO' call ENH_fnc_log```

Condition Show: ```hoverObject```
# Measure Distance
Action: ```[] spawn ENH_fnc_measureDistance```

Condition Show: ```1```
# Module Information
Action: ```findDisplay 313 createDisplay 'ENH_ModuleInformation'```

Condition Show: ```hoverLogic```
# Garrison Buildings
Action: ```findDisplay 313 createDisplay 'ENH_Garrison'```

Condition Show: ```selected```
# Create Extraction
Action: ```findDisplay 313 createDisplay 'ENH_Extraction'```

Condition Show: ```hoverObjectVehicle```
# Set Player as Trigger Owner
Action: ```add3DENConnection ['TriggerOwner', get3DENSelected 'Trigger', player]```

Condition Show: ```hoverTrigger```
# Delete Crew
Action: ```call ENH_fnc_deleteCrew```

Condition Show: ```hoverObjectVehicle```
