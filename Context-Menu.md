_**Number of added entries: 14**_
___


## Log Faction Names to Clipboard
Action: ```call ENH_fnc_logFactions```

Condition Show: ```hoverObject```
## Log Classes as String to Clipboard
Action: ```call ENH_fnc_logClassesString```

Condition Show: ```selectedObject + selectedWaypoint + selectedLogic + selectedMarker```
## Log Positions (3D) to Clipboard
Action: ```call ENH_fnc_logPositions3D```

Condition Show: ```selected - selectedMarker```
## Log Positions (2D) to Clipboard
Action: ```call ENH_fnc_logPositions2D```

Condition Show: ```selected```
## Log Grid Position to Clipboard
Action: ```call ENH_fnc_logGridPosition```

Condition Show: ```1```
## Log 3DEN Entity IDs to Clipboard
Action: ```call ENH_fnc_log3DENIDs```

Condition Show: ```selected```
## Log Object Info
Action: ```call ENH_fnc_logObjectInfo```

Condition Show: ```hoverObject```
## Measure Distance
Action: ```[] spawn ENH_fnc_measureDistance```

Condition Show: ```1```
## Module Information
Action: ```findDisplay 313 createDisplay 'ENH_ModuleInformation'```

Condition Show: ```hoverLogic```
## Garrison Buildings
Action: ```findDisplay 313 createDisplay 'ENH_Garrison'```

Condition Show: ```selected```
## Create Extraction
Action: ```findDisplay 313 createDisplay 'ENH_Extraction'```

Condition Show: ```hoverObjectVehicle```
## Set Player as Trigger Owner
Action: ```add3DENConnection ['TriggerOwner',get3DENSelected 'Trigger',player]```

Condition Show: ```hoverTrigger```
## Delete Crew
Action: ```call ENH_fnc_deleteCrew```

Condition Show: ```hoverObjectVehicle```
## Move Camera to First Person View
Action: ```call ENH_fnc_firstPerson```

Condition Show: ```hoverObjectBrain```
