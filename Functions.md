_**Number of added entries: 172**_
___



# ENH_fnc_3DENCam_deleteEntry
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Removes an entry from listBox. Saves list to profileNamespace.

  Parameter(s):
  0: STRING - Action to be taken

  Returns:
  -
```
# ENH_fnc_3DENCam_get3DENCameraParameters
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Saves current 3DEN camera parameters to profileNamespace.

  Parameter(s):
  0: CONTROL - Control to get parent display

  Returns:
  -
```
# ENH_fnc_3DENCam_onKillFocus
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Sets text of description textBox.

  Parameter(s):
  0: CONTROL - TextBox control

  Returns:
  -
```
# ENH_fnc_3DENCam_onSetFocus
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Removes text from description textBox control when it got focused.

  Parameter(s):
  0: CONTROL - TextBox control

  Returns:
  -
```
# ENH_fnc_3DENCam_saveList
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Updates profileNamespace variable according to listBox control.

  Parameter(s):
  0: CONTROL - ListBox control

  Returns:
  -
```
# ENH_fnc_3DENCam_set3DENCameraParameters
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Sets 3DEN camera parameters according to selected list Box entry.

  Parameter(s):
  0: CONTROL - List Box
  1: NUMBER - Selected index

  Returns:
  -
```
# ENH_fnc_3DENCam_updateList
```
  Author: R3vo

  Date: 2020-01-16

  Description:
  Updates listbox of 3DENCameraPositions UI.

  Parameter(s):
  0: DISPLAY or CONTROL - Display or control to get parent display

  Returns:
  -
```
# ENH_fnc_3DENCollapseAssetBrowser
```
  Author: R3vo

  Date: 2020-02-20

  Description:
  Called  onTerrainNew. Collapes all tree views of the asset browser

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_3denNotificationNoSound
```
  Author: Karel Moricky, modified by R3vo

  Description:
  Show notification in the Eden Editor. Doesn't play a sound

  Parameter(s):
  0: STRING - message text ot class from Cfg3DEN >> Notifications from where the text will be loaded
  1 (Optional): NUMBER - visual type
    0 - notification (green background; default)
    1 - warning (red background)
  2 (Optional): NUMBER - duration (default: 2 second + 1 seconds for each text line)
  3 (Optional): BOOL - true to animate the notification (default: true)

  Returns:
  NUMBER - selected mode
```
# ENH_fnc_3DENRadio_exportClassname
```
  Author: R3vo

  Description:
  Exports classname of selected song and copies it to the clipboard.

  Parameter(s):
  0: CONTROL - ListNBox
  1: NUMBER - Pressed key
  3: BOOLEAN - CTRL pressed

  Returns:
  -
```
# ENH_fnc_3DENRadio_handlePlaylist
```
  Author: R3vo

  Description:
  Handles the playlist of 3DENRadio GUI.

  Parameter(s):
  0: CONTROL - ListNBox
  1: NUMBER - Key

  Returns:
  -
 ```
# ENH_fnc_3DENRadio_onLoad
```
  Author: R3vo

  Description:
  Initialises the 3den Radio GUI.

  Parameter(s):
  0: DISPLAY - 3DEN Radio

  Returns:
  -
```
# ENH_fnc_3DENRadio_playNewSong
```
  Author: R3vo

  Date: 2019-05-30

  Description:
  Used by ENH_3DENRadio GUI. Selects and plays a new song from playlist.

  Parameter(s):
  0: ARRAY OR BOOLEAN - Boolean -> Random song is selected, ARRAY -> [_songName, _songClass, _songDuration]

  Returns:
  BOOLEAN: True, or false if failed
```
# ENH_fnc_3DENRadio_searchList
```
  Author: R3vo

  Description:
  Used to filter/search the song list of 3den Radio.

  Parameter(s):
  0: DISPLAY - 3DEN Radio

  Returns:
  -
```
# ENH_fnc_3DENRadio_timelineControl
```
  Author: R3vo

  Date: 2020-11-26

  Description:
  Updates the timeline control of 3DEN Radio.

  Parameter(s):
  0: DISPLAY - 3DEN Radio

  Returns:
  -
```
# ENH_fnc_3DENRadio_toggleRadio
```
  Author: R3vo

  Description:
  Enable or disables the radio and updates other controls accordingly.

  Parameter(s):
  BOOLEAN: True if called from Eden Event Handler, false if called from within GUI. Default: true

  Returns:
  -
```
# ENH_fnc_actionCreator_export
```
  Author: R3vo

  Description:
  Used by ENH_actionCreator GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_actionCreator_onLoad
