The script ```ENH_init3DENMissionPreview.sqf``` is automatically executed when you preview the scenario. The script needs to present in the missionr root folder.

The script can be used to add custom code to your testing routine without it getting accidentatlly published.

Example:
```sqf
//ENH_init3DENMissionPreview.sqf

//Make all units in player group invulnerable during preview
units player apply {_x allowDamage false};

//Give yourself access to an arsenal
["AmmoboxInit", [player, true]] spawn BIS_fnc_arsenal;
```