# Pacts

```oddl
Gaes Pact
When
        map is loaded and initialized
IF
        ( single actor: player character 0 ) has the item Gaes Pact
DO
        set Magic of ( single actor: player character 0 ) to ( ( player character 0 's base magic ) + Shadowrun Unlimited-Gaes Rating )
 ```

```oddl
StrengthPact
When
        map is loaded and initialized
IF
        ( single actor: player character 0 ) has the item Pact of Strength
DO
        Apply a Status Effect of ( Killing Hands ) of Innate type and identifier () to ( single actor: player character 0 ) for (-1) rounds
 ```

```oddl
GreaterSpeedPact
When
        map is loaded and initialized
IF
        ( single actor: player character 0 ) has the item Greater Pact of Haste
DO
        set ( single actor: player character 0 ) to run speed Superspeed
 ```

```oddl
LesserSpeedPact
When
        map is loaded and initialized
IF
        ( single actor: player character 0 ) has the item Lesser Pact of Haste
DO
        set ( single actor: player character 0 ) to run speed Sprint
 ```

```oddl
HealthPact
When
        Game Event HealthPact
        combat enters a new round in dimension default
IF
        ( single actor: player character 0 ) has the item Greater Pact of Health
        player character 0 's current HP is greater than 1
        player character 0 's current HP is less than (( player character 0 's current Body ) * 10 )
DO
        Heal Shadowrun Unlimited-HealthPact HP damage on ( single actor: player character 0 ) with a floatie
        send out the Game Event HealthPact
 ```

gotcha?? the trigger does not account for cyberware or body training (see below)

# Training

```oddl
Combat Training
When
        map is loaded and initialized
IF
        Shadowrun Unlimited-CombatTraining is greater than 0
DO
        Apply a Status Effect of ( Shadowrun Unlimited-CombatTraining  Close Combat ) of Buff type and identifier (Close Combat Training) to ( single actor: player character 0 ) for (-1) rounds
 ```

| trigger name | global variable | affected stat | floatie text |
|--------------|-----------------|---------------|--------------|
| Combat Training | CombatTraining | Close Combat | Close Combat Training |
| Decker Training | DeckerTraining | Decking | Decking Trainging |
| Drone Training | DroneTraining | Drone Control | Drone Control Training | 
| FireArms Training | FireArmsTraining | Ranged Combat | Firearms Training |
| Spell Training | SpellTraining | Spellcasting | Spellcraft Training |
| Summon Training | SummonTraining | Summoning | Summoning Training |


```oddl
Body Training
When
        map is loaded and initialized
IF
        Shadowrun Unlimited-FitnessTraining is greater than 0
DO
        set the (int) Variable Shadowrun Unlimited-Main Health to ( player character 0 's current HP )
        Apply a Status Effect of ( Shadowrun Unlimited-CombatTraining  Close Combat ) of Buff type and identifier (Close Combat Training) to ( single actor: player character 0 ) for (-1) rounds
        set HP of ( single actor: player character 0 ) to Shadowrun Unlimited-Main Health
```