```
  Author: R3vo

  Description:
  Used by ENH_actionCreator GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_airdrop_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the airdrop attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_airdrop_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the airdrop attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_all3DENSelected
```
  Author: R3vo

  Date: 2020-12-03

  Description:
  Puts all selected Eden entities into one array for easy access.

  Parameter(s):
  0: ARRAY - Array of strings. Entity types to return. For possible values see https://community.bistudio.com/wiki/get3DENSelected
    Default: ["Object", "Group", "Trigger", "Logic", "Waypoint", "Marker"]

  Returns:
  ARRAY - List of selected entities

  Example(s):
  [] call ENH_fnc_all3DENSelected; //Returns all selected entities no matter what type

```
# ENH_fnc_ambientAnimations_initInEditor
```
  Author: R3vo

  Date: 2019-08-18

  Description:
  Is called onTerrainNew Eden attribute. Used to activate ambient animation in the editor for proper visualisation.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_ambientAnimations_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the ambient animations attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_ambientAnimations_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the ambient animations attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_ambientFlyby_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the ambient flyby attribute. Call when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_ambientFlyby_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the ambient flyby attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_batchReplace
```
  Author: R3vo

  Description:
  Replaces all selected objects with the types of objects defined in the GUI "ENH_BatchReplace".

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_batchReplace_createDisplay
```
  Author: R3vo

  Date: 2019-07-30

  Description:
  Creates the ENH_BatchReplace GUI if objects are selected, if not it shows an error message.

  Parameter(s):
  0: DISPLAY - Display

  Returns:
  -
```
# ENH_fnc_briefingEditor_addTAG
```
  Author: R3vo

  Date: 2019-06-20

  Description:
  Used by ENH_BriefingEditor GUI. Triggers when "Add TAG" button is clicked.

  Parameter(s):
  0: CONTROL - Button control

  Returns:
  -
```
# ENH_fnc_briefingEditor_createTemplate
```
  Author: R3vo

  Date: 2019-06-21

  Description:
  Creates a template and adds it to the listbox.

  Parameter(s):
  0: CONTROL - Controlb button

  Returns:
  -
```
# ENH_fnc_briefingEditor_export
```
  Author: R3vo

  Description:
  Retrieves all information from the Briefing Editor and copies it to player's clipboard in an useable format.

  Parameter(s):
  0: CONTROL - Button control

  Returns:
  BOOLEAN: true
```
# ENH_fnc_briefingEditor_getTemplate
```
  Author: R3vo

  Description:
  Retrieves the template information and fills the editor with its data.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_briefingEditor_onLBSelChanged
```
  Author: R3vo

  Date: 2019-06-20

  Description:
  Used by ENH_BriefingEditor GUI. Triggers when HTML tag combo selection has changed.

  Parameter(s):
  0: CONTROL - Combo box control
  1: NUMBER - Selected index

  Returns:
  BOOLEAN: true
```
# ENH_fnc_briefingEditor_onLoad
```
  Author: R3vo

  Date: 2019-06-21

  Description:
  Initializes ENH_BriefingEditor GUI.

  Parameter(s):
  0: DISPLAY - ENH_BriefingEditor

  Returns:
  -
```
# ENH_fnc_briefingEditor_onUnload
```
  Author: R3vo

  Date: 2019-06-21

  Description:
  Closes the briefing editor and creates a history.

  Parameter(s):
  0: DISPLAy - ENH_BriefingEditor

  Returns:
  -
```
# ENH_fnc_CFGS_changeFilter
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Called when filter is changed.

  Parameter(s):
  0: CONTROL - Toolbox
  1: NUMBER - Index

  Returns:
  -
```
# ENH_fnc_CFGS_changePage
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Called when the page was changed.

  Parameter(s):
  0: CONTROL - Toolbox
  1: NUMBER - Index

  Returns:
  -
```
# ENH_fnc_CFGS_getCfgSentences
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Searches through CfgSentences and retrieves all classes.

  Parameter(s):
  0: STRING - Filter, can be ALL or anything else

  Returns:
  -
```
# ENH_fnc_CFGS_getSentenceDataFromConfig
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Returns all data relevant for a sentence.

  Parameter(s):
  0: STRING - Config path as string. Saved in tvData

  Returns:
  ARRAY: [<configLedgible>,<bikbPath>,<topic>,<sentence>,<soundPath>]
```
# ENH_fnc_CFGS_handleFavorites
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Handles favorites such as filling the list, adding or removing favorites.

  Parameter(s):
  0: STRING - Mode, can be empty for deleting or adding (automatically handles) or "fill" to fill the favorites list

  Returns:
  -
