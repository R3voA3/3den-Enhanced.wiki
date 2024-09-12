Since **3den Enhanced 8.0.0** event scripts are available for almost all 3DEN event handlers.

These scripts are automatically **called** upon certain events. For more information visit [Eden Editor Event Handlers](https://community.bistudio.com/wiki/Arma_3:_Eden_Editor_Event_Handlers).

3den Enhanced will look for the script files inside **mission root folder/.enh_eventScripts/<EVENT>.sqf**.

## Naming Scheme
The files follow a very simple naming scheme
`<EVENT>.sqf`

A script that should be called when the scenario preview starts needs to be named:
`onMissionPreview.sqf`

## Example Code
```sqf
//<root>/.enh_eventScripts/onMissionPreview.sqf

//Make all units in player group invulnerable during preview
units player apply {_x allowDamage false};

//Give yourself access to an arsenal
["AmmoboxInit", [player, true]] spawn BIS_fnc_arsenal;
```

## Available Event Scripts
* onBeforeMissionPreview.sqf
* onConnectingEnd.sqf
* onConnectingStart.sqf
* onCopy.sqf
* onCut.sqf
* onDeleteUnits.sqf
* onEditableEntityAdded.sqf
* onEditableEntityRemoved.sqf
* onEntityAttributeChanged.sqf
* onEntityDragged.sqf
* onEntityMenu.sqf
* onEntityParentChanged.sqf
* onGridChange.sqf
* onHistoryChange.sqf
* onMapClosed.sqf
* onMapOpened.sqf
* onMessage.sqf
* onMissionAttributeChanged.sqf
* onMissionAutosave.sqf
* onMissionExportMP.sqf
* onMissionExportSP.sqf
* onMissionListChange.sqf
* onMissionLoad.sqf
* onMissionNew.sqf
* onMissionPreview.sqf
* onMissionPreviewEnd.sqf
* onMissionSave.sqf
* onMissionSaveAs.sqf
* onModeChange.sqf
* onMoveGridDecrease.sqf
* onMoveGridIncrease.sqf
* onMoveGridToggle.sqf
* onPaste.sqf
* onPasteUnitOrig.sqf
* onRedo.sqf
* onRotateGridDecrease.sqf
* onRotateGridIncrease.sqf
* onRotateGridToggle.sqf
* onScaleGridToggle.sqf
* onSearchCreate.sqf
* onSearchEdit.sqf
* onSelectionChange.sqf
* onServerToggle.sqf
* onSubmodeChange.sqf
* onSurfaceSnapToggle.sqf
* onTerrainNew.sqf
* onToggleMapIDs.sqf
* onToggleMapTextures.sqf
* onTogglePlaceEmptyVehicle.sqf
* onUndo.sqf
* onVerticalToggle.sqf
* onWidgetArea.sqf
* onWidgetNone.sqf
* onWidgetRotation.sqf
* onWidgetScale.sqf
* onWidgetToggle.sqf
* onWidgetTranslation.sqf
* onWorkspacePartSwitch.sqf
