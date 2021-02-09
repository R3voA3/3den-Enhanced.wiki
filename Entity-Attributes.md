<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#state">State</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#group-marker">Group Marker</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#states">States</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#special-states">Special States</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#equipment-storage">Equipment Storage</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#ambient-animations">Ambient Animations</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#ai">AI</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#advanced-damage">Advanced Damage</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#advanced-damage">Advanced Damage</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#unit-traits">Unit Traits</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Entity-Attributes#hold-action">Hold Action</a>
</p>

_**Number of added entries: 111**_
___


# State

## Patrol
Description: Makes the group of the selected unit patrol an area. The value defines the max. distance between two patrol waypoints.\n\n0 deactivates the patrol.

Property: ```ENH_TaskPatrol```

DefaultValue: ```0```

# Group Marker

## Subcategory (Used for describing the following attributes)
Description: Shows the groups position on the map.The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.
## Group Marker
Description: Shows the groups position on the map.The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.

Property: ```ENH_groupMarker```

DefaultValue: ```['',[side _this,true] call BIS_fnc_sideColor,groupID _this,true]```

# States

## Unladen Weight
Description: Change the original mass value from 0% - 100%. Keep in mind that too low values can cause unwanted behaviour.

Property: ```ENH_setMass```

DefaultValue: ```1```

## Visibility
Description: Defines the visibility of the object.

Property: ```ENH_featureTypeNew```

DefaultValue: ``````

## Add Flag
Description: Forces a flag texture onto a flag carrier (unit, vehicle or flag pole). No flag holder is required.

Property: ```ENH_forceFlag```

DefaultValue: ```''```

# Special States

## Enable Captive Mode
Description: Unit will behave neutral and will join the civilian side.

Property: ```ENH_setCaptive```

DefaultValue: ```false```

## Allow Sprinting
Description: Allow Sprinting

Property: ```ENH_allowSprint```

DefaultValue: ```true```

## Force Walking
Description: Force Walking

Property: ```ENH_forceWalk```

DefaultValue: ```false```

## Make Hostage
Description: Makes the unit a hostage and adds a 'Free Hostage' action. Whether the unit is still hostage can be checked with _unitName getVariable 'ENH_isHostage';

Property: ```ENH_makeHostage```

DefaultValue: ```false```

## Start in Parachute
Description: When activated the unit will start the mission in a parachute. Start height is always 150 m.

Property: ```ENH_parachute```

DefaultValue: ```false```

## Enable Headlights
Description: Will enable headlights of selected EMPTY vehicle.

Property: ```ENH_enableHeadlights```

DefaultValue: ```false```

## Forbid Disembarking
Description: Crew stays in vehicle even though the vehicle is disabled.

Property: ```ENH_allowCrewInImmobile```

DefaultValue: ```false```

## Engine on/off
Description: Engine on/off

Property: ```ENH_engineOn```

DefaultValue: ```false```

## Disable NVG Equipment
Description: If enabled, night vision optics can no longer be used.

Property: ```ENH_disableNVGEquipment```

DefaultValue: ```false```

## Disable Thermal Optics
Description: If enabled, thermal optics can no longer be used.

Property: ```ENH_disableTIEquipment```

DefaultValue: ```false```

## Speed Limit
Description: Limit speed of given vehicle or person to given value (in km/h). Does only work for AI controlled vehicles.

Property: ```ENH_limitSpeed```

DefaultValue: ```-1```

## Stay on position
Description: Prevents AI from moving into formation at mission start. Deactivated in multiplayer!

Property: ```ENH_doStop```

DefaultValue: ```false```

## Disable Deletion on Death
Description: The object won't be deleted after death or destruction.

Property: ```ENH_removeFromRemainsCollector```

DefaultValue: ```false```

## Respawn Tickets
Description: Every unit can respawn as long as it hasn't run out of tickets.

Property: ```ENH_SPR_Tickets```

DefaultValue: ```0```

## Debug Path
Description: Path of the unit will be marked by multiple arrows. Useful to find areas where AI might not be able to walk or drive. Do only use during mission creation.

Property: ```ENH_debugPath```

DefaultValue: ```false```

# Equipment Storage

