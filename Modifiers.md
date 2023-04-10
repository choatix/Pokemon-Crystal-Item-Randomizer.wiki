
A listing of all available modifiers. Please ask for any more in-depth information; should it need any documentation.

Please note; as of the latest versions, modifiers are sorted into folders. A future release will include a favourite modifiers interface, allowing any you add frequently to be more easily reachable. However, the modifier folders give a general gist.

After selecting a settings file/mode, you can manually add as many modifiers as you like. You can select multiple at once if preferred. Some modifiers cannot be used together, based on their definitions. These normally act with opposing behaviour, such as the accessing Red methods, Bike logic, etc.

Please note: the patches in the 'Auto' folder are not described. These are automatically loaded when using Warps mode, depending on the settings provided from the warp rando. These are automatically, detected, as expected based on the name. Loading these into a rom will affect logic by removing various requirements.

# Ban Locations
## Overview
Use modifiers in this folder to remove locations you do not wish to visit within your rom. This will mark the location as unreachable. Making your own of these is reasonable if required, but changes may be required to the code to support some edge cases or different names. Please note, some of the items in these locations may be outdated for more recently added items, as they define precise items instead of the full locations in some scenarios.

### Annoying Locations
Bans the Ho-Oh Chamber, Route 3, E4 Locked, Dragons Den and TM on Route 27
### Mildly Inconvenient Locations
Bans all items within Annoying Locations, as well as Elms Lab items, Route 25 Guantlet items, Cianwood Pharmacy item and Soft Sand Girls.
### Nasty Locations
Limited subset; Ho-Oh Chamber, E4 Locations, Route 3 and Route 25.
### Fast
With the intent of a faster game, bans Ecruteak City, and therefore north Johto, Cerulean City, Route 3, SS Aqua, E4, Cinnabar, Routes 26 & 27 and Rocket Invasion.
### Ignore Cherrygrove Mart
Excludes Cherrygrove Mart from randomisation, keeping its usual stock.
### No E4
Elite Four not required.
### No Ho-Oh Chamber
Ho-Oh Chamber not required.
### No Ruins of Alph
Prevent needing the player to do any Ruins of Alph chambers.
### No Smoke Ball
Developer hates working with the underground switch rooms, so option to remove item from being required.
### No Whirl Islands
Whirl Island items not required.



# Behavioural
## Overview
Changes the behaviour of various actions within the game. These rarely affect the logic for completing a seed but are to do with other various tweaks. 
## Director Door
Upon talking to the director in the basement, behaviour is such that the gate will open upon receiving the main item. However, with this modifier, the gate will open even if the player does not yet have 7 badges.

## Don't Replace Good Items
Two uses. One is to be able to add items into the pool with additional items not included in the shuffle. This works by replacing other items, so this prevents overwriting any good items. Secondary use prevents shuffling items when affected by RandomizeUnaffectedItems.

## Enable Patches without Logic
Various patches can affect some game modes by patching vanilla behaviour. Enable this to keep those patches which can otherwise only be included by including those items in logic. This applies daily event patches for all daily items, the Bug Catching Contest and shop availability.

## Prevent Write Rock Smash
UPR provides the option to shuffle the TM08 which is usually Rock Smash. There is logic to keep this as Rock Smash, else other roms will potentially break when given the wrong settings. If you wish to use this, use at your own risk. Recommended for KIR where Rock Smash is not required, allowing another useful offensive move in the TM Pool.

## Progressive Rods
You will always get rods in the progressive order - Old, then Good, then Super.

## Randomize Unaffected Items
UPR has the ability to shuffle items with configuration made by the player. This modifier does this without UPR involvement, but also means all items that can be shuffled in on Maximum will be randomised. These items will never affect logic or progression at all. In the future, this may be the default and more configurable to remove the 'All' elements with this.

## Remove Cut Tree in Ilex
Remove the tree in Ilex forest, reducing the early cut / Squirtbottle which would otherwise always be required in seeds.

## Remove Dark Caves
Patch out the requirements to use Flash within caves shrouded in darkness. This will remove the logic for Zephyr Badge and HM05 for all of the dark caves, however Flash is still required for Flash Chamber. 

## Remove Flash Logic
Remove the requirements for Zephyr Badge and HM05 for all dark caves. Remove Dark Caves patches the caves to no longer by dark and auto-applies this functionality. This is intended for nightmare purposes, enforcing the player to potentially play through the dark caves. This modifier is auto-applied when using Warps.

## Shuffle Gen 6/7 EXP Share
The EXP Share items speedchoice provides normally is limited to the item given by Mr Pokemon, or always enabled. If using a different setting in Speedchoice, replace the standard Gen 2 EXP Share with the Key item required for Gen 6 / 7 experience, otherwise functionality will not work. Note, if used with the wrong setting, the item will not function correctly.

## Unsafe Plando Mode
Plando mode allows you to define item locations, but will enforce logic on the provided location. Use at your own risk, as sometimes Plando logic can take a long time to generate a successful seed.

## Warps
Enables warp logic. Recommended to use the Warps pack rather than this modifier, however.




