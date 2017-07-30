Dialogs can be inherited/learned between NPCs if they come in contact with one another in their travels.

### dialogs.dat
Additional properties are included in dialogs to make this system work.
* importance (required, 1 to 5 integer scale): weight of information, likelihood that the NPC will learn or forget (more important information is harder to learn, so it travels slower, but much harder to forget). Ex: info about a dungeon location or core game mechanic is very important (4-5), as is core information about a character's personality (4-5)
* inheritance (0 to 2 integer scale, with 0 meaning can't inherit and 1 being it's possible but not as likely as 2 - 0 assumed if not present): ability for information to be learned by other NPCs, Ex: core info about an NPC shouldn't be inherited by others (0), but info about the world should spread freely (2), and lesser known information might spread (1).
* var_require (optional, save game variable): save variable that must be true or of a certain value in order for the dialog to be heard. Ex: check and see if it's raining before commenting about the weather.
* var_exclude (optional, save game variable): save variable that if true or of a certain value will prevent the dialog from being heard. Ex: a sidequest must be completed before an NPC comments about it or gives further information.

### dialog_box.lua
This script parses the requested dialog, as well as any properties (including the ones above) and displays the dialog on the screen. It can also pass the properties to any other script that requests them.

### generic_npc.lua
This script contains routines that handle dialogs when two NPCs meet. This includes parsing both NPC's dialogs (from save game variables), selecting one dialog that's applicable based on their properties (called via dialog_box.lua), and adding this dialog to the other NPC's dialog list. The NPCs then resume their normal routine until they potentially meet again (after a communication timeout to prevent piling up).