## Add Gun Light
Description: Forces unit to have gun light turned on.

Property: ```ENH_addGunLight```

DefaultValue: ```false```

## Arsenal
Description: Adds an Arsenal with all items to the object.

Property: ```ENH_virtualArsenal```

DefaultValue: ```false```

# Ambient Animations

## Subcategory (Used for describing the following attributes)
Description: Plays a selected animation set. The gear needs to be set up manually.
## Ambient Animations
Description: Ambient Animations

Property: ```ENH_AmbientAnimations```

DefaultValue: ```['',[],false,false]```

# AI

## Subcategory (Used for describing the following attributes)
Description: Skill Settings
## Aiming Shake
Description: Affects how steadily the AI can hold a weapon (Higher value = less weapon sway).

Property: ```ENH_aimingShake```

DefaultValue: ```0.5```

## Aiming Speed
Description: Affects how quickly the AI can rotate and stabilize its aim (Higher value = faster, less error).

Property: ```ENH_aimingSpeed```

DefaultValue: ```0.5```

## Aiming Accuracy
Description: Affects how precise an AI will shoot (Higher value = higher precision).

Property: ```ENH_aimingAccuracy```

DefaultValue: ```0.5```

## Commanding
Description: Affects how quickly recognized targets are shared with the group (Higher value = faster reporting).

Property: ```ENH_commanding```

DefaultValue: ```0.5```

## Courage
Description: Affects unit's subordinates' morale (Higher value = more courage).

Property: ```ENH_courage```

DefaultValue: ```0.5```

## General
Description: Affects the AI's decision making.

Property: ```enh_general```

DefaultValue: ```0.5```

## Reload Speed
Description: Affects the delay between switching or reloading a weapon. (Higher value = less delay).

Property: ```ENH_reloadingSpeed```

DefaultValue: ```0.5```

## Spot Distance
Description: Affects the AI's ability to spot targets within it's visual or audible range and also affects the accuracy of the information (Higher value = better spotting, more accurate information).

Property: ```ENH_spotDistance```

DefaultValue: ```0.5```

## Spot Time
Description: Affects how quick the AI react to death, damage or observing an enemy (Higher value = quicker reaction).

Property: ```ENH_spotTime```

DefaultValue: ```0.5```

## Fleeing Coefficient
Description: Sets the cowardice level (the lack of courage or bravery) of the unit. The more cowardice the unit has, the sooner it will start fleeing. 0 means maximum courage, while 1 means always fleeing.     

Property: ```ENH_allowFleeing```

DefaultValue: ```0.5```

## Subcategory (Used for describing the following attributes)
Description: AI Features
## Move
Description: Disables AI's ability to move.

Property: ```ENH_disableAI_move```

DefaultValue: ```false```

## Target
Description: Disables AI's ability to target.

Property: ```ENH_disableAI_target```

DefaultValue: ```false```

## Cover
Description: Disables AI's ability to take cover.

Property: ```ENH_disableAI_cover```

DefaultValue: ```false```

## Autotarget
Description: Disables AI's ability automatically assign targets.

Property: ```ENH_disableAI_autotarget```

DefaultValue: ```false```

## Animation
Description: Disables animations.

Property: ```ENH_disableAI_anim```

DefaultValue: ```false```

## FSM
Description: Disable the execution of AI behaviour scripts.

Property: ```ENH_disableAI_FSM```

DefaultValue: ```false```

## Aiming Error
Description: Prevents AI's aiming from being distracted by its shooting, moving, turning, reloading, hit, injury, fatigue, suppression or concealed/lost target.

Property: ```ENH_disableAI_aimingError```

DefaultValue: ```false```

## Team Switch
Description: AI disabled because of Team Switch.

Property: ```ENH_disableAI_teamswitch```

DefaultValue: ```false```

## Suppression
Description: Prevents AI from being suppressed.

Property: ```ENH_disableAI_suppression```

DefaultValue: ```false```

## Raycasts
Description: Disables visibility raycasts.

Property: ```ENH_disableAI_checkVisible```

DefaultValue: ```false```

## Autocombat
Description: Disables autonomous switching to COMBAT when in danger.

Property: ```ENH_disableAI_autocombat```

