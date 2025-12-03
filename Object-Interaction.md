# Interactable Objects
To make an interactable object, do the following steps:
* Create a child blueprint class from the Interactable blueprint (found in Content/Inventory folder)
* Add a Box or Sphere Collision component to the new blueprint
* Change the Collision component's collision preset to custom
* In Collision Responses, set all of them to Ignore except for Interact, which should be set to Block

Children of the Interactable class have three variables:
* SingleInteraction (Boolean): This variable represents whether or not the object can only be interacted with once.
* CanInteract (Boolean): This variable represents whether or not the object can be interacted with.
* ActionName (string): This variable is set to the name of the action performed by interacting with the object (e.g. a door's ActionName is set to "Open")


# InteractPrompt Widget
This widget will appear when the player is in interaction range and facing an interactable object with the object's ActionName. See the BP_FPMovementPlayer blueprint for more details.