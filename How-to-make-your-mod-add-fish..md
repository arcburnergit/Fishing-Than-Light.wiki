# FTL: Fishier Than Light
## Modders Wiki

Alright, in order to add a new fish there are a few things that need to be added to make it work.

## Part 1 The Blueprint

First you need a blueprint, In FTL Fishing blueprints look like this:
```xml
<weaponBlueprint name="FISH_FOOD_1">
	<type>BEAM</type>
	<flavorType>Fish</flavorType>
	<tip>tip_fish_food</tip>
	<title>Orange Snapper</title>
	<short>Orange Snapper</short>
	<desc>A basic space fish, when consumed gives a +5% health bonus to all crew</desc>
	<tooltip>Fish</tooltip>
	<damage>0</damage>
	<sp>0</sp>
	<cooldown>-1</cooldown>
	<speed>0</speed>
	<length>0</length>
	<rarity>0</rarity>
	<power>0</power>
	<cost>20</cost>
	<image>beam_contact</image>
	<weaponArt>invisible</weaponArt>
	<iconReplace>fish1</iconReplace>
</weaponBlueprint>
```
The Important things to note; 
The weaponArt is set to an invisible sprite, this is so it doesn't look like you have fish strapped to the side of your ship.
We use iconReplace to set the icon in the menus.
Use some identifyable tag, ideally with your addon's tag in it, for example if I were adding an R&D fish I would name my fish id: `FISH_FOOD_RAD_1`

## Part 2 The Augment

Depending on the functionality of your fish, you will need an augment to tell the game when and how many times someone has consumed your fish.
```xml
<augBlueprint name="FISH_AUG_1">
	<title>fish</title>
	<desc>fish</desc>
	<cost>0</cost>
	<rarity>0</rarity>
	<stackable>true</stackable>
</augBlueprint>
```
You'll then need to define what the augment does in Hyperspace.xml.append, which we will cover later.

## Part 3 Blueprint Lists

In FTL Fishing there are 6 important blueprint lists for fish

`BLUELIST_FISH` tells the game what is a fish, all fish should go in this list.
```xml
<blueprintList name="BLUELIST_FISH">
</blueprintList>
```
`FISHLIST_GUNS` is for fish which should be given if a fish gun is rolled
```xml
<blueprintList name="FISHLIST_GUNS">
</blueprintList>
```
`FISHLIST_1` is for fish which should be given if a basic fish is rolled
```xml
<blueprintList name="FISHLIST_1">
</blueprintList>
```
`FISHLIST_2` is for fish which should be given if an uncommon fish is rolled
```xml
<blueprintList name="FISHLIST_2">
</blueprintList>
```
`FISHLIST_3` is for fish which should be given if a rarefish is rolled
```xml
<blueprintList name="FISHLIST_3">
</blueprintList>
```
`FISHLIST_LEG` is for fish which should be given if a legendary fish is rolled
```xml
<blueprintList name="FISHLIST_LEG">
</blueprintList>
```

Outside of those lists you should create your own lists or create events which give your fish, see the next part.

## Part 4 Fish Looting Events

