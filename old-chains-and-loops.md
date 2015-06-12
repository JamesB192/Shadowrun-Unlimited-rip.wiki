### Pay Data
```fauxscript
$(map).on({ "PayDataStart":function(){
                if(g:deckStorageFileCount<6) {
                        g:deckStorageFileCount++;
                        throw(randomData);
                  } else {
                        system.displayText("You can not have more than six PayData files in storage"...)
                  }
          }, "randomData":function(){
                payData=rand(1,9);
                throw(payData);
          }, "payData":function(){
                if((nodeLevel=="BLUE")&&(g:Deck_Storage_Used > (g:Deck_total-Storage - 10))) {
                        system.displayText("Your deck storage is full. Better unload some of your digital loot"...)
                  } else {
                        switch(payData) {
                                case 1: payData1Integrity();
                               ...
                                case 9: payData9Integrity();
                          }
                  }
          }
  });

// last item of list calls first on fail
func payData1Integrity() {
        if(map.actors.PC0.hasItem("Pay Data BLUE 1")) {
                map.actors.PC0.recieveItem("Pay Data BLUE 1")
          } else {
                payData2Integrity();
          }
  }
````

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

### Pacts
all ifs run in parallel
```fauxscript
$(map).ready(func(){
        if(map.actors.PC0.hasItem("Gaes Pact")) {
                map.actors.PC0.magic+=g:gaesRating
          }
        if(map.actors.PC0.hasItem("pact of Strength")) {
                map.actors.PC0.statusBuff({"dur":-1,"innate":true,"desc":""
                        ,effects:["killingHands"]})
          }
        if(map.actors.PC0.hasItem("Lesser Pact of Haste")) {
                map.actors.PC0.runSpeed=sprint;
          }
        if(map.actors.PC0.hasItem("Greater Pact of Haste")) {
                map.actors.PC0.runSpeed=superSpeed;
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

### Not SRUish
mjjaso
```fauxscript
$(map).on("tai", func(){
        if((G:tai-month>4)&&(11>G:tai-month)) {
                g:tai-pflip=
          } else {
          }
  });
```