```
# ENH_fnc_CFGS_onLoad
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Init.

  Parameter(s):
  0: DISPLAY

  Returns:
  BOOLEAN: True
```
# ENH_fnc_CFGS_playOrCopy
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Used by the CfgSentences Browser GUI. Used to either play the selected sentece or copy it to clipboard

  Parameter(s):
  0: STRING - Mode, "play" to play the sentence, anything else to copy it

  Returns:
  -
```
# ENH_fnc_checkShortCutsDuplicates
```
  Author: R3vo

  Date: 2019-08-31

  Description:
  Check for duplicated shortcuts in the context menu and menu strip.

  Parameter(s):
  -

  Returns:
  ARRAY:
    0: BOOLEAN - True if no duplicates in context menu
    1: BOOLEAN - True if no duplicates in menu strip

```
# ENH_fnc_debugOptions_activeScripts
```
  Author: R3vo

  Date: 2020-11-03

  Description:
  Logs all active sqf, sqs and fms scripts to the .rpt file. Also logs all mission eventhandlers.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_debugOptions_init
```
  Author: R3vo

  Description:
  Checks Eden preferences and enables features accordingly.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_deleteCrew
```
  Author: R3vo

  Description:
  Replaces all selected Eden entities with empty ones.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_deleteEmptyLayers
```
  Author: R3vo

  Description:
  Deletes all empty layers and creates a history entry.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_dynamicSkill_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the dynamic skill attribute. Call when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  BOOLEAN: true
```
# ENH_fnc_dynamicSkill_onAttributeSave
```
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the dynamic skill attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
```
# ENH_fnc_dynamicViewDistance
```
  Author: R3vo

  Date: 2020-11-02

  Description:
  Changes view distance and object view distance according to camera hight.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_EH_onMissionLoad
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onMissionLoad. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_EH_onMissionNew
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onMissionNew. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_EH_onMissionPreview
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onMissionPreview. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_EH_onMissionPreviewEnd
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onMissionPreviewEnd. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:â‚¬
  -
```
# ENH_fnc_EH_onSelectionChange
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onSelectionChange. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_EH_onTerrainNew
```
  Author: R3vo

  Date: 2019-06-05

  Description:
  Is called by Eden event handler onTerrainNew. Content of this function may be altered by ENH_Config.hpp.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_establishingShot_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the establishingShot attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_establishingShot_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the establishingShot attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_exportAttributesToGitHub
```
  Author: R3vo

  Date: 2020-10-20

  Description:
  Exports attribute to GitHub wiki in markdown format. Copies result to clipboard.

  Parameter(s):
  0: BOOLEAN - True for entity attributes, false for mission attributes

  Returns:
  BOOLEAN: true
```
# ENH_fnc_exportContextMenuToGitHub
```
  Author: R3vo

  Date: 2020-10-15

  Description:
  Exports all ENH and ENHO context menu actions in markdown format for the Github 3den Enhanced wiki to the clipboard.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_exportFunctionsToGitHub
```
  Author: R3vo

  Date: 2020-10-15

  Description:
  Exports all ENH and ENHO functions in markdown format for the Github 3den Enhanced wiki wiki to the clipboard.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_exportGUIDefines
```
  Author: R3vo

  Date: 2020-11-24

  Description:
  Exports all commonly used GUI defines using either the class keyword or import keyword. Furthermore, the kind of classes to export can also be defined.
  The function will also include commonly used files like control styles and types and will also add links to the documentation.

  Parameter(s):
  0: STRING - Used keyword, can be "mod" for config or "scenario" for missionConfig (Default: "mission")
  1: STRING - Which classes should be exported (Default: "")
    ""        - all GUI base classes, including more exotic ones and Eden Editor ones
    "3DEN"    - Eden Editor base classes like ctrlStatic or ctrlStaticPicture
    "classic" - classic base classes like RscText or RscPicture

  Returns:
  STRING: Returns generated text on success otherwise "" and error message with expected input
