What I did was I wrote a goofy little PHP script to open every SRT (scene) file and break it into bits. These are results.

### These are common among all 93 maps, somehow I was expecting more
```protobuf
worldMapLocation {
  filename: ""
  location {
    x: 0
    y: 0
  }
}
directional_light_dir {
  x: -0.5
  y: -1
  z: -0.75
}
directional_light_color {
  r: 0.50196081
  g: 0.50196081
  b: 0.50196081
}
scene_hiring_prerequisites {
  prereq_description: ""
  prereq_conditions {
  }
}
roster_overrides {
}
````

### and in 76
```protobuf
character_roster {
}
```

### 70
```protobuf
scene_dimensions {
  dimension_name: "Default"
}
```

### 60
```protobuf
team_affiliations {
  team_name: "Civilians"
  affiliation: 0
  affiliation: 0
  affiliation: 0
  affiliation: 0
}
```

### 59
```protobuf
team_affiliations {
  team_name: "LoneStar"
  affiliation: 1
  affiliation: 1
  affiliation: 0
  affiliation: 0
}
```

### 56
```protobuf
team_affiliations {
  team_name: "Gangers"
  affiliation: 1
  affiliation: 0
  affiliation: 1
  affiliation: 0
}
```

### 54
```protobuf
team_affiliations {
  team_name: "Shadowrunners"
  affiliation: 0
  affiliation: 1
  affiliation: 1
  affiliation: 0
}
```

### 52
The Gaes Pact trigger (hah)

### 46
trigger Runner-Argyle Death

### 45
Hello triggers
* Runner-Clockwork Death
* Runner-Ricky BattleCry
* Runner-Ricky Death
* Runner-SmashJacker Death
* Runner-Trent Death
* Runner-Verum Death

### 44
trigger Journal

### 42 
triggers
* Combat Training
* Decker Training
* Drone Training
* FireArms Training
* Spell Training
* Summon Training

### 40
trigger PayData

### 38
trigger Runner-Argyle Load


```fauxscript
$(map).ready(func(){
        if(g:risingOrSedtting===1) {
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, nightFall);
          }
        if(g:risingOrSedtting===0) {
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, sunRising);
          }
})

$(map).on("sunRising", func(){
        if(g:daylight<2) {
                g:daylight++;
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(5, sunRising);
          } else {
                g:risingOrSetting=1;
                throw(nightFall);
          }
})

$(map).on("nightFall", func(){
        if(g:daylight>-1) {
                g:daylight--;
                map.ambientLight=rgb(g:daylight, g:daylight, g:daylight);
                sleep_throw(120, nigghtFall);
          } else {
                g:risingOrSetting=0;
                throw(sunRising);
          }
})
```