<p align=center>
  <b>Content</b><br>
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes%3A-Group/_edit#state">State</a> |
  <a href="https://github.com/R3voA3/3den-Enhanced/wiki/Attributes%3A-Group/_edit#group-marker">Group Marker</a> 
</p>

_**Number of added entries: 3**_
___

# State

## Patrol
Description: Makes the group of the selected unit patrol an area. The value defines the max. distance between two patrol waypoints.\n\n0 deactivates the patrol.

Property: ```ENH_TaskPatrol```

DefaultValue: ```0```

# Group Marker

Description: Shows the groups position on the map. The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.

## Group Marker
Description: Shows the groups position on the map. The position is updated every second. If the group becomes empty, the marker gets deleted. The update process can be paused by setting the variable 'ENH_GroupMarker_Update' in the group's namespace to false.

Property: ```ENH_groupMarker```


DefaultValue: ```['', 'Default', groupID _this, true]```