```
# ENH_fnc_exportLoadout
```
  Author: R3vo

  Description:
  Retrieves loadout of unit and formats it for CfgRespawnLoadouts. Content is copied to clipboard. Meant to be used with ENH_ExportInventory GUI.

  Parameter(s):
  0: BOOLEAN - Mode (True for loadout config, false for CfgRespawnLoadout)

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_exportMenuStripToGitHub
```
  Author: R3vo

  Date: 2020-10-15

  Description:
  Exports all ENH and ENHO context menu actions in markdown format for the Github 3den Enhanced wiki to the clipboard. Supports two levels.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_exportWithLB
```
  Author: R3vo

  Description:
  Modifies an array to be outputted with linebreaks for easier legibility.
  ["test", "test", "test"]

  ["test",
  "test",
  "test"]

  Parameter(s):
  0: ARRAY - Array which should be modified
  1: BOOLEAN: (Optional, default true) - Put output into brackets

  Returns:
  STRING - Modified array as string
```
# ENH_fnc_extraction_onCheckedChanged
```
  Author: R3vo

  Date: 2019-09-13

  Description:
  Used by the ENH_Extraction GUI. Called when checkbox state is changed. Enables or disables edit boxes for callsigns.

  Parameter(s):
  0: CONTROL - Checkbox control
  1: NUMBER - Checkbox state

  Returns:
  -
```
# ENH_fnc_extraction_onLoad
```
  Author: R3vo

  Date: 2019-09-06

  Description:
  Used by the ENH_Extraction GUI. Is called when display is created.

  Parameter(s):
  0: DISPLAY - ENH_Extraction GUI

  Returns:
  -
```
# ENH_fnc_extraction_setup
```
  Author: R3vo

  Date: 2019-09-06

  Description:
  Creates all required entities within Eden for a extraction. Values are taken from ENH_Extraction GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_floatToTime
```
  Author: R3vo

  Date: 2019-09-15

  Description:
  Convert float to time format "Minutes:Seconds". Rounds initial value up to full seconds.

  Parameter(s):
  0: NUMBER: Time in seconds

  Returns:
  STRING: Time in format "Minutes:Seconds"
```
# ENH_fnc_functionsViewer_copy
```
  Author: R3vo

  Description:
  Used by the ENH_FunctionViewer GUI. Called when the Copy button is pressed.

  Parameter(s):
  0: CONTROL: Control - Button

  Returns:
  -
```
# ENH_fnc_functionsViewer_fillCtrlTV
```
  Author: R3vo

  Date: 2019-07-22

  Description:
  Used by ENH_FunctionsViewer GUI. Fill the tree view control.

  Parameter(s):
  0: CONTROL - Any control used to get the display

  Returns:
  -
```
# ENH_fnc_functionsViewer_getFunctionsData
```
  Author: R3vo

  Date: 2019-07-22

  Description:
  Used by ENH_FunctionsViewer GUI. Gets the data of all functions and returns it.

  Parameter(s):
  -

  Returns:
  ARRAY: Array containing arrays in format [_configStr, _addon, _tag, _category, _fncShort, _fncLong, _path, _preInit, _preStart, _postInit, _recompile, _logo]
```
# ENH_fnc_functionsViewer_incrementKey
```
  Author: R3vo

  Date: 2020-11-04

  Description:
  Updates Functions Viewer key controls according to found keys.

  Parameter(s):
  0: CONTROL - Button
  1: NUMBER - Increment

  Returns:
  BOOLEAN: true
```
# ENH_fnc_functionsViewer_onLoad
```
  Author: R3vo

  Description:
  Used by the ENH_FunctionViewer GUI. Called on load.

  Parameter(s):
  0: DISPLAY - Display

  Returns:
  -
```
# ENH_fnc_functionsViewer_onTreeSelChanged
```
  Author: R3vo

  Description:
  Used by the ENH_FunctionViewer GUI. Called when selection of tv tree control has changed.

  Parameter(s):
  0: CONTROL - Tree Control
  1: ARRAY - Path

  Returns:
  -
```
# ENH_fnc_functionsViewer_recompileSelected
```
  Author: R3vo

  Description:
  Used by the ENH_FunctionViewer GUI. Called when Recompile Selected button is pressed.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_functionsViewer_searchkey
```
  Author: R3vo

  Date: 2020-11-04

  Description:
  Searches code in Functions Viewer for specific key word.

  Parameter(s):
  0: CONTROL - Search

  Returns:
  BOOLEAN: true
```
# ENH_fnc_functionsViewer_togglePanel
```
  Author: R3vo

  Date: 2020-11-15

  Description:
  Toggles the side panel of the ENH_FunctionsViewer GUI.

  Parameter(s):
  0: CONTROL: Collapse Button

  Returns:
  -
```
# ENH_fnc_garrison_garrison
```
  Author: R3vo

  Date: 2019-08-03

  Description:
  Garrison one or multiple buildings in the area. Radius and coverage are taken from the custom UI ENH_Garrison.

  Parameter(s):
  CONTROL: Button control

  Returns:
  -
