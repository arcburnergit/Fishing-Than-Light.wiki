# FTL: Fishier Than Light
## Modders Wiki

Alright, in order to add a new fish there are a few things that need to be added to make it work.

## Part 1 The Blueprint

First you need a blueprint, In FTL Fishing blueprints look like this:
```xml
<weaponBlueprint name="FISH_FOOD_RAD_1">
	<type>BEAM</type>
	<flavorType>Fish</flavorType>
	<tip>tip_fish_food</tip>
	<title>Science Fish</title>
	<short>Science Fish</short>
	<desc>An science fish, when consumed gives a +5% health bonus to all crew</desc>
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
	<iconReplace>fishRAD1</iconReplace>
</weaponBlueprint>
```
The Important things to note; 
The weaponArt is set to an invisible sprite, this is so it doesn't look like you have fish strapped to the side of your ship.
We use iconReplace to set the icon in the menus.
Use some identifyable tag, it should always start with `FISH_FOOD_`, ideally then with your addon's tag in it, for example if I were adding an R&D fish I would name my fish id: `FISH_FOOD_RAD_1`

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

Outside of those lists you should create your own lists or create events which give your fish, see part 7.

## Part 4 Fish Glossary and Consumption

In order to add your fish to the fish glossary you have 2 options, either append the fish to an existing page in the glossary, or make a new page.
In order to append your fish to an existing page you just have to go.
```xml
<mod:findName type="event" name="STORAGE_CHECK_FISH_GLOSSARY_1">
  <mod-append:choice blue="false" req="fish_obtained_RAD_1" lvl="1">
    <text>FOUND    </text>
    <event>
      <text>1</text>
      <loadEvent>STORAGE_CHECK_FISH_GLOSSARY_1</loadEvent>
      <weapon name="FISH_FOOD_RAD_1"/>
    </event>
  </mod-append:choice>
  <mod-append:choice blue="true" req="fish_obtained_RAD_1" lvl="0" max_lvl="0">
    <text>NOT FOUND</text>
    <event>
      <text>1</text>
      <loadEvent>STORAGE_CHECK_FISH_GLOSSARY_1</loadEvent>
      <weapon name="FISH_FOOD_RAD_1"/>
    </event>
  </mod-append:choice>
</mod:findName>
```

If you want to add a new glossary page the process is very simple.
First you need to make an event for your new glossary.
```xml
<event name="STORAGE_CHECK_FISH_GLOSSARY_RAD">
  <text>You open the book up to the chapter on the R&D fish.</text>
  <choice blue="false" req="fish_obtained_RAD_1" lvl="1">
    <text>FOUND    </text>
    <event>
      <text>1</text>
      <loadEvent>STORAGE_CHECK_FISH_GLOSSARY_RAD</loadEvent>
      <weapon name="FISH_FOOD_RAD_1"/>
    </event>
  </choice>
  <choice blue="true" req="fish_obtained_RAD_1" lvl="0" max_lvl="0">
    <text>NOT FOUND</text>
    <event>
      <text>1</text>
      <loadEvent>STORAGE_CHECK_FISH_GLOSSARY_RAD</loadEvent>
      <weapon name="FISH_FOOD_RAD_1"/>
    </event>
  </choice>

  <choice>
    <text>Go back.</text>
    <event load="STORAGE_CHECK_FISH_GLOSSARY_LOAD"/>
  </choice>
  <choice>
    <text>Close the Glossary.</text>
    <event load="STORAGE_CHECK_FISHING_LOAD"/>
  </choice>
</event>
```
Then you just need to append the new page into the glossary like this
```xml
<mod:findName type="event" name="STORAGE_CHECK_FISH_GLOSSARY_1">
  <mod-append:choice blue="false" req="fish_obtained_RAD_1" lvl="1">
    <text>Turn to the chapter on R&D Fish.</text>
    <event load="STORAGE_CHECK_FISH_GLOSSARY_RAD"/>
  </mod-append:choice>
</mod:findName>
```

Now you need to make a way to use your fish, this is done by addending a new choice to `STORAGE_CHECK_FISHING_FOOD`.
Some fish you only want the user to consume once, and so you'll have to make a HS req to check that, however most fish can just be appended in this form:
```xml
<mod:findName type="event" name="STORAGE_CHECK_FISHING_FOOD">
  <mod-append:choice req="FISH_FOOD_RAD_1">
    <text>Cook the Science Fish. (+5% max health)</text>
    <event>
      <remove name="FISH_FOOD_RAD_1"/>
      <hiddenAug>FISH_AUG_RAD_1</hiddenAug>
      <event load="STORAGE_CHECK_FISHING_LOAD" />
    </event>
  </mod-append:choice>
</mod:findName>
```

## Part 5 Hyperspace.xml

Now there are a few important things you'll need to add to hyperspace.xml.
First you'll need a variable to keep track of when the fish is collected.
```xml
<events>
    <metaVariable name="fish_obtained_RAD_1" op="set" val="0"/>
</events>
```
**IMPORTANT** your variable name after the obtained_ should be identical to the fish name after the FOOD_, i.e. if I have a `FISH_FOOD_CHEESE_FISH12` then the variable should be `fish_obtained_CHEESE_FISH12`.