DefaultValue: ```false```

## Path
Description: Stops the AIâ€™s movement but not the target alignment.

Property: ```ENH_disableAI_path```

DefaultValue: ```false```

## Mine Detection
Description: Mine Detection

Property: ```ENH_disableAI_mineDetection```

DefaultValue: ```false```

## Weapon Aim
Description: Weapon Aim

Property: ```ENH_disableAI_weaponAim```

DefaultValue: ```false```

## Night Vision Goggles
Description: Night Vision Goggles

Property: ```ENH_disableAI_NVG```

DefaultValue: ```false```

## Lights
Description: Lights

Property: ```ENH_disableAI_lights```

DefaultValue: ```false```

## Radio Protocol
Description: Stops AI from talking and texting while still being able to issue orders.

Property: ```ENH_disableAI_radioProtocol```

DefaultValue: ```false```

# Advanced Damage

## Head
Description: Head

Property: ```ENH_damageHead```

DefaultValue: ```0```

## Face
Description: Face

Property: ```ENH_damageFace```

DefaultValue: ```0```

## Neck
Description: Neck

Property: ```ENH_damageNeck```

DefaultValue: ```0```

## Chest
Description: Chest

Property: ```ENH_damageChest```

DefaultValue: ```0```

## Arms
Description: Arms

Property: ```ENH_damageArms```

DefaultValue: ```0```

## Hands
Description: Hands

Property: ```ENH_damageHands```

DefaultValue: ```0```

## Abdomen
Description: Abdomen

Property: ```ENH_damageAbdomen```

DefaultValue: ```0```

## Pelvis
Description: Pelvis

Property: ```ENH_damagePelvis```

DefaultValue: ```0```

## Diaphragm
Description: Diaphragm

Property: ```ENH_damageDiaphragm```

DefaultValue: ```0```

## Legs
Description: Legs

Property: ```ENH_damageLegs```

DefaultValue: ```0```

# Advanced Damage

## Subcategory (Used for describing the following attributes)
Description: Various Vehicles
## Engine #1
Description: Engine #1

Property: ```ENH_damageEngine```

DefaultValue: ```0```

## Gun
Description: Gun

Property: ```ENH_damageGun```

DefaultValue: ```0```

## Fuel Tank #1
Description: Fuel Tank #1

Property: ```ENH_damageFuelTank```

DefaultValue: ```0```

## Turret
Description: Turret

Property: ```ENH_damageTurret```

DefaultValue: ```0```

## Hull
Description: Hull

Property: ```ENH_hull```

DefaultValue: ```0```

## Window #1
Description: Window #1

Property: ```ENH_damageWindows```

DefaultValue: ```0```

## Window #2
Description: Window #2

Property: ```ENH_damageWindows1```

DefaultValue: ```0```

## Window #3
Description: Window #3

Property: ```ENH_damageWindows2```

DefaultValue: ```0```

## Window #4
Description: Window #4

Property: ```ENH_damageWindows3```

DefaultValue: ```0```

## Window #5
Description: Window #5

Property: ```ENH_damageWindows4```

DefaultValue: ```0```

## Window #6
Description: Window #6

Property: ```ENH_damageWindows5```

DefaultValue: ```0```

## Window #7
Description: Window #7

Property: ```ENH_damageWindows6```

DefaultValue: ```0```

## Subcategory (Used for describing the following attributes)
Description: Land Vehicles
## 1st axle left wheel
Description: 1st axle left wheel

Property: ```ENH_damageLFWheel```

DefaultValue: ```0```

## 1st axle right wheel
Description: 1st axle right wheel

Property: ```ENH_damageRFWheel```

DefaultValue: ```0```

## 2nd axle left wheel
Description: 2nd axle left wheel

Property: ```ENH_damageLF2Wheel```

DefaultValue: ```0```

## 2nd axle right wheel
Description: 2nd axle right wheel

Property: ```ENH_damageRF2Wheel```

DefaultValue: ```0```

## 3rd axle left wheel
Description: 3rd axle left wheel

Property: ```ENH_damageLMWheel```

DefaultValue: ```0```

## 3rd axle right wheel
Description: 3rd axle right wheel

Property: ```ENH_damageRMWheel```