```
# ENH_fnc_garrison_onLoad
```
  Author: R3vo

  Date: 2019-08-03

  Description:
  Called when ENH_Garrison GUI is created. Used to set default values.

  Parameter(s):
  0: DISPLAY - Display

  Returns:
  -
```
# ENH_fnc_generateSteamMissionDescription
```
  Author: R3vo

  Description:
  Automatically creates a mission description for Steam.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_getAllItems
```
  Author: R3vo

  Date: 2021-01-24

  Description:
  Gets all items available for unit and vehicle loadouts and saves them int he uiNamespace avariables ENH_IM_allItems. See _items array in the for the format.
  Furthermore, it stores all addons in the uiNamespace variable ENH_IM_allAddons.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_groupMarker_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the group marker attribute. Call when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_groupMarker_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the group marker attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_hasStorage
```
  Author: R3vo

  Date: 2020-09-07

  Description:
  Checks if given object has an inventory (ammobox, vehicle).

  Parameter(s):
  0: OBJECT - Object

  Returns:
  BOOLEAN: true if it has storage, false if not
```
# ENH_fnc_holdAction_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the hold action attribute. Call when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_holdAction_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the hold action attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_IM_addItem
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Adds an item to the inventory list.

  Parameter(s):
  0: NUMBER - Amount of items to be added

  Returns:
  -
```
# ENH_fnc_IM_applyAttribute
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Takes items from inventory list and applies the attribute. Can also only return the attribute value.

  Parameter(s):
  0: BOOLEAN - True to not set the attribute and only return the attribute value. Default: false

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_applyTemplate
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Applies the selected template.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_clearInventory
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Clear the inventory list.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_IM_createTemplate
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Creates a template.

  Parameter(s):
  0: CONTROL - Control Button

  Returns:
  -
```
# ENH_fnc_IM_deleteTemplate
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Deletes the selected template.

  Parameter(s):
  0: CONTROL - Control Button

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_filterList
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Filters the item list.

  Parameter(s):
  0: CONTROL - Control Toolbox
  1: NUMBER - Selected Index

  Returns:
  -
```
# ENH_fnc_IM_lbAdd
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Adds an item to a listbox. Can be used for any listbox.

  Parameter(s):
  0: CONTROL - Control Listbox
  1: STRING - Item Text
  2: STRING - Item Data
  3: STRING - Left Picture
  4: STRING - Right Picture
  5: STRING - Tooltip

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_lnbAdd
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Adds an item to a listNbox.

  Parameter(s):
  0: CONTROL - Control ListNbox
  1: STRING - Item Data
  2: STRING - Item Text
  3: STRING - Image of the first column
  4: STRING - Image of the forth column
  5: NUMBER - Value set in the second column (Text of second column will be that value)
  6: STRING - Tooltip

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_loadAttributeValue
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Used to fill the inventory listbox with set attribute value.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_IM_onModFilterChanged
```
  Author: R3vo

  Date: 2020-11-10

  Description:
  Handles the mod filter in the IM search.

  Parameter(s):
  0: CONTROL - Combo
  1: NUMBER - Selected index

  Returns:
  -
```
# ENH_fnc_IM_open
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Initialises the GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_IM_removeItem
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Used to remove items from inventory listbox.

  Parameter(s):
  0: CONTROL - Control Button
  1: NUMBER - The amount that should be removed

  Returns:
  BOOLEAN: true/false
```
# ENH_fnc_IM_resetSearch
```
  Author: R3vo

  Date: 2020-11-10

  Description:
  Used to reset search in the ENH_IM GUI.

  Parameter(s):
  0: CONTROL - Search Button

  Returns:
  -
```
# ENH_fnc_IM_resetStorage
```
  Author: R3vo

  Date: 2020-09-09

  Description:
  Used by the ENH_Inventory Manager GUI. Gets default storage from vehicle's config and adds it to the GUI.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_search
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Used to search the item listbox.

  Parameter(s):
  0: CONTROL - Control Edit

  Returns:
  -
```
# ENH_fnc_IM_showTemplates
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Shows all templates and handles the visual appearance of the GUI.

  Parameter(s):
  0: CONTROL - Control Button

  Returns:
  -
```
# ENH_fnc_IM_toggleVirtual
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Used to search the item listbox.

  Parameter(s):
  0: CONTROL - Some control within the GUI
  1: BOOLEAN - True to set to virtual

  Returns:
  BOOLEAN: true
