# Enhancements

A list of thing people have requested but mostly not implemented themselves.

* Waypoint highlighting in more places
* more mission variety
* Advancable Hirelings
* permanently explored maps
* more detailed cash flow statements
* more plot

***
# insert trigger

the basic premise here is that the team shadow-runners is teleported to the map object with the tag insert_ABC where ABC is the value of s.Travel and then the camera should teleport to playerCharacter0

as a result of changing the insert from plethora of triggers with hard coded magic numbers include a reduction in the number of triggers processed on map and the fact that if the entire contents of the map are moved in the editor the insert points move with the map rather than having to be individually re-targeted.
 
### example map node for insert trigger
```oddl
props {
  name: "system_invisible_nonsolidProp"
  gridPoint {
    x: 7
    y: 0
    z: -57
  }
  orientation: ORIENTATION_S
  GeneralTags: "insert_1"
  GeneralTags: "insert_2"
  GeneralTags: "insert_3"
  displayName: "drop Warehouse"
  idRef {
    id: "55452c1d646632741f00424b"
  }
  lod: 0
}
```

### not properly functional insert trigger
```oddl
init_insert
WHEN
	on map load
DO
	teleport all actors on team shadowrunners in dimension default to prop nearest PC0 with tag "insert_"+g:travel.toString()
	Teleport the camera to PC0
	send event(populate jobs)
	set primary waypoint on prop nearest PC0 with tag "waystory_"+g:storyStep.toString()
```

set waypoints for jobs
```oddl
waypoint_jobs
WHEN
	event(populate jobs)
IF
	g:runSuccess === false
DO
	set primary waypoint on prop nearest PC0 with tag "wayjob_"+g:runIdentifier.toString()
```