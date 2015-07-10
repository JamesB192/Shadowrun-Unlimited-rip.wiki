Adept Ink
* Fire - Roy
* Water - Benedict
* Earth - Jazep
* Air - Stasya

----

### Hubs renumber

2xx Redmond

3xx downtown

4xx penumbra

5xx north side

6xx Puyallup


----

### Waypoints

1. Wyverns Tooth
1. - 
1. Wyverns Tooth Penumbra Frosty
1. frosty
1. enderine chem
1. Frosty
1. - 
1. Piper
1. Boone
1. Vigor
1. trevor/greely
1. greely
1. Penumbra CLinic Vid Phone
1. chet (Wild Yak)
1. vigor
1. victor boone
1. piper
1. -

### revised convo for skill extra buff (pass 2)
```fauxscript
if((freeKarma>currentLevel)
   &&(prerequisite>currentLevel)
   &&(currentLevel<racialMax)) {
        currentLevel+=1;
        freeKarma+=(0-currentLevel)
  }

///  make some sots above racialMax available at quadruple cost
if(((freeKarma/4)>currentLevel)
   &&(prerequisite>currentLevel)
   &&(currentLevel<(racialMax*3/2))
   &&(currentLevel>=racialMax)) {
        currentLevel+=1;
        freeKarma+=(0-(currentLevel*4))
  }
```