```
# ENH_fnc_IM_updateTemplateList
```
  Author: R3vo

  Date: 2020-06-14

  Description:
  Used by the ENH_InventoryManager GUI. Used to update the template list, once a new template is created.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_introText_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the intro text attribute. Call when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_introText_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the intro text attribute. Call when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_loadoutTool
```
  Author: R3vo

  Description:
  Copies loadout from selected units and applies it to all selected ones (Tools can be selected in the menu strip).

  Parameter(s):
  STRING - _this - "copy", "apply"

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_locationList
```
  Author: R3vo

  Description:
  Adds more entries to the location list in Eden editor.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_log
```
  Author: R3vo

  Date: 2020-12-03

  Description:
  Logs data to clipboard.

  Parameter(s):
  0: STRING - Action to be taken. Can be:
    "IDS":        Logs Eden Editor IDs of selected objects to clipboard
    "CLASSES":    Logs classes of selected objects to clipboard
    "FACTIONS":   Logs factions of selected objects to clipboard
    "GRIDPOS":    Logs grid positions of selected objects to clipboard
    "2D":         Logs positions in 2D format of selected objects to clipboard
    "3D":         Logs positions in 3D format of selected objects to clipboard
    "VARNAMES":   Logs variable neames of selected objects to clipboard
    "OBJECTINFO": Collects various information about selected objects and opens Display3DENCopy

  Returns:
  BOOLEAN: true or false
```
# ENH_fnc_mapIndicators_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the map indicators attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Array with booleans, attribute value

  Returns:
  -
```
# ENH_fnc_mapIndicators_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the mapindicators attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Array with booleans, attribute value
```
# ENH_fnc_measureDistance
```
  Author: R3vo

  Description:
  Measures the distance between two positions.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_menuStrip_removeItems
```
  Author: R3vo

  Date: 2020-07-03

  Description:
  Loops through all menu strip entries and checks if they are blacklisted. If true it removes the entry. It is executed everytime the editor is started.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_menuStripBlacklist_onAttributeLoad
```
  Author: R3vo

  Date: 2020-12-25

  Description:
  Used by the Menu Strip Blacklist Eden Editor attribute. Can be used to blacklist entries which are then removed when the
  editor is opened.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  -
```
# ENH_fnc_missionEndingCasualties_initDebriefingCombo
```
  Author: R3vo

  Date: 2020-03-21

  Description:
  Fills given combo box with all debriefings from CfgDebriefing both from missionConfigFile and configFile.

  Parameter(s):
  0: CONTROL - Control comboBox
  1: STRING - Debriefing config name

  Returns:
  -
```
# ENH_fnc_missionEndingCasualties_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the mission ending attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Array with booleans, attribute value

  Returns:
  -
```
# ENH_fnc_missionEndingCasualties_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the mission ending casualties attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_moduleInformation_onLoad
```
  Author: R3vo

  Description:
  Used by the ENH_ModuleInformation GUI. Called onLoad.

  Parameter(s):
  0: DISPLAY - Module Information GUI

  Returns:
  BOOLEAN: True on success, false when failed
```
# ENH_fnc_nameObjects_name
```
  Author: R3vo

  Description:
  Names all selected entities. Name is taken from the ENH_nameObjects dialog.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_nameObjects_onLoad
```
  Author: R3vo

  Date: 2020-11-10

  Description:
  Is called when ENH_NameObjects GUI is loaded.

  Parameter(s):
  0: DISPLAY

  Returns:
  -
```
# ENH_fnc_placementTools_centralAngle
```
  Author: R3vo

  Description:
  Changes the central angle. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_createDisplay
```
  Author: R3vo

  Date: 2019-06-11

  Description:
  Checks if ENH_PlacementTools GUI should be opened and if yes, creates the display.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_placementTools_fillArea
```
  Author: R3vo

  Description:
  Places selected eden entities randomly in an area. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_grid
```
  Author: R3vo

  Description:
  Places objects in pattern defined by number of columns and spacing (x, y) in meters. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_initialAngle
```
  Author: R3vo

  Description:
  Changes the rotation. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_onLoad
```
  Author: R3vo

  Description:
  Initializes the ENH_Pattern GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_onToolBoxSelChanged
```
  Author: R3vo

  Date: 2019-07-29

  Description:
  Sets the increment size. Used in the ENH_PatternTools GUI. Called when toolbox selection was changed.

  Parameter(s):
  0: CONTROL - Control tool box

  Returns:
  -
```
# ENH_fnc_placementTools_onUnload
```
  Author: R3vo

  Description:
  Called when ENH_PlacementTools GUI is closed. Used for clean up.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_placementTools_radius
```
  Author: R3vo

  Description:
  Changes the radius. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_placementTools_spacing
