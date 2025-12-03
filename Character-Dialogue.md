# Agent H Voice Lines
Agent H's dialogue is handled by the DialogueText widget located in the Content/Dialogue folder. He is currently the only character who uses it.

The widget consists of two textboxes: the Character box and the Dialogue box. The Character box displays the name of the character speaking. The Dialogue box shows their dialogue.

In the graph, there are events for each time Agent H speaks. The events are triggered by other blueprints when needed. Each event consists of the following steps:
* Set the Visible variable to true
* Set character name
* Play the "Modern4" sound (to represent the start of a call)
* Play the voice line
* Set the Dialogue variable to the character's dialogue
* Delay for the duration of the voice line
* Set Visible to false
* Play the "Modern3" sound (to represent the end of a call)

Some dialogue events may trigger events from other blueprints when finished.

To create Agent H's voice lines, I used the TTS program called Luvvoice. I used the Christopher voice with the volume set to +50% and pitch set to -50.



# NPC dialogue
For NPCs to have dialogue, they must have the DialogueBuilder component added to their blueprints. More details can be found on the DialogueBuilder blueprint (located in the Content/Dialogue folder) and NPC blueprints Alice, Bob, Trent, or TargetNPC (located in Content/EVMission folder).