## Common GM Commands
A complete command reference can be found in the docs at https://docs.eqemu.io/server/operation/in-game-command-reference/


Generally when you are configuring characters that you are manually copying over from another server, you should *first target that player*.  The commands you use below that set values on the player require that they are first selected in your target window.

## Set Character Level
Use the `level` command and provide the desired level.
```
#level 51
```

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

Since there are literally thousands of spells in the game, there is no reference in the docs.  You should instead [use your server's database](https://eqarchives.com/peqphpeditor/index.php?editor=spells) or look them up interactively in-game.  To scribe individual spells, you have to first look up their **spell id**.  Please note that these id's are different from the **item id** that pertains to the spell scroll that a player would use to scribe the spell into their spell book.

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