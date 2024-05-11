Since **3den Enhanced 8.0.0** event scripts are available for almost all 3DEN event handlers.

These scripts are automatically **called** upon certain events. For more information visit [Eden Editor Event Handlers](https://community.bistudio.com/wiki/Arma_3:_Eden_Editor_Event_Handlers).



3den Enhanced will look for the script files inside the **mission root folder**.

## Naming Scheme
The files follow a very simple naming scheme
`ENH_<EVENT>.sqf`

A script that should be called when the scenario preview starts needs to be called: 
`ENH_onMissionPreview.sqf`

## Example Code
```sqf
//ENH_onMissionPreview.sqf

//Make all units in player group invulnerable during preview
units player apply {_x allowDamage false};

//Give yourself access to an arsenal
["AmmoboxInit", [player, true]] spawn BIS_fnc_arsenal;
```

## Available Event Scripts
* ENH_onBeforeMissionPreview.sqf
* ENH_onConnectingEnd.sqf
* ENH_onConnectingStart.sqf
* ENH_onCopy.sqf
* ENH_onCut.sqf
* ENH_onDeleteUnits.sqf
* ENH_onEditableEntityAdded.sqf
* ENH_onEditableEntityRemoved.sqf
* ENH_onEntityAttributeChanged.sqf
* ENH_onEntityDragged.sqf
* ENH_onEntityMenu.sqf
* ENH_onEntityParentChanged.sqf
* ENH_onGridChange.sqf
* ENH_onHistoryChange.sqf
* ENH_onMapClosed.sqf
* ENH_onMapOpened.sqf
* ENH_onMessage.sqf
* ENH_onMissionAttributeChanged.sqf
* ENH_onMissionAutosave.sqf
* ENH_onMissionExportMP.sqf
* ENH_onMissionExportSP.sqf
* ENH_onMissionListChange.sqf
* ENH_onMissionLoad.sqf
* ENH_onMissionNew.sqf
* ENH_onMissionPreview.sqf
* ENH_onMissionPreviewEnd.sqf
* ENH_onMissionSave.sqf
* ENH_onMissionSaveAs.sqf
* ENH_onModeChange.sqf
* ENH_onMoveGridDecrease.sqf
* ENH_onMoveGridIncrease.sqf
* ENH_onMoveGridToggle.sqf
* ENH_onPaste.sqf
* ENH_onPasteUnitOrig.sqf
* ENH_onRedo.sqf
* ENH_onRotateGridDecrease.sqf
* ENH_onRotateGridIncrease.sqf
* ENH_onRotateGridToggle.sqf
* ENH_onScaleGridToggle.sqf
* ENH_onSearchCreate.sqf
* ENH_onSearchEdit.sqf
* ENH_onSelectionChange.sqf
* ENH_onServerToggle.sqf
* ENH_onSubmodeChange.sqf
* ENH_onSurfaceSnapToggle.sqf
* ENH_onTerrainNew.sqf
* ENH_onToggleMapIDs.sqf
* ENH_onToggleMapTextures.sqf
* ENH_onTogglePlaceEmptyVehicle.sqf
* ENH_onUndo.sqf
* ENH_onVerticalToggle.sqf
* ENH_onWidgetArea.sqf
* ENH_onWidgetNone.sqf
* ENH_onWidgetRotation.sqf
* ENH_onWidgetScale.sqf
* ENH_onWidgetToggle.sqf
* ENH_onWidgetTranslation.sqf
* ENH_onWorkspacePartSwitch.sqf