```
  Author: R3vo

  Description:
  Changes the spacing. Used in the ENH_PatternTools GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_productInfo
```
  Author: R3vo

  Date: 2019-08-20

  Description:
  Retrieves data of currently used Arma 3 version and formats this information so it can directly be used in bug reports or similar.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_removeGear
```
  Author: R3vo

  Description:
  Removes item from player depending on mode parameter.

  Parameter(s):
  NUMBER: Mode, can be
  0 - goggles
  1 - headgear
  2 - NVG
  3 - vest
  4 - weapons
  5 - backpack
  6 - uniform
  7 - remove everything

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_scenarioAttributesManager_applyAttribute
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI.
  Applies attribute selected in tree view controls via button.

  Parameter(s):
  0: CONTROL - Button

  Returns:
  true
```
# ENH_fnc_scenarioAttributesManager_applyTemplate
```
  Author: R3vo

  Date: 2019-05-25

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager GUI.
  Applies selected template to current mission.

  Parameter(s):
  0: CONTROL - Control button

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_scenarioAttributesManager_createTemplate
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI.
  Used to set the title and description of the template.

  Parameter(s):
  0: CONTROL - Control button

  Returns:
  -
```
# ENH_fnc_scenarioAttributesManager_deleteTemplate
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI.
  Removes currently selected item from template listbox.

  Parameter(s):
  0: CONTROL - Control button

  Returns:
  -
```
# ENH_fnc_scenarioAttributesManager_exportToClipboard
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI. Exports attributes from selected template.

  Parameter(s):
  0: CONTROL - Control button

  Returns:
  ARRAY: Array with attribute values, if not templates was selected it returns an empty array
```
# ENH_fnc_scenarioAttributesManager_getScenarioAttributes
```
  Author: R3vo

  Date: 2019-05-27

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager GUI.
  Returns all Scenario Attributes.

  Parameter(s):
  -

  Returns:
  ARRAY: Array in format [["section", "attributeName", attributeValue]]
```
# ENH_fnc_scenarioAttributesManager_loadTemplate
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI.
  Loads the data from currently selected item from template listbox and adds it to the tree view.

  Parameter(s):
  0: CONTROL - Control listbox
  1: NUMBER - Index of selected item

  Returns:
  -
```
# ENH_fnc_scenarioAttributesManager_onLoad
```
  Author: R3vo

  Date: 2019-05-25

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager GUI.
  Fills listbox with templates stored in profilenamespace when UI is loaded.

  Parameter(s):
  0: DISPLAY - Display

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_scenarioAttributesManager_onUnload
```
  Author: R3vo

  Date: 2019-05-24

  Description:
  Used by the ENH_ENH_ScenarioAttributesManager GUI.
  Saves all templates to profilenamespace when GUI is closed.

  Parameter(s):
  0: DISPLAY - Display

  Returns:
  -
```
# ENH_fnc_sessionTimer
```
  Author: R3vo

  Date: 2019-08-20

  Description:
  Initialises the 3den Enhanced session timer. Needs to be spawned!

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_setOrientation
```
  Author: R3vo, improved by dixon13

  Description:
  Sets the orientation of all selected objects.

  Parameter(s):
  NUMBER: -1: random
          -2: reverse
         >-1: Direction in degrees

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_SPR_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the SPR attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: ARRAY - Attribute value

  Returns:
  -
```
# ENH_fnc_SPR_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the SPR attribute. Called when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  ARRAY: Attribute value
```
# ENH_fnc_statusbar_entityCounter
```
  Author: R3vo

  Description:
  Counts all selected 3DEN entities and updates statusbar accordingly. Called when Eden selection is changed or when editor preferences are set.

  Parameter(s):
  0: STRING - Mode, can be INIT to show/hide controls or RUN to simply update the controls. Default: RUN

  Returns:
  -
```
# ENH_fnc_switchTime
```
  Author: R3vo

  Description:
  Switches time quickly to 12 o'clock and sets fog, overcast and rain to 0 for easier editing. Calling the function again, will reset the time to the original one.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_textureFinder_exportTexturePath
```
  Author: R3vo

  Description:
  Used by the ENH_TexturFinder GUI. Exports path of selected lb entry by pressing CTRL + C.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_textureFinder_fillList
