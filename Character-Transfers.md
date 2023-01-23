## Common GM Commands
A complete command reference can be found in the docs at https://docs.eqemu.io/server/operation/in-game-command-reference/


Generally when you are configuring characters that you are manually copying over from another server, you should *first target that player*.  The commands you use below that set values on the player require that they are first selected in your target window.

## Set Character Level
Use the `level` command and provide the desired level.
```
#level 51
```

## Set Character Experience
I am still learning how to do this efficiently, but there is an upper cap on how much experience you can provide at one time.  I think the max value is something on the order of `99 999 999`, but you'll have to experiment after referencing the experience chart in the docs at https://docs.eqemu.io/server/player/experience-by-level/ .

```
#setexp 99999999
```
The system I have found to work for me is to get the percentage into the level from the player, and then set myself to that level and bump up my own experience until I have a count of how many times I need to run a button with a macro using the command shown above.

## Configure Skills
The EQEMU docs provide a [full skill id list](https://docs.eqemu.io/server/player/skills/) that you can reference, however it can also be looked up interactively in-game. If you plan to configure more than one character, it is generally faster to create button macros that run these commands 4 or 5 at a time so you can reuse settings you have to type frequently.

### Quick Max
If you just want to quickly max a character's skills for testing, you can use the `#maxskills` command.
```
#maxskills
```

### Manual Method - Setting Values
You can use the [skill list](https://docs.eqemu.io/server/player/skills/) linked at the beginning of this section, or look it up interactively.

Use `#findskill` to find the id of a skill, and `#setskill` to set it.
```
#findskill 1H Blunt
```
This will return a list of matching skills if any.
```
#setskill 0 200
```
This sets skill with id "0" to a value of "200".

## Scribing Spells
There is no easy way to exclude out-of-era spells without likely additional database / code exclusions, however you can scribe all spells in a certain level range, and then manually scribe spells as well.  This has generally worked well when transferring over L50+ characters.  
```
#scribespells 50 1
```
The `#scribespells` command takes as its arguments the **max** and **min** levels for which you wish to scribe spells of a target.

Since there are literally thousands of spells in the game, there is no reference in the docs.  You should instead [use your server's database](https://eqarchives.com/peqphpeditor/index.php?editor=spells) and search by spell name, or look them up interactively in-game.

To scribe individual spells, you have to first look up their **spell id**.  Please note that these id's are different from the **item id** that pertains to the spell scroll that a player would use to scribe the spell into their spell book.

To scribe a spell, you first lookup the spell id:
```
#findspell Superior Healing
```
Then you scribe the spell using the **spell id** (not the item id of the scroll):
```
#scribespell 9
```
Also note that there are often multiple versions of a spell if they were updated over the years and your server's database supports it.  Generally the lower id's appeared first in the historical timeline, so if you are on a server in the classic era (Original, Kunark, Velious), you want to pick the lowest id of the spell.

## Configure Languages
Languages are also set by id according to the following reference: https://docs.eqemu.io/server/player/languages/

You can set a target player's language using the `#setlanguage` command:
```
#setlanguage 0 100
```
This command takes two arguments - the first value is the **language id**, and the second value is the s**kill level** desired.

## Items

### Find Item

Usually when transferring characters, you'll ask them for a copy of their `/outputfile inventory` dump from the other server.  This file will contain a listing by inventory slot and item id of all of their gear (worn, inventory, bank, and shared).  If you have this, you don't need to do any item id lookups.  

If you need to do an item id lookup, use the `#finditem` command.
```
#finditem Journeyman Boots
```
This command should return a list of options in your chat window that match the search terms.  In this case, you are looking for the item id matching "2300".

### Quick Gear Up
Similar to maxxing skills, there is also a convenient macro command that will set up a character with best-in-slot items if your intent is just to test something.

Target the character and use the `#gearup` command.  This will usually give you a follow-up menu option in the chat window to select an expansion of BIS items from the expansions that are currently permitted on the server.
```
#gearup
```

To summon items individually, you can summon an item to the GM's mouse cursor, or the target player's mouse cursor.

### Summon Item
The `#summonitem` command will summon an item with the provided item id to the GM character's mouse cursor.  This is often useful if you need to summon items and put them in a bag, or verify what you are summoning and are concerned about typo'ing item id's.
```
#summonitem 2300
```
The following command summons Journeyman Boots (id: 2300) to the GM's mouse cursor.

### Give Item
The alternative that will put an item on a target player's cursor is the `#giveitem` command.  In the ROF2 client, you can place a large queue of items in the character's cursor.  I have not tested whether there is an upper limit.  These will come off the character's cursor in the reverse order they were put on (FILO - First in, last out).
```
#giveitem 2300
```
The following command places Journeyman Boots (id: 2300) on the target character's cursor.

### Remove Item
Sometimes you typo when typing the hundredth `#giveitem` command (or you have to pry an item from a player's hand - maybe they ninja looted?). If you need to remove an item, you can use the `#removeitem` or `#nukeitem` command:
```
#removeitem 2300
```
The command above will remove Journeyman Boots from the player's inventory if it exists.  _Note that this will not work if the item is still on the player's cursor._