DefaultValue: ```0```

## 4th axle left wheel
Description: 4th axle left wheel

Property: ```ENH_damageLBWheel```

DefaultValue: ```0```

## 4th axle right wheel
Description: 4th axle right wheel

Property: ```ENH_damageRBWheel```

DefaultValue: ```0```

## Body
Description: Body

Property: ```ENH_damageVehBody```

DefaultValue: ```0```

## Left track
Description: Left track

Property: ```ENH_damageLTrack```

DefaultValue: ```0```

## Right track
Description: Right track

Property: ```ENH_damageRTrack```

DefaultValue: ```0```

##
Description:

Property: ``````

DefaultValue: ``````

## Avionics
Description: Avionics

Property: ```ENH_damageAvionics```

DefaultValue: ```0```

## Main rotor
Description: Main rotor

Property: ```ENH_damageMainRotor```

DefaultValue: ```0```

## Tail Rotor
Description: Tail Rotor

Property: ```ENH_damageTailRotor```

DefaultValue: ```0```

## Engine #2
Description: Engine #2

Property: ```ENH_engine2```

DefaultValue: ```0```

## Fuel Tank #2
Description: Fuel Tank #2

Property: ```ENH_fuel2```

DefaultValue: ```0```

## Left Aileron
Description: Left Aileron

Property: ```ENH_hitlaileron```

DefaultValue: ```0```

## Right Aileron
Description: Right Aileron

Property: ```ENH_hitraileron```

DefaultValue: ```0```

## Left Rudder
Description: Left Rudder

Property: ```ENH_hitlcrudder```

DefaultValue: ```0```

## Right Rudder
Description: Right Rudder

Property: ```ENH_hitrrudder```

DefaultValue: ```0```

## Left Elevator
Description: Left Elevator

Property: ```ENH_hitlcelevator```

DefaultValue: ```0```

## Right Elevator
Description: Right Elevator

Property: ```ENH_hitrelevator```

DefaultValue: ```0```

## Gear Lights
Description: Gear Lights

Property: ```ENH_gear_f_lights```

DefaultValue: ```0```

# Unit Traits

## Is Medic?
Description: Defines whether the unit can fully heal other units.

Property: ```ENH_unitTraits_medic```

DefaultValue: ```_this getUnitTrait 'Medic'```

## Is Engineer?
Description: Defines whether or not the unit can repair vehicles.

Property: ```ENH_unitTraits_engineer```

DefaultValue: ```_this getUnitTrait 'Engineer'```

## Is Explosive Specialist?
Description: Defines whether the unit can defuse explosives.

Property: ```ENH_unitTrait_explosiveSpecialist```

DefaultValue: ```_this getUnitTrait 'ExplosiveSpecialist'```

## Is UAV Hacker?
Description: Defines whether the unit can hack hostile UAVs.

Property: ```ENH_unitTrait_UAVHacker```

DefaultValue: ```_this getUnitTrait 'UAVHacker'```

## Camouflage Coefficent
Description: The camouflage coefficent determines how easy an unit can be spotted by AI. A lower value means it's more difficult to spot it.

Property: ```ENH_unitTraits_camouflage```

DefaultValue: ```1```

## Audible Coefficient
Description: The audible coefficient determines how easy a unit can be heard by AI. A lower value means it's more difficult to hear it.

Property: ```ENH_unitTraits_audibleCoef```

DefaultValue: ```1```

## Load Coefficient
Description: The load coefficient determines how much influence the unit's loadout weight has on it's stamina. A higher value means the weight has a higher influence.

Property: ```ENH_unitTraits_loadCoef```

DefaultValue: ```1```

# Hold Action

## Subcategory (Used for describing the following attributes)
Description: Adds a hold action to this entity. Once the action was completed it's removed for all clients.
## Hold Action
Description: Adds a hold action to this entity. Once the action was completed it's removed for all clients.

Property: ```ENH_HoldAction```

DefaultValue: ```['','\a3\ui_f\data\igui\cfg\holdactions\holdaction_revive_ca.paa','\a3\ui_f\data\igui\cfg\holdactions\holdaction_revive_ca.paa','true','true','','','','',10,1000,false,true]```