```
  Author: R3vo

  Description:
  Used by the ENH_TexturFinder GUI. Fills the GUI with all found textures. Spawned onLoad of the GUI.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_textureFinder_findTextures
```
  Author: R3vo

  Description:
  Used by the ENH_TexturFinder GUI. Searches the config file for useable textures.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_textureFinder_progressText
```
  Author: R3vo

  Description:
  Used by the ENH_TexturFinder GUI. Updates the progressbar at anytime.

  Parameter(s):
  -

  Returns:
  -
```
# ENH_fnc_timeMultiplier_onAttributeLoad
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the time multiplier attribute. Called when attribute is loaded.

  Parameter(s):
  0: CONTROL - Controls group
  1: NUMBER - Attribute value

  Returns:
  -
```
# ENH_fnc_timeMultiplier_onAttributeSave
```
  Author: R3vo

  Date: 2019-07-15

  Description:
  Used by the time multiplier attribute. Call when attribute is saved.

  Parameter(s):
  0: CONTROL - Controls group

  Returns:
  NUMBER: Attribute value
```
# ENH_fnc_toggleAIFeatures
```
  Author: R3vo

  Date: 2020-02-03

  Description:
  Toggles all disable AI attribute on/off.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_toggleAttribute
```
  Author: R3vo

  Description:
  Toggles given attribute of selected entities of given types. Only attribute which use boolean values can be toggled.

  Parameter(s):
  0: ARRAY - Array of types to select. See ENH_fnc_all3DENSelected for values
  1: STRING - Attribute name

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_toggleDrawBuildingPositions
```
  Author: R3vo

  Date: 2019-08-30

  Description:
  Draws all building positions on the map. Function always covers the whole map. If drawing has already already been enabled, calling it again will destroy the icons.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_toggleDrawDLCIcons
```
  Author: R3vo

  Date: 2019-08-30

  Description:
  Draws the mod icon next to the Eden entity.
  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_toggleGrass
```
  Author: R3vo

  Description:
  A function to quickly disable grass while editing.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_toggleMapIDs
```
  Author: R3vo

  Date: 2019-08-20

  Description:
  Opens the map and toggles the map IDs on/off.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
```
# ENH_fnc_twoDigitsStr
```
  Author: R3vo

  Date: 2020-07-18

  Description:
  Converts a single digit number into a two digit string. Used for time display for example.

  Parameter(s):
  0: NUMBER - Number to be converted

  Returns:
  STRING: Either the number just as string, or the number as string with an added 0 in front of it.
```
# ENH_fnc_variableViewer_delete
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Deletes an entry from listNBox.

  Parameter(s):
  0: CONTROL - Button control

  Returns:
  BOOLEAN: true / false
```
# ENH_fnc_variableViewer_fillLNB
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Called when listNbox selection changed.

  Parameter(s):
  0: DISPLAY - ENH_VariableViewer GUI. Used to fill the listNBox with data.

  Returns:
  -
```
# ENH_fnc_variableViewer_getNamespace
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Used to get selected namespace from uiNamespace.

  Parameter(s):
  -

  Returns:
  NAMESPACE
```
# ENH_fnc_variableViewer_hideFunctions
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Called when checkbox state changed.

  Parameter(s):
  0: CONTROL - Checkbox control
  1: NUMBER - State

  Returns:
  -
```
# ENH_fnc_variableViewer_messageConfirm
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Shows a message which the user needs to confirm or deny.

  Parameter(s):
  0: DISPLAY - ENH_VariableViewer GUI

  Returns:
  BOOLEAN: true
```
# ENH_fnc_variableViewer_onFilterChanged
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Called when a different namespace was selected.

  Parameter(s):
  0: CONTROL - ComboBox control
  1: NUMBER - Selected index

  Returns:
  -
```
# ENH_fnc_variableViewer_onLNBSelChanged
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Called when listNbox selection changed.

  Parameter(s):
  0: CONTROL - ListNBox control
  1: NUMBER - Selected index

  Returns:
  -
```
# ENH_fnc_variableViewer_onLoad
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Called on load.

  Parameter(s):
  0: Display - ENH_VariableViewer GUI

  Returns:
  -
```
# ENH_fnc_variableViewer_onSearch
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Used to search the listNBox.

  Parameter(s):
  0: CONTROL - Button control

  Returns:
  -
```
# ENH_fnc_variableViewer_setOrCreate
```
  Author: R3vo

  Date: 2020-02-11

  Description:
  Used by the ENH_VariableViewer GUI. Used to set or create variables in the selected namespace.

  Parameter(s):
  0: CONTROL - Button control

  Returns:
  -
```