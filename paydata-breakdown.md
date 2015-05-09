#### Missing(?) trigger numbers
- 520d22b63363310828002811
- 5246343f336331ac1a003d74
- 52463c4c336331e4220061e2
- 52463c4e336331e4220061e3

### Door trigger layout
```fakeddl
door-panel(1)
	WHEN
		when <Door_panel(1)> is interacted with
	DO
		start conversation <Door_panel> with <Triggering> <Actor> <With> facing target
		<Enable> the Trigger <Door-Disable_test(1)>
		Send out the Game Event <Test>
		Set the (int) Variable <Shadowrun Unlimited-Door_ID> to <1>

Door-Break 1
	WHEN
		DoorBreak
	IF
		if <Shadowrun Unlimited-Door_ID> is <equal_to> <1>
	DO
		Send out the Game Event <Alarm>
		Set the <bool> Variable <Shadowrun Unlimited-Door_1_Open> to <true>

Door-Disable test (1)
	WHEN
		DoorPanelTest
	IF
		if <Shadowrun Unlimited-SkillTest> is <less_than_equal_to> <Shadowrun Unlimited-Custom_skill-Electronics>
	DO
		<disable> the Trigger <Door-Disable_test(1)>
		Displey text <You rolled a> at screen position < 0.25 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
		Displey text <Shadowrun Unlimited-SkillTest (as string)> at screen position < 0.29 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
		Set the <bool> Variable <Shadowrun Unlimited-Door_1_Open> to <true>
	ELSE
		<disable> the Trigger <Door-Disable_test(1)>
		Displey text <You rolled a> at screen position < 0.25 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
		Displey text <Shadowrun Unlimited-SkillTest (as string)> at screen position < 0.29 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
		Send out the Game Event <Alarm>
```

===

### Matrix paydata layout
```
System Data B-PayData
	When
		when <archived files (blue5)> is interacted with
	IF
		if <Shadowrun Unlimited-MatrixRunComplete> is <true>
	DO
		Send out the Game Event <Matrix Test>
		Send out the Game Event <MatrixData>
		set the (string) Variable (IC Location> to <DS 2>
		Modify the Heat of Dimension <New Dimesion 1> by <1>
		add <1> to SecurityTally
		cause <1> <ap> damage to <single actor triggering actor> <with> a floatie.

MatrixDataTest (PayData)
	When
		MatrixData
	IF
		if <Shadowrun Unlimited-SkillTest> <less than equal to> (Active actors current decking + Shadowrun Unlimited-DeckerTraining + Shadowrun Unlimited-ProgramRating-Browse )
	DO
		Play the sound <matrix GenericStart> with vlume of <1> and looping is <false>
		Send out the Game Event <PayDataStart>
		Displey text <You rolled a> at screen position < 0.25 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
		Displey text <Shadowrun Unlimited-SkillTest (as string)> at screen position < 0.29 0.17 > with the style <action text> and the color <0 1 0 0> for <4> seconds and fade for <3> seconds, delaying <0> seconds before displaying
	ELSE
		Send out the Game Event <MatrixTest>
		Send out the Game Event <MaskingTest>

PayData Start
	When
		PayDataStart
	IF
		if <Shadowrun Unlimited-Deck Storage FileCount> is <less than> <6>
	DO
		Send out the Game Event <RandomData>
		add <1> to <Shadowrun Unlimited-Deck Storage FileCount>
	ELSE
		Dispaly text (You can not have more than six PayData files in storage) over <triggering actor> with the style <GM Text> and the color <0 0 0 0> for <3> seconds and fade for <3> seconds, delaying <0> seconds before displaying

Random Data
	When
		Random Data
	DO
		set the (int) Variable <PayData> to (random int between <1> and <9>)
		Send out the Game Event <PayData>

Pay Data Storage Integrity (BLUE)
	When
		PayData
	IF
		If <Node Level> is <BLUE>
		If <Shadowrun Unlimited-Deck Storage Used> is <greater than equal to> (<Shadowrun Unlimited-Deck total Storage>-9)
	DO
		Dispaly text (Your deck storage is full. Better uinload some of your digital loot) of <last created persona> with the style <GM Text> and the color <0 0 0 0> for <3> seconds and fade for <3> seconds, delaying <0> seconds before displaying

Pay Data 1
	When
		PayData
	IF
		If <PayData> is equal to <1>
		If <Node Level> is <BLUE>
		If <Shadowrun Unlimited-Deck Storage Used> is <less than equal to> (<Shadowrun Unlimited-Deck total Storage>-10)
	DO
		Run <Pay Data 1 Integrity> <with> condition checking <without> current argumemts, and <wait> untili it finishes

Pay Data 1 Integrity
	IF
		If < Single Actor Player Character 0 > <does not have> the item <Pay Data 1>
	DO
		Add 10 to <Shadowrun Unlimited-Deck Storage Used>
		Add the item <Pay Data 1> to the inventory of < Single Actor Player Character 0 >
		Set Screen Label <storage capacity> to display progress with <storage capacity> using (<Shadowrun Unlimited-Deck Storage Used>/10) of (<Shadowrun Unlimited-Deck total Storage>/10)
	ELSE
		Run <Pay Data 2 Integrity> <with> condition checking <without> current argumemts, and <wait> until it finishes
```