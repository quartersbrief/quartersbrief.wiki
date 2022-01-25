# General

**Modernizations** (called "modules" in game) present a variety of choices to improve a ship's characteristics. 

# File structure

|Property name|Type|Description|
|-------------|----|-----------|
|excludes|Array|Blacklist. An array of ship reference names that cannot equip this modernization, even if they are otherwise eligible.|
|ships|Array|Whitelist. An array of ship reference names that can equip this modernization, even if they are otherwise ineligible.|
|nation|Array|The list of nations whose ships can equip this modernization. If empty, all nations are eligible.|
|shiplevel|Array|The list of tiers whose ships can equip this modernization. If empty, all tiers are eligible.|
|shiptype|Array|The list of ship types (DD,BB,...) that can equip this modernization. If empty, all types are eligible.|
|slot|integer|The slot this modernization is equipped in. If -1, this modernization has been removed from the game.|
|modifiers|object|Key-value pairs describing how the modernization changes the ship's characteristics. It _appears_ that these are always factors.|

# Modifiers

From looking at different modernization files, it _appears_ that all modifiers are factors. Their names give some indication of the value being modified, but not sufficiently so to fully automate their processing. They do seem to follow a naming convention: 
- `GM` seems to always denote the main guns, 
- `GT` the torpedo tubes, 
- `GS` the secondary batteries, 
- `AA` the AA suite, 
- `PM` the magazines, 
- `AS` the air strikes, 
- `DC` the depth charges, 
- and `SG` the steering gear. 
There seems to be no two-letter combination for the engine, but modifiers that affect it do tend to start with the word "engine".