Next you'll need to make the achievements, again you can either append this to an existing achievment section for fish, or create a new section.
```xml
<mod:findLike type="achievements">
  <mod:findLike type="page">
    <mod:findLike type="section" text="Basic Fish">
      <mod-append:achievement name="FISH_CAUGHT_RAD_1">
        <name>Science Fish</name>
        <description>Catch a Science Fish.</description>
        <header>Fish Caught!</header>
        <icon>fishRAD1</icon>
        <variable name="fish_obtained_RAD_1" amount="1" />
	<multiDifficulty>false</multiDifficulty>
      </mod-append:achievement>
    </mod:findLike>
  </mod:findLike>
</mod:findLike>
```
or else
```xml
<achievements>
  <page>
    <section text="Science Fish" hidden="false">
      <achievement name="FISH_CAUGHT_RAD_1">
        <name>Science Fish</name>
        <description>Catch a Science Fish.</description>
        <header>Fish Caught!</header>
        <icon>fishRAD1</icon>
        <variable name="fish_obtained_RAD_1" amount="1" />
	<multiDifficulty>false</multiDifficulty>
      </achievement>
    </section>
  </page>
</achievements>
```

Finally you'll want to define what the fish augment does.
```xml
<augments>
  <aug name="FISH_AUG_RAD_1">
    <statBoosts>
      <statBoost name="maxHealth">
         <boostType>MULT</boostType>
         <amount>1.05</amount>
         <shipTarget>ALL</shipTarget>
         <crewTarget>ALLIES</crewTarget>
         <droneTarget>CREW</droneTarget>
         <priority>0</priority>
       </statBoost>
    </statBoosts>
  </aug>
</augments>
```

## Part 6 Fish Stat Tracking

Now an important feature to add is the ability for the player to see the number of times they've consumed your fish, in order to do so you'll want to append 5 choices to the corresponding event.
In this example the choices are being appended to the basic fish event.
```xml
<mod:findName type="event" name="STORAGE_CHECK_FISHING_STATS_1">
    <mod-append:choice blue="false" hidden="false" req="FISH_AUG_RAD_1" lvl="1" max_lvl="1">
        <text>1 Consumed</text>
        <event>
            <text>A</text>
            <loadEvent>STORAGE_CHECK_FISHING_STATS_4</loadEvent>
            <weapon name="FISH_FOOD_RAD_1"/>
        </event>
    </mod-append:choice>
    <mod-append:choice blue="false" hidden="false" req="FISH_AUG_RAD_1" lvl="2" max_lvl="2">
        <text>2 Consumed</text>
        <event>
            <text>A</text>
            <loadEvent>STORAGE_CHECK_FISHING_STATS_4</loadEvent>
            <weapon name="FISH_FOOD_TIBERIUM"/>
        </event>
    </mod-append:choice>
    <mod-append:choice blue="false" hidden="false" req="FISH_AUG_RAD_1" lvl="3" max_lvl="3">
        <text>3 Consumed</text>
        <event>
            <text>A</text>
            <loadEvent>STORAGE_CHECK_FISHING_STATS_4</loadEvent>
            <weapon name="FISH_FOOD_TIBERIUM"/>
        </event>
    </mod-append:choice>
    <mod-append:choice blue="false" hidden="false" req="FISH_AUG_RAD_1" lvl="4" max_lvl="4">
        <text>4 Consumed</text>
        <event>
            <text>A</text>
            <loadEvent>STORAGE_CHECK_FISHING_STATS_4</loadEvent>
            <weapon name="FISH_FOOD_RAD_1"/>
        </event>
    </mod-append:choice>
    <mod-append:choice blue="false" hidden="false" req="FISH_AUG_RAD_1" lvl="5">
        <text>5+ Consumed</text>
        <event>
            <text>A</text>
            <loadEvent>STORAGE_CHECK_FISHING_STATS_4</loadEvent>
            <weapon name="FISH_FOOD_RAD_1"/>
        </event>
    </mod-append:choice>
</mod:findName>
```

## Part 7 Fish Looting Events

Loot tables are done in the XML, specifically in `events_special_lightspeed.xml.append`.
We'll start with sectors, in order to determine which loot table a sector should use, the variable `fish_sector` should be set on the `SECTOR_ENTER` event. This allows the game to tell which sector you're in, and which loot table to use.
```xml
<mod:findName type="event" name="ENTER_ASTEROID">
  <mod-append:variable name="fish_sector" op="set" val="1"/>
</mod:findName>
```
currently numbers 0-15 are taken for 16 unique loot tables.

In order to add things to a loot table you'll need to find the corresponding loot table in `events_special_lightspeed.xml.append`
A loot table will look like this:
```xml
<event name="FISH_LEECH_3">
  <variable name="fish_caught" op="add" val="1"/>
  <loadEventList seeded="false" generate="false">
    <event load="FISH_SCRAP_3"/>
    <event load="FISH_SCRAP_3"/>
    <event load="FISH_LEECH_GIVE"/>
    <event load="FISH_RANDOM_3"/>
    <event load="FISH_RANDOM_3"/>
    <event load="FISH_RANDOM_3"/>
    <event load="FISH_RANDOM_3"/>
    <event load="FISH_CREW_1"/>
    <event load="FISH_WEAPON_1"/>
    <event load="FISH_FISHGUN"/>
  </loadEventList>
</event>
```
Then you'll just need to append a new event to the `loadEventList`.
The event can be pretty much anything you want.
```xml
<mod:findName type="event" name="FISH_LEECH_1">
  <mod:findLike type="loadEventList">
    <mod-append:event load="FISH_RANDOM_1"/>
  </mod:findLike>
</mod:findName>
```
