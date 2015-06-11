### lighting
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

### Training
all ifs run in parallel
```fauxscript
$(map).ready(func(){
        if(g:CombatTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Close Combat Training"
                        ,effects:[{"closeCombat":g:Training}]})
          }
        if(g:deckingTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Decking Training"
                        ,effects:[{"decking":g:deckingTraining}]})
          }
        if(g:droneTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Drone Control Training"
                        ,effects:[{"droneControl":g:droneTraining}]})
          }
        if(g:fireArmsTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Firearms Training"
                        ,effects:[{"rangedCombat":g:fireArmsTraining}]})
          }
        if(g:spellTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Spellcraft Training"
                        ,effects:[{"spellcasting":g:spellTraining}]})
          }
        if(g:summonTraining>0) {
                map.actors.PC0.skillBuff({"dur":-1,"desc":"Summoning Training"
                        ,effects:[{"summoning":g:summonTraining}]})
          }
        if(g:fitnessTraining>0) {
                g:mainHealth=map.actors.PC0.currentHP;
                map.actors.PC0.statusBuff({"dur":-1,"desc":"Fitness Training"
                        ,effects:[{"body":g:fitnessTraining}]})

                map.actors.PC0.HP=g:mainHealth;
          }
  })
```



### Pacts
```oddl
Gaes Pact
When
        map is loaded and initialized
IF
        ( single actor: PC0 ) has the item Gaes Pact
DO
        set Magic of ( single actor: PC0 ) to ( ( PC0 's base magic ) + g:Gaes_Rating )
 ```

```oddl
StrengthPact
When
        map is loaded and initialized
IF
        ( single actor: PC0 ) has the item Pact of Strength
DO
        Apply a Status Effect of ( Killing Hands ) of Innate type and identifier () to ( single actor: PC0 ) for (-1) rounds
 ```

```oddl
GreaterSpeedPact
When
        map is loaded and initialized
IF
        ( single actor: PC0 ) has the item Greater Pact of Haste
DO
        set ( single actor: PC0 ) to run speed Superspeed
 ```

```oddl
LesserSpeedPact
When
        map is loaded and initialized
IF
        ( single actor: PC0 ) has the item Lesser Pact of Haste
DO
        set ( single actor: PC0 ) to run speed Sprint
 ```

```oddl
HealthPact
When
        Game Event HealthPact
        combat enters a new round in dimension default
IF
        ( single actor: PC0 ) has the item Greater Pact of Health
        PC0 's current HP is greater than 1
        PC0 's current HP is less than (( PC0 's current Body ) * 10 )
DO
        Heal g:HealthPact HP damage on ( single actor: PC0 ) with a floatie
        send out the Game Event HealthPact
 ```

gotcha?? the trigger does not account for cyberware or body training (see below)

# Training


```oddl
Body Training
When
        map is loaded and initialized
IF
        g:FitnessTraining is greater than 0
DO
        (int) g:Main_Health = ( PC0 's current HP )
        Apply a Status Effect of ( g:FitnessTraining  body ) of Buff type and identifier (Fitness Training) to ( single actor: PC0 ) for (-1) rounds
        set HP of ( single actor: PC0 ) to g:Main_Health
```