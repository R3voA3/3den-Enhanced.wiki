<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#create-extraction">Create Extraction</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#delete-crew">Delete Crew</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#garrison-buildings">Garrison Buildings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-faction-names-to-clipboard">Log Faction Names to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-classes-as-string-to-clipboard">Log Classes as String to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-positions-(3d)-to-clipboard">Log Positions (3D) to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-positions-(2d)-to-clipboard">Log Positions (2D) to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-grid-position-to-clipboard">Log Grid Position to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-3den-entity-ids-to-clipboard">Log 3DEN Entity IDs to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-variable-names-to-clipboard">Log Variable Names to Clipboard</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#log-object-info">Log Object Info</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#measure-distance">Measure Distance</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#module-information">Module Information</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Context-Menu#set-player-as-trigger-owner">Set Player as Trigger Owner</a> 
</p>

_**Number of added entries: 14**_
___

# Create Extraction
**Description:** Creates a simple extraction setup with the selected vehicle (car, tank, helicopter, boat). The GUI allows further settings. See GUI documentation on this wiki.

# Delete Crew
**Description:** Deletes the crew of all selected vehicle entities.

# Garrison Buildings
**Description:** Quickly moves selected entities (units, vehicles, ammo boxes, ...) into nearby buildings. The GUI allows further settings. See GUI documentation on this wiki.

# Log Faction Names to Clipboard
**Description:** Copies all faction names of all selected entities to the clipboard. 

**Format:** 
`"CIV_F",  
"BLU_F",  
"Default",  
"IND_E_F", 
...`

# Log Classes as String to Clipboard
**Description:** Copies the class names of all selected entities to the clipboard. 

**Format:** 
`"classname_1", 
"classname_2", 
...`

# Log Positions (3D) to Clipboard
**Description:** Copies the **3D** positions of all selected entities to the clipboard. 

**Format:**
`[x1, y1, z1], 
[x2, y2, z2], 
...`

# Log Positions (2D) to Clipboard
**Description:** Copies the **2D** positions of all selected entities to the clipboard.

**Format:** 
`
[x1, y1], 
[x2, y2], 
...`

# Log Grid Position to Clipboard
**Description:** Copies the grid positions of all selected entities to the clipboard. 

**Format:**
`"039041", 
"037041", 
...`

# Log 3DEN Entity IDs to Clipboard
**Description:** Copies the Eden IDs of all selected entities to the clipboard. 

**Format:**
`13828, 
13857, 
13859, 
...`

# Log Variable Names to Clipboard
**Description:** Copies the variables of all selected entities to the clipboard. 

**Format:**
`"varName_1", 
"varName_2", 
...`

# Log Object Info
**Description:** Gets various information about the selected entities and inserts them into a GUI for easy copying.

**Format:**
```NAME:
Combat Life Saver

CLASS:
B_medic_F

VEHICLE CLASS:
Men

KIND OF:
Man

SIZE (Width, Length, Height):
[12.8,17.6,16]

SELECTION NAMES:
spine, 
spine1, 
spine2, 
spine3, 
head, 
leftshoulder, 
leftarm, 
leftarmroll, 
leftforearm, 
leftforearmroll, 
lefthand, 
rightshoulder, 
rightarm, 
rightarmroll, 
rightforearm, 
rightforearmroll, 
righthand, 
pelvis, 
leftupleg, 
leftuplegroll, 
leftleg, 
leftlegroll, 
leftfoot, 
lefttoebase, 
rightupleg, 
rightuplegroll, 
rightleg, 
rightlegroll, 
rightfoot, 
righttoebase, 
weapon, 
proxy:\a3\characters_f\proxies\weapon.001, 
proxy:\a3\characters_f\proxies\pistol.001, 
proxy:\a3\characters_f\proxies\binoculars.001, 
proxy:\a3\characters_f\proxies\launcher.001, 
launcher, 
nvg, 
proxy:\a3\characters_f\proxies\nvg.001, 
proxy:\a3\characters_f\proxies\flag.001, 
proxy:\a3\characters_f\proxies\equipment.001, 
proxy:\a3\characters_f\proxies\backpack.001, 
proxy:\a3\characters_f\proxies\pistol_holstered.001, 
proxy:\a3\characters_f\proxies\head_male.001, 
proxy:\a3\characters_f\proxies\glasses.001, 
proxy:\a3\characters_f\proxies\headgear.001, 
proxy:\a3\characters_f\proxies\hair.001, 
proxy:\a3\characters_f\proxies\backpack2.001, 
proxy:\a3\characters_f\proxies\radio.001, 
body_proxy, 
head_proxy, 
proxy:\a3\characters_f\heads\bysta.001, 
lefthandindex1, 
lefthandindex2, 
lefthandindex3, 
lefthandmiddle1, 
lefthandmiddle2, 
lefthandmiddle3, 
lefthandring, 
lefthandpinky1, 
lefthandpinky2, 
lefthandpinky3, 
lefthandring1, 
lefthandring2, 
lefthandring3, 
lefthandthumb1, 
lefthandthumb2, 
lefthandthumb3, 
righthandindex1, 
righthandindex2, 
righthandindex3, 
righthandmiddle1, 
righthandmiddle2, 
righthandmiddle3, 
righthandring, 
righthandpinky1, 
righthandpinky2, 
righthandpinky3, 
righthandring1, 
righthandring2, 
righthandring3, 
righthandthumb1, 
righthandthumb2, 
righthandthumb3, 
injury_body, 
hl, 
neck, 
proxy:\a3\characters_f\proxies\hmd.001, 
injury_hands, 
injury_legs, 
camo, 
camo2, 
insignia, 
clan

PARENTS:
["B_medic_F","B_Soldier_02_f","B_Soldier_base_F","SoldierWB","CAManBase","Man","Land","AllVehicles","All"]

MODEL INFO:
["b_soldier_02.p3d","a3\characters_f\blufor\b_soldier_02.p3d",true]

OBJECT TYPE:
8 - TypeVehicle - Some entity added by game

MATERIALS:
["",""]

TEXTURES:
["a3\characters_f\blufor\data\clothing1_co.paa",""]

ANIMATION NAMES:
[]
```
# Measure Distance
**Description:** Measures the distance between two points and displays the as notification with an estimated travel time.
1. Select the first position
2. Select the second position

**Works both in 3D scene and map view**

# Module Information
**Description:** Display some information about the selected module.

# Set Player as Trigger Owner
**Description:** Sets the player entity as trigger owner.