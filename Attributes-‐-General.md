<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#misc">Misc</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#airdrop">Airdrop</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#ambient-flyby">Ambient Flyby</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#briefing">Briefing</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#establishing-shot">Establishing Shot</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#intro-text">Intro Text</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#custom-mission-endings">Custom Mission Endings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#music,-sound-&-radio-settings">Music, Sound & Radio Settings</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes - -General#single-player-respawn">Single Player Respawn</a> 
</p>

_**Number of added entries: 39**_
___

# Misc

## Editable Objects (Zeus)
Description: Checks all alive objects (except logics) every 60 seconds and makes them available for editing for all curators.\nIf no curators are in game, the attribute will not work.

Property: ```ENH_AddObjectsToZeus```

DefaultValue: ```false```

Data Type: BOOL

## Map Indicators
Description: Map Indicators

Property: ```ENH_mapIndicators```


DefaultValue: ```[false, false, false, false]```

Data Type: ARRAY

# Airdrop

Description: Creates an airdrop. Units with given classes and side are dropped once the condition returns true. The created units are stored in 'ENH_Airdrop_Units' variable which is available on the server machine.

## Airdrop
Description: Airdrop

Property: ```ENH_Airdrop```


DefaultValue: ```[[], [0, 0, 0], 'false', 500, 200, west]```

Data Type: ARRAY

# Ambient Flyby

Description: Spawns an air unit that moves from point A to point B, never engaging nor being engaged. It is set as captive and will despawn once it reaches its destination. Flybys can be stopped by setting 'ENH_AmbientFlyby_Enabled' to false on the server machine.

## Ambient Flyby
Description: Ambient Flyby

Property: ```ENH_ambientFlyby```


DefaultValue: ```[[], [0, 0, 0], [0, 0, 0], 500, 'normal', west, 300]```

Data Type: ARRAY

# Briefing

Description: BLUFOR

## Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Situation```


DefaultValue: ```''```

Data Type: STRING

## Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Mission```


DefaultValue: ```''```

Data Type: STRING

## Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Execution```


DefaultValue: ```''```

Data Type: STRING

## Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_BLUFOR_Signal```


DefaultValue: ```''```

Data Type: STRING

## Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Situation```


DefaultValue: ```''```

Data Type: STRING

## Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Mission```


DefaultValue: ```''```

Data Type: STRING

## Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Execution```


DefaultValue: ```''```

Data Type: STRING

## Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_OPFOR_Signal```


DefaultValue: ```''```

Data Type: STRING

## Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Situation```


DefaultValue: ```''```

Data Type: STRING

## Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Mission```


DefaultValue: ```''```

Data Type: STRING

## Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Execution```


DefaultValue: ```''```

Data Type: STRING

## Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_INDFOR_Signal```


DefaultValue: ```''```

Data Type: STRING

## Situation
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Situation```


DefaultValue: ```''```

Data Type: STRING

## Mission
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Mission```


DefaultValue: ```''```

Data Type: STRING

## Execution
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Execution```


DefaultValue: ```''```

Data Type: STRING

## Signal
Description: Creates briefing entries for all players of given side. You can also insert formatted text created with the Briefing Editor. See 'createDiaryRecord' on the BI Wiki for more information.\n\nIf a stringtable entry is provided, the briefing will be displayed in player's language.

Property: ```ENH_Briefing_CIVFOR_Signal```


DefaultValue: ```''```

Data Type: STRING

# Establishing Shot

Description: Plays a fake UAV observational sequence which serves as an establishing shot.

## Establishing Shot
Description: Establishing Shot

Property: ```ENH_establisingShot```


DefaultValue: ```[[0, 0, 0], getText (configfile >> 'CfgWorlds' >> worldName >> 'description'), 500, 200, 60, 0]```

Data Type: ARRAY

# Intro Text

Description: Shows an animated text. Can be used to display mission name.

## Intro Text
Description: Shows an animated text. Can be used to display mission name.

Property: ```ENH_introText```


DefaultValue: ```[0, briefingName, 'by ' + profileName, [daytime, 'HH:MM'] call BIS_fnc_TimeToString, 0]```

Data Type: ARRAY

# Custom Mission Endings

Description: Ends the mission with custom ending if a certain count of entities of given side was killed. Can be used to fail mission for civilian casualties. In Multiplayer, the mission will be ended for all clients. Custom briefing have to be define in mission config.

## Mission Ending (Casualties)
Description: Mission Ending (Casualties)

Property: ```ENH_missionEnding_casualties```


DefaultValue: ```[5, 'enddefault', false, civilian]```

Data Type: ARRAY

# Music, Sound & Radio Settings

## Volume (Sound)
Description: Volume (Sound)

Property: ```ENH_soundVolume```

DefaultValue: ```1```

Data Type: SCALAR

## Volume (Music)
Description: Volume (Music)

Property: ```ENH_musicVolume```


DefaultValue: ```1```

Data Type: SCALAR

## Volume (Radio)
Description: Volume (Radio)

Property: ```ENH_radioVolume```


DefaultValue: ```1```

Data Type: SCALAR

## Volume (Environment)
Description: Volume (Environment)

Property: ```ENH_environmentVolume```


DefaultValue: ```1```

Data Type: SCALAR

## Random Music
Description: Will play randomly selected music at mission start. Input must look as follows: Classname_1 Classname_2 Classname_3 Classname_n.

Property: ```ENH_randomMusic```


DefaultValue: ```[]```

Data Type: ARRAY

# Single Player Respawn

Description: Enables player and AI to respawn in single player scenarios. Only units with Single Player Respawn enabled in their attributes are affected. For multiplayer scenarios use the multiplayer respawn system.

## Single Player Respawn
Description: Single Player Respawn

Property: ```ENH_SPR```


DefaultValue: ```[0, 20, false, false]```

Data Type: ARRAY

