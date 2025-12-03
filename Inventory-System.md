# InventoryWidg Widget
This widget shows which items the player has picked up. There are four transparent boxes. When the player picks up an item, it will appear in one of those boxes.

Inventory items are interactable objects:
* The item's ActionName should be set to "Pick up"
* Interacting with the item should set its corresponding variable in the BP_FPMovementPlayer blueprint to true
* The object is destroyed after interaction


## Invalid Interactions
If the player tries to interact with an item but lacks the necessary item in their inventory, the InventoryWidg's "You do not have that item" warning should appear. The BP_FPMovementPlayer blueprint has two variables for this:
* NoItemWarning (Boolean): set this to true
* NeedItemName (string): set this to the name of the missing item (lowercase)

You can also play a sound when the invalid interaction happens. After two seconds, set NoItemWarning to false and NeedItemName to null.