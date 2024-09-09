# Basics 

## Workflow
How the tool is intended to be used. Basic workflow:

1. Choose an **existing** game level on the map you want. This needs to be in level file format 15 onwards. To check which is what, see here: https://tcrf.net/Notes:Syndicate_Wars_(DOS)#Level_File_Versions
2. Add or remove Things from the top pane. While you can make new Peeps from scratch here, it makes more sense to clone existing ones and edit them. You must always have at least one Thing, or the level won't work. You also need at least one Peep in group 0 - the player group.
3. Edit Commands. There is no button to delete commands, you should just re-use the existing ones by changing their Next entry to cut off ones you don't need yet. On load unused commands are shown in grey, so these can be recycled without affecting anything in use in the level
4. Add any ground items to a level. These are not commonly used and it's a bit of a chore adding them at the moment, I hope to simplify them later. 
5. Adjust group relations. Click on the Group Relations button at the bottom left to adjust how groups should behave in relation to each other
6. Save the level. If you added or removed Things, press yet to the prompt to recalculate parent/child values for all Things.

Remember, if you're saving a new level, you must turn it into a proper full mission by making an entry in the missxxx.ini file, or you won't be able to play it.

## Group Relations

Clicking on the Group Relations button will show the window as above. What this window represents is the behaviour of the group numbered at the top of the window. Click on that gadget to change to another of the 32 groups (31 is the last, but 0 is the player group and should always be blank - but actually it is NOT on many levels). The rows of tick boxes indicate each of the 32 (0 - 31) groups in the game and how **this** group will react to them. There are four categories of behaviour:
* K on Sight - Kill on Sight - If this box is ticked then the current group will always enter combat if a member sees a member of the ticked group
* K Gun Out - Kill if Gun Out - If this box is ticked then the current group will enter combat with members of the ticked group if they are seen with a weapon drawn
* K if Armed - Kill if Armed - If this box is ticked then the current group will enter combat with members of the ticked group if they have a weapon in their inventory _at all_.
* Truce - If this box is ticked then the current group will never enter combat with members of the ticked group, even if they are accidentally shot or otherwise hurt by them. This is used to join up different groups of the same faction, e.g. all zealots will be truced.

### Guardians

At the bottom of the window is a set of 8 boxes with numbers in. These show show which other groups are guardians of _this_ group. What this means is the listed group will actively defend the current group in combat. If a member of the current group is attacked by a third group, the group listed here will react to that group as if they had been attacked themselves. Again this is used for members of the same faction (e.g. syndicate agents in different groups), but also inter-faction protection such as police protecting civilians.



