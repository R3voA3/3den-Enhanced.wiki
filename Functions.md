
ENH_fnc_3DENRadio_onLoad
```/*
	Author: Revo

	Description:
	Initialises the 3den Radio GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_onUnload
```/*
	Author: Revo

	Description:
	Saves the playlist, settings and closes the radio menu.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_exportClassname
```/*
	Author: Revo

	Description:
	Exports classname of selected song and copies it to the clipboard.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_playMusic
```/*
	Author: Revo

	Description:
	Plays the selected song from one of the listboxes and updates the current song control.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_toggleRadio
```/*
	Author: Revo

	Description:
	Enable or disables the radio and updates other controls accordingly.

	Parameter(s):
	STRING: _input - "BUTTON", "ONLOAD"

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_handlePlaylist
```/* 
	Author: Revo

	Description:
	Handles the playlist of 3DENRadio GUI.

	Parameter(s):
	0: STRING - Action to be taken, can be:
		"EXPORT"
		"IMPORT"
		"UPDATE"
		"SAVE"
		"ADDSONG"
		"REMOVESONG"
		"CLEAR"
	1: NUMBER - (Optional, default -1) - Key code used by some functionalities

	Returns:
	BOOLEAN: true
 */```
ENH_fnc_3DENRadio_sortBy
```/*
	Author: Revo

	Description:
	Sorts the song list listbox according to input.

	Parameter(s):
	STRING: _sortBy - "TITLE","DURATION","THEME"

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_searchList
```/*
	Author: Revo

	Description:
	Used to filter/search the song list of 3den Radio.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_3DENRadio_selectNewSong
```/*
   Author: R3vo

   Date: 2019-05-30

   Description:
   Used by ENH_3DENRadio GUI. Selects and plays a new song from playlist.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_garrison_onLoad
```/*
   Author: R3vo

   Date: 2019-08-03

   Description:
   Called when ENH_Garrison GUI is created. Used to set default values.

   Parameter(s):
   0: DISPLAY - Display

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_garrison_garrison
```/*
   Author: R3vo

   Date: 2019-08-03

   Description:
   Garrison one or multiple buildings in the area. Radius and coverage are taken from the custom UI ENH_Garrison.

   Parameter(s):
   CONTROL: Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_extraction_onLoad
```/*
   Author: R3vo

   Date: 2019-09-06

   Description:
   Used by the ENH_Extraction GUI. Is called when display is created.

   Parameter(s):
   0: DISPLAY - ENH_Extraction GUI

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_extraction_onCheckedChanged
```/*
   Author: R3vo

   Date: 2019-09-13

   Description:
   Used by the ENH_Extraction GUI. Called when checkbox state is changed. Enables or disables edit boxes for callsigns.

   Parameter(s):
   0: CONTROL - Checkbox control
   1: NUMBER - Checkbox state

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_extraction_setup
```/*
   Author: R3vo

   Date: 2019-09-06

   Description:
   Creates all required entities within Eden for a extraction. Values are taken from ENH_Extraction GUI.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_textureFinder_updateProgressbar
```/*
	Author: Revo

	Description:
	Used by the ENH_TexturFinder GUI. Updates the progressbar at anytime.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_textureFinder_findTextures
```/*
	Author: Revo

	Description:
	Used by the ENH_TexturFinder GUI. Searches the config file for useable textures.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_textureFinder_exportTexturePath
```/*
	Author: Revo

	Description:
	Used by the ENH_TexturFinder GUI. Exports path of selected lb entry by pressing CTRL + C.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_textureFinder_fillTextureLB
```/*
	Author: Revo

	Description:
	Used by the ENH_TexturFinder GUI. Fills the GUI with all found textures.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_textureFinder_search
```/*
   Author: R3vo

   Date: 2020-01-21

   Description:
   Used to search listBox of Texture Viewer.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_textureFinder_showTexture
```/*
   Author: R3vo

   Date: 2020-01-24

   Description:
   Shows selected texture.

   Parameter(s):
   0: CONTROL - ListBox
   1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_batchReplace_createDisplay
```/*
   Author: R3vo

   Date: 2019-07-30

   Description:
   Creates the ENH_BatchReplace GUI if objects are selected, if not it shows an error message.

   Parameter(s):
   0: DISPLAY - Display

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_batchReplace
```/*
	Author: Revo

	Description:
	Replaces all selected objects with the types of objects defined in the GUI "ENH_BatchReplace".

	Parameter(s):
	-

	Returns:
	BOOLEAN:  true / false
*/```
ENH_fnc_functionsViewer_onLoad
```/*
   Author: Revo

   Description:
   Used by the ENH_FunctionViewer GUI. Called on load.

   Parameter(s):
   0: DISPLAY - Display

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_functionsViewer_onTreeSelChanged
```/*
   Author: Revo

   Description:
   Used by the ENH_FunctionViewer GUI. Called when selection of tv tree control has changed.

   Parameter(s):
   0: CONTROL - Tree Control
   1: ARRAY - Path

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_functionsViewer_recompileSelected
```/*
   Author: Revo

   Description:
   Used by the ENH_FunctionViewer GUI. Called when Recompile Selected button is pressed.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_functionsViewer_copy
```/*
   Author: Revo

   Description:
   Used by the ENH_FunctionViewer GUI. Called when the Copy button is pressed.

   Parameter(s):
   0: CONTROL: Control - Button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_functionsViewer_getFunctionsData
```/*
   Author: R3vo

   Date: 2019-07-22

   Description:
   Used by ENH_FunctionsViewer GUI. Gets the data of all functions and returns it.

   Parameter(s):
   -

   Returns:
   ARRAY: Array containing arrays in format [_configStr,_addon,_tag,_category,_fncShort,_fncLong,_path,_preInit,_preStart,_postInit,_recompile,_logo]
*/```
ENH_fnc_functionsViewer_fillCtrlTV
```/*
   Author: R3vo

   Date: 2019-07-22

   Description:
   Used by ENH_FunctionsViewer GUI. Fill the tree view control.

   Parameter(s):
   0: NUMBER - Can be 0 - Full list with addons and categories
					  1 - Only categories
					  2 - Only functions, search control disabled
   1: NUMBER - Can be 0 - configFile
					  1 - missionConfigFile
					  2 - campaignConfigFile
   2: CONTROL - Tree view control
   3: CONTROL - Edit control (search)
   4: ARRAY - Functions data from ENH_fnc_functionsViewer_returnFunctionsData

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_functionsViewer_incrementKey
``````
ENH_fnc_functionsViewer_searchkey
``````
ENH_fnc_actionCreator_onLoad
```/*
	Author: Revo

	Description:
	Used by ENH_actionCreator GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_actionCreator_export
```/*
	Author: Revo

	Description:
	Used by ENH_actionCreator GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_briefingEditor_onLoad
```/*
   Author: R3vo

   Date: 2019-06-21

   Description:
   Initializes ENH_BriefingEditor GUI.

   Parameter(s):
   0: DISPLAY - ENH_BriefingEditor

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_briefingEditor_onUnload
```/*
   Author: R3vo

   Date: 2019-06-21

   Description:
   Closes the briefing editor and creates a history.

   Parameter(s):
   0: DISPLAy - ENH_BriefingEditor

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_briefingEditor_export
```/*
   Author: Revo

   Description:
   Retrieves all information from the Briefing Editor and copies it to player's clipboard in an useable format.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_briefingEditor_createTemplate
```/*
   Author: R3vo

   Date: 2019-06-21

   Description:
   Creates a template and adds it to the listbox.

   Parameter(s):
   0: CONTROL - Controlb button

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_briefingEditor_getTemplate
```/*  Author: Revo

   Description:
   Retrieves the template information and fills the editor with its data.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_briefingEditor_onLBSelChanged
```/*
   Author: R3vo

   Date: 2019-06-20

   Description:
   Used by ENH_BriefingEditor GUI. Triggers when HTML tag combo selection has changed.

   Parameter(s):
   0: CONTROL - Combo box control
   1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_briefingEditor_addTAG
```/*
   Author: R3vo

   Date: 2019-06-20

   Description:
   Used by ENH_BriefingEditor GUI. Triggers when "Add TAG" button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_placementTools_onLoad
```/*
   Author: Revo

   Description:
   Initializes the ENH_Pattern GUI.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_placementTools_onUnload
```/*
   Author: Revo

   Description:
   Called when ENH_PlacementTools GUI is closed. Used for clean up.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_placementTools_createDisplay
```/*
   Author: R3vo

   Date: 2019-06-11

   Description:
   Checks if ENH_PlacementTools GUI should be opened and if yes, creates the display.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_placementTools_centralAngle
```/*
	Author: Revo

	Description:
	Changes the central angle. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_placementTools_fillArea
```/*
	Author: Revo

	Description:
	Places selected eden entities randomly in an area. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_placementTools_grid
```/*
	Author: Revo

	Description:
	Places objects in pattern defined by number of columns and spacing (x,y) in meters. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_placementTools_radius
```/*
	Author: Revo

	Description:
	Changes the radius. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_placementTools_initialAngle
```/*
	Author: Revo

	Description:
	Changes the rotation. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_placementTools_spacing
```/*
	Author: Revo

	Description:
	Changes the spacing. Used in the ENH_PatternTools GUI.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_placementTools_onToolBoxSelChanged
```/*
   Author: R3vo

   Date: 2019-07-29

   Description:
   Sets the increment size. Used in the ENH_PatternTools GUI. Called when toolbox selection was changed.

   Parameter(s):
   0: CONTROL - Control tool box

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_scenarioAttributesManager_onLoad
```/*
   Author: R3vo

   Date: 2019-05-25

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager GUI.
   Fills listbox with templates stored in profilenamespace when UI is loaded.

   Parameter(s):
   0: DISPLAY - Display

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_scenarioAttributesManager_onUnload
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager GUI. 
   Saves all templates to profilenamespace when GUI is closed.
   
   Parameter(s):
   0: DISPLAY - Display
   
   Returns:
   BOOLEAN: true
*/```
ENH_fnc_scenarioAttributesManager_loadTemplate
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI. 
   Loads the data from currently selected item from template listbox and adds it to the tree view.
   
   Parameter(s):
   0: CONTROL - Control listbox
   1: NUMBER - Index of selected item

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_scenarioAttributesManager_deleteTemplate
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI. 
   Removes currently selected item from template listbox.
   
   Parameter(s):
   0: CONTROL - Control button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_scenarioAttributesManager_applyTemplate
```/*
   Author: R3vo

   Date: 2019-05-25

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager GUI.
   Applies selected template to current mission.

   Parameter(s):
   0: CONTROL - Control button

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_scenarioAttributesManager_createTemplate
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI. 
   Used to set the title and description of the template.

   Parameter(s):
   0: CONTROL - Control button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_scenarioAttributesManager_applyAttribute
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI.
   Applies attribute selected in tree view controls via button.

   Parameter(s):
   0: CONTROL - Button

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_scenarioAttributesManager_getScenarioAttributes
```/*
   Author: R3vo

   Date: 2019-05-27

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager GUI.
   Returns all Scenario Attributes.

   Parameter(s):
   -

   Returns:
   ARRAY: Array in format [["section","attributeName",attributeValue]]
*/```
ENH_fnc_scenarioAttributesManager_exportToClipboard
```/*
   Author: R3vo

   Date: 2019-05-24

   Description:
   Used by the ENH_ENH_ScenarioAttributesManager_TemplateData GUI. Exports attributes from selected template.

   Parameter(s):
   0: CONTROL - Control button

   Returns:
   ARRAY: Array with attribute values, if not templates was selected it returns an empty array
*/```
ENH_fnc_nameObjects_onLoad
``````
ENH_fnc_nameObjects_name
```/*
   Author: Revo

   Description:
   Names all selected entities. Name is taken from the ENH_nameObjects dialog.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_credits_onLoad
```/*
	Author: Revo

	Description:
	Used by ENH_Credits. Called onLoad event.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_moduleInformation_onLoad
```/*
   Author: Revo

   Description:
   Used by the ENH_ModuleInformation GUI. Called onLoad.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_updateList
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Updates listbox of 3DENCameraPositions UI.

   Parameter(s):
   0: DISPLAY or CONTROL - Display or control to get parent display

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_deleteEntry
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Removes an entry from listBox. Saves list to profileNamespace.

   Parameter(s):
   0: STRING - Action to be taken

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_get3DENCameraParameters
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Saves current 3DEN camera parameters to profileNamespace.

   Parameter(s):
   0: CONTROL - Control to get parent display

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_set3DENCameraParameters
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Sets 3DEN camera parameters according to selected list Box entry.

   Parameter(s):
   0: CONTROL - List Box
   1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_onKillFocus
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Sets text of description textBox.

   Parameter(s):
   0: CONTROL - TextBox control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_onSetFocus
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Removes text from description textBox control when it got focused.

   Parameter(s):
   0: CONTROL - TextBox control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCam_saveList
```/*
   Author: R3vo

   Date: 2020-01-16

   Description:
   Updates profileNamespace variable according to listBox control.

   Parameter(s):
   0: CONTROL - ListBox control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_onLoad
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Called on load.

   Parameter(s):
   0: Display - ENH_VariableViewer GUI

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_fillLNB
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Called when listNbox selection changed.

   Parameter(s):
   0: DISPLAY - ENH_VariableViewer GUI. Used to fill the listNBox with data.

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_hideFunctions
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Called when checkbox state changed.

   Parameter(s):
   0: CONTROL - Checkbox control
   1: NUMBER - State

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_messageConfirm
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Shows a message which the user needs to confirm or deny.

   Parameter(s):
   0: DISPLAY - ENH_VariableViewer GUI

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_onFilterChanged
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Called when a different namespace was selected.

   Parameter(s):
   0: CONTROL - ComboBox control
   1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_onLNBSelChanged
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Called when listNbox selection changed.

   Parameter(s):
   0: CONTROL - ListNBox control
   1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_onSearch
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Used to search the listNBox.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_setOrCreate
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Used to set or create variables in the selected namespace.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_variableViewer_delete
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Deletes an entry from listNBox.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_variableViewer_getNamespace
```/*
   Author: R3vo

   Date: 2020-02-11

   Description:
   Used by the ENH_VariableViewer GUI. Used to get selected namespace from uiNamespace.

   Parameter(s):
   -

   Returns:
   NAMESPACE
*/```
ENH_fnc_IM_open
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Initialises the GUI.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_IM_addItem
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Adds an item to the inventory list.

   Parameter(s):
   0: NUMBER - Amount of items to be added

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_applyAttribute
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Takes items from inventory list and applies the attribute. Can also only return the attribute value.

   Parameter(s):
   0: BOOLEAN - True to not set the attribute and only return the attribute value. Default: false

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_applyTemplate
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Applies the selected template.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_clearInventory
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Clear the inventory list.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_createTemplate
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Create a template.

   Parameter(s):
   0: CONTROL - Control Button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_deleteTemplate
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Deletes the selected template.

   Parameter(s):
   0: CONTROL - Control Button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_filterList
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Filters the item list.

   Parameter(s):
   0: CONTROL - Control Toolbox
   1: NUMBER - Selected Index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_lbAdd
```/*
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
*/```
ENH_fnc_IM_lnbAddItem
```/*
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
*/```
ENH_fnc_IM_loadAttributeValue
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to fill the inventory listbox with set attribute value.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_previewItem
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to preview the selectd item.

   Parameter(s):
   0: CONTROL - Control Listbox
   1: NUMBER - Selected Row

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_removeItem
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to remove items from inventory listbox.

   Parameter(s):
   0: CONTROL - Control Button
   1: NUMBER - The amount that should be removed

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_search
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to search the item listbox.

   Parameter(s):
   0: CONTROL - Control Edit

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_showTemplates
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Shows all templates and handles the visual appearance of the GUI.

   Parameter(s):
   0: CONTROL - Control Button

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_toggleVirtual
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to search the item listbox.

   Parameter(s):
   0: CONTROL - Some control within the GUI
   1: BOOLEAN - True to set to virtual

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_updateTemplateList
```/*
   Author: R3vo

   Date: 2020-06-14

   Description:
   Used by the ENH_InventoryManager GUI. Used to update the template list, once a new template is created.

   Parameter(s):
   -
   
   Returns:
   BOOLEAN: true
*/```
ENH_fnc_IM_onModFilterChanged
``````
ENH_fnc_IM_resetSearch
``````
ENH_fnc_IM_resetStorage
```/*
   Author: R3vo

   Date: 2020-09-09

   Description:
   Used by the ENH_Inventory Manager GUI. Gets default storage from vehicle's config and adds it to the GUI.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_CFGS_onLoad
``````
ENH_fnc_CFGS_changePage
``````
ENH_fnc_CFGS_changeFilter
``````
ENH_fnc_CFGS_getCfgSentences
``````
ENH_fnc_CFGS_getSentenceDataFromConfig
``````
ENH_fnc_CFGS_handleFavorites
``````
ENH_fnc_CFGS_playOrCopy
``````
ENH_fnc_twoDigitsStr
```/*
   Author: R3vo

   Date: 2020-07-18

   Description:
   Converts a single digit number into a two digit string. Used for time display for example.

   Parameter(s):
   0: NUMBER - Number to be converted

   Returns:
   STRING: Either the number just as string, or the number as string with an added 0 in front of it.
*/```
ENH_fnc_loadoutTool
```/*
   Author: Revo

   Description:
   Copies loadout from selected units and applies it to all selected ones (Tools can be selected in the menu strip).

   Parameter(s):
   STRING - _this - "copy", "apply"

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_exportLoadout
```/*
	Author: Revo

	Description:
	Retrieves loadout of unit and formats it for CfgRespawnLoadouts. Content is copied to clipboard. Meant to be used with ENH_ExportInventory GUI.

	Parameter(s):
	0: BOOLEAN - Mode (True for loadout config, false for CfgRespawnLoadout)

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_measureDistance
```/*
   Author: Revo

   Description:
   Measures the distance between two positions.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_switchTime
```/*
	Author: Revo

	Description:
	Switches time quickly to 12 o'clock and sets fog, overcast and rain to 0 for easier editing. Calling the function again, will reset the time to the original one.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_toggleGrass
```/*
	Author: Revo

	Description:
	A function to quickly disable grass while editing.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_deleteCrew
```/*
	Author: Revo

	Description:
	Replaces all selected Eden entities with empty ones.

	Parameter(s):
	-

	Returns:
	BOOLEAN: true
*/```
ENH_fnc_deleteEmptyLayers
```/*
   Author: Revo

   Description:
   Deletes all empty layers and creates a history entry.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_removeGear
```/*
	Author: Revo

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
*/```
ENH_fnc_setOrientation
```/*
	Author: Revo, improved by dixon13

	Description:
	Sets the orientation of all selected objects.

	Parameter(s):
	NUMBER: -1: random
			-2: reverse
			>-1: Direction in degrees

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_all3DENSelected
```/*
   Author: Revo

   Description:
   Puts all selected Eden entities into one array for easy access.

   Parameter(s):
   0: ARRAY - Array of strings. Entities types to return. For possible values see https://community.bistudio.com/wiki/get3DENSelected
   Default [""]

   Returns:
   ARRAY - List of selected entities
*/```
ENH_fnc_statusbar_entityCounter
```/*
   Author: Revo

   Description:
   Counts all selected 3DEN entities and updates statusbar accordingly. Called when Eden selection is changed or when editor preferences are set.

   Parameter(s):
   0: STRING - Mode, can be INIT to show/hide controls or RUN to simply update the controls. Default: RUN

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_exportWithLB
```/*
   Author: Revo

   Description:
   Modifies an array to be outputted with linebreaks for easier legibility.
   ["test","test","test"]

   ["test",
   "test",
   "test"]

   Parameter(s):
   0: ARRAY - Array which should be modified
   1: BOOLEAN: (Optional, default true) - Put output into brackets

   Returns:
   STRING - Modified array as string
*/```
ENH_fnc_generateSteamMissionDescription
```/*
  Author: Revo

  Description:
  Automatically creates a mission description for Steam.

  Parameter(s):
  -

  Returns:
  BOOLEAN: true
*/```
ENH_fnc_3denNotificationNoSound
```/*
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
*/```
ENH_fnc_locationList
```/*
   Author: Revo

   Description:
   Adds more entries to the location list in Eden editor.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_initAmbientAnimationsInEditor
```/*
   Author: R3vo

   Date: 2019-08-18

   Description:
   Is called onTerrainNew Eden attribute. Used to activate ambient animation in the editor for proper visualisation.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_toggleDrawBuildingPositions
```/*
   Author: R3vo

   Date: 2019-08-30

   Description:
   Draws all building positions on the map. Function always covers the whole map. If drawing has already already been enabled, calling it again will destroy the icons.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_toggleDrawDLCIcons
```/*
   Author: R3vo

   Date: 2019-08-30

   Description:
   Draws the mod icon next to the Eden entity.
   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_toggleAttribute
```/*
	Author: Revo

	Description:
	Toggles given attribute of selected entities of given types. Only attribute which use boolean values can be toggled.

	Parameter(s):
	0: ARRAY - Array of types to select. See ENH_fnc_all3DENSelected for values
	1: STRING - Attribute name

	Returns:
	BOOLEAN: true / false
*/```
ENH_fnc_toggleAIFeatures
```/*
   Author: R3vo

   Date: 2020-02-03

   Description:
   Toggles all disable AI attribute on/off.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_floatToTime
```/*
   Author: R3vo

   Date: 2019-09-15

   Description:
   Convert float to time format "Minutes:Seconds". Rounds initial value up to full seconds.

   Parameter(s):
   0: NUMBER: Time in seconds

   Returns:
   STRING: Time in format "Minutes:Seconds"
*/```
ENH_fnc_firstPerson
```/*
   Author: R3vo

   Date: 2020-01-18

   Description:
   Moves 3DEN camera to eye position of selected object.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_3DENCollapseAssetBrowser
```/*
   Author: R3vo

   Date: 2020-02-20

   Description:
   Called  onTerrainNew. Collapes all tree views of the asset browser

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_hasStorage
```/*
   Author: R3vo

   Date: 2020-09-07

   Description:
   Checks if given object has an inventory (ammobox, vehicle).

   Parameter(s):
   0: OBJECT - Object

   Returns:
   BOOLEAN: true if it has storage, false if not
*/```
ENH_fnc_magazinesTurret_defaultValue
``````
ENH_fnc_logPositions3D
```/*
   Author: Revo

   Description:
   Logs position 3D of all selected entities and copies them to the clipboard. Array is shuffled.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_logPositions2D
```/*
   Author: Revo

   Description:
   Logs position 2D of all selected entities and copies them to the clipboard. Array is shuffled.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_logObjectInfo
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Collects various information about the selected objects and creates display3denCopy from which they can be copied to the clipboard.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_logFactions
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Logs faction class names of selected objects to clipboard.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_logGridPosition
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Logs grid positions to clipboard.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_log3DENIDs
```/*
   Author: Revo

   Description:
   Logs 3DEN IDs of selected objects to clipboard

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_logClassesString
```/*
   Author: R3vo

   Date: 2019-08-26

   Description:
   Logs unique classes of selected eden entities to clipboard. Class names are strings "className".

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_productInfo
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Retrieves data of currently used Arma 3 version and formats this information so it can directly be used in bug reports or similar.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_toggleMapIDs
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Opens the map and toggles the map IDs on/off.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_sessionTimer
```/*
   Author: R3vo

   Date: 2019-08-20

   Description:
   Initialises the 3den Enhanced session timer. Needs to be spawned!

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_DebugOptions
```/*
   Author: Revo

   Description:
   Checks Eden preferences and enables certain features accordingly.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true / false
*/```
ENH_fnc_checkShortCutsDuplicates
```/*
   Author: R3vo

   Date: 2019-08-31

   Description:
   Check for duplicated shortcuts in the context menu and menu strip.

   Parameter(s):
   -

   Returns:
   ARRAY:	0: BOOLEAN - True if no duplicates in context menu
			1: BOOLEAN - True if no duplicates in menu strip

*/```
ENH_fnc_EH_onMissionLoad
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onMissionLoad.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_EH_onMissionNew
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onMissionNew.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_EH_onMissionPreview
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onMissionPreview.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_EH_onMissionPreviewEnd
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onMissionPreviewEnd.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_EH_onSelectionChange
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onSelectionChange.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_EH_onTerrainNew
```/*
   Author: R3vo

   Date: 2019-06-05

   Description:
   Is called by Eden event handler onTerrainNew.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_groupMarker_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the group marker attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value	

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_groupMarker_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the group marker attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_groupMarker_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the group marker attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_ambientAnimations_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient animations attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_ambientAnimations_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient animations attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_ambientAnimations_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient animations attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_establishingShot_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the establishingShot attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_establishingShot_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the establishingShot attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_establishingShot_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the establishing shot attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_featureType_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the feature type attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: NUMBER - Value, selected index	

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_featureType_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the feature type attribute. Call when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   NUMBER: Attribute value
*/```
ENH_fnc_holdAction_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hold action attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_holdAction_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hold action attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_holdAction_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hold action attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_introText_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the intro text attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value	

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_introText_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the intro text attribute. Call when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_introText_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the intro text attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_terrainDetail_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the terrain detail attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute lnbValue

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_terrainDetail_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the terrain detail attribute. Call when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   NUMBER: Attribute value
*/```
ENH_fnc_timeMultiplier_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the time multiplier attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: NUMBER - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_timeMultiplier_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the time multiplier attribute. Call when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   NUMBER: Attribute value
*/```
ENH_fnc_airdrop_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the airdrop attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_airdrop_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the airdrop attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_airdrop_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the airdrop attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_ambientFlyby_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient flyby attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_ambientFlyby_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient flyby attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_ambientFlyby_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the ambient flyby attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_dynamicSkill_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the dynamic skill attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_dynamicSkill_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the dynamic skill attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_dynamicSkill_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the dynamic skill attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_mapIndicators_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the map indicators attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Array with booleans, attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_mapIndicators_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mapindicators attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Array with booleans, attribute value
*/```
ENH_fnc_missionEndingCasualties_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Array with booleans, attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_missionEndingCasualties_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending casualties attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_missionEndingCasualties_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending casualties attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_missionEnding_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute values

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_missionEnding_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending casualties attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_missionEnding_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the mission ending attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_taskPatrol_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the task patrol attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute lnbValue

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_taskPatrol_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the task patrol attribute. Call when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   NUMBER: Attribute value
*/```
ENH_fnc_debugOptions_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the debug options attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_debugOptions_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the debug options attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_debugOptions_onLBSelChanged
```/*
   Author: R3vo

   Date: 2020-02-04

   Description:
   Used by the debug options attribute. Enables or disables options.

   Parameter(s):
   0: ARRAY
	0: CONTROL - Listbox control
	1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_debugOptions_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the debug options attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_SPR_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the SPR attribute. Called when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group
   1: ARRAY - Attribute value

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_SPR_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the SPR attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_SPR_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the SPR attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_initDebriefingCombo
```/*
   Author: R3vo

   Date: 2020-03-21

   Description:
   Fills given combo box with all debriefings from CfgDebriefing both from missionConfigFile and configFile.

   Parameter(s):
   0: CONTROL - Control comboBox
   1: STRING - Debriefing config name

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_hideTerrainObjects_onAttributeLoad
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hide terrain objects attribute. Call when attribute is loaded.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_hideTerrainObjects_onAttributeSave
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hide terrain objects attribute. Called when attribute is saved.

   Parameter(s):
   0: CONTROL - Controls group

   Returns:
   ARRAY: Attribute value
*/```
ENH_fnc_hideTerrainObjects_onLBSelChanged
```/*
   Author: R3vo

   Date: 2020-02-04

   Description:
   Used by the hide terrain objects attribute. Enables or disables options.

   Parameter(s):
   0: ARRAY
	0: CONTROL - Listbox control
	1: NUMBER - Selected index

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_hideTerrainObjects_onButtonDown
```/*
   Author: R3vo

   Date: 2019-07-15

   Description:
   Used by the hide terrain objects attribute. Called when reset button is clicked.

   Parameter(s):
   0: CONTROL - Button control

   Returns:
   BOOLEAN: true
*/```
ENH_fnc_magazineTurrets_onAttributeLoad
```/* if (_value isEqualTo "[]") then // Only get default magazines if value is empty, else just use value
{
	_mags = magazinesAllTurrets (get3DENSelected "Object" select 0);
	{
		_x params ["_magClass","_turretPath"];
		_value pushBackUnique
		[
			_magClass,
			_turretPath,
			count (_mags select {_x # 0 == _magClass})
		];
	} forEach _mags;
}; */```
ENH_fnc_magazineTurrets_onAttributeSave
``````
ENH_fnc_magazineTurrets_onButtonDown
``````
ENHO_fnc_removeItemsFromMenu
```/*
   Author: R3vo

   Date: 2020-07-03

   Description:
   Loops through all menu strip entries and checks if they are blacklisted. If true it removes the entry. It is executed everytime the editor is started.

   Parameter(s):
   -

   Returns:
   BOOLEAN: true
*/```