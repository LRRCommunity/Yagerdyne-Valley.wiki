Characters can have dialogue lines for almost any situation. See the [reference files](https://github.com/LRRCommunity/Yagerdyne-Valley/tree/master/reference/Characters/Dialogue) for examples. (As we currently do not plan to make our NPCs dateable, this page will not cover courting/marriage dialogue.)

## Normal dialogue
An NPC's dialogue selection depends on a number of factors: the current season ("month"), the day of the month, the day of the week, the number of hearts the player has earned, and the current location. Not every combination is valid, however. Note that "location" in this context refers to a named map in the game (e.g., "Town" or "Mountain"), but in some cases a specific tile on the map can be referenced as well.

A few specific examples:
* The entry `"Mon": "Oh, hey. Taking a break from work?"` from Abigail's dialogue file can potentially be seen on any Monday, regardless of the season or location.
* `"fall_Fri": "Fall is a sad time of year for me...$s"` (Penny) can appear on any Friday during the fall. The `$s` special command tells the game to use Penny's "sad" portrait for this interaction.
* `"fall_Sun6": "There's nothing quite like a feast of wild mushrooms in the fall.$h"` (Linus) is used on Sundays in fall only if the player has earned 6 or more hearts. The command `$h` indicates use of the "happy" portrait.

### Entering a location
As a special case, an NPC may be given multiple possible lines to use when entering a named location. These are separated by forward-slashes, and the specific line shown is selected at random, with a 50% chance that nothing will be displayed. For example, when Pam enters the Saloon she may say one of the following:

    "Saloon_Entry": "Ah... Finally./I need a drink./Gus! Gimme the usual./Hey, I'm back!/Ooh boy, am I thirsty!/I'm parched!"

### Rainy days
Each character has one line to say when it's raining. This has a roughly 50% chance of appearing, but only if no more specific condition applies.

## Events
Most dialogue for cinematic events, such as Leah's woodsculpting side story, is contained in the event script along with movement, music, and other commands. Some event dialogue is present in characters' individual files, but it's unclear how this is determined. Further research will be necessary if we decide to include cinematics in the mod.