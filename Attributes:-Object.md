<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#transformation">Transformation</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#states">States</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#special-states">Special States</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#equipment-storage">Equipment Storage</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#advanced-damage">Advanced Damage</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#ambient-animations">Ambient Animations</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#ai">AI</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#unit-traits">Unit Traits</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes:-Object#hold-action">Hold Action</a> 
</p>

_**Number of added entries: 62**_
___

# Transformation

## Scale
Description: Scales the size of the object. Only works for objects without simulation.

Property: ```ENH_objectScaling```

DefaultValue: ```1```

## Unladen Weight
Description: Change the original mass value from 0% - 100%. Keep in mind that too low values can cause unwanted behaviour.

Property: ```ENH_setMass```


DefaultValue: ```1```

# States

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
Description: The unit will not be attacked and will join the civilian side. The unit will still attack enemies!

Property: ```ENH_setCaptive```

DefaultValue: ```false```

## Allow Sprinting
Description: Unit can't sprint if unchecked.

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
Description: Every unit can respawn as long as it has not run out of tickets.

Property: ```ENH_SPR_Tickets```


DefaultValue: ```0```

# Equipment Storage

## Add Gun Light
Description: Forces unit to have gun light turned on.

Property: ```ENH_addGunLight```

DefaultValue: ```false```

## Arsenal
Description: Adds an Arsenal with all items to the object.

Property: ```ENH_virtualArsenal```


DefaultValue: ```false```

# Advanced Damage

Description: Allows to add damage to all available hit points of this entity. Some hitpoints might not have an effect!

## Advanced Damage
Description: Allows to add damage to all available hit points of this entity. Some hitpoints might not have an effect!

Property: ```ENH_AdvancedDamage```


DefaultValue: ```if (getAllHitPointsDamage _this isNotEqualTo []) then {str [getAllHitPointsDamage _this # 0, getAllHitPointsDamage _this # 2]} else {str [[], []]}```

# Ambient Animations

Description: Plays a selected animation set. The gear needs to be set up manually.

## Ambient Animations
Description: Ambient Animations

Property: ```ENH_AmbientAnimations```


DefaultValue: ```['', [], false, false]```

# AI

Description: Skill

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
Description: Affects the AI's ability to spot targets within it is visual or audible range and also affects the accuracy of the information (Higher value = better spotting, more accurate information).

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
Description: The camouflage coefficent determines how easy an unit can be spotted by AI. A lower value means it is more difficult to spot it.

Property: ```ENH_unitTraits_camouflage```


DefaultValue: ```1```

## Audible Coefficient
Description: The audible coefficient determines how easy a unit can be heard by AI. A lower value means it is more difficult to hear it.

Property: ```ENH_unitTraits_audibleCoef```


DefaultValue: ```1```

## Load Coefficient
Description: The load coefficient determines how much influence the unit's loadout weight has on it is stamina. A higher value means the weight has a higher influence.

Property: ```ENH_unitTraits_loadCoef```


DefaultValue: ```1```

# Hold Action

Description: Adds a hold action to this entity. Once the action was completed it is removed for all clients.

## Hold Action
Description: Adds a hold action to this entity. Once the action was completed it is removed for all clients.

Property: ```ENH_HoldAction```


DefaultValue: ```['', '\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_revive_ca.paa', '\a3\ui_f\data\IGUI\Cfg\holdactions\holdAction_revive_ca.paa', 'true', 'true', '', '', '', '', 10, 1000, false, true]```

