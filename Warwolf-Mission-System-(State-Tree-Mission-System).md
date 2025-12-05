An advanced mission system based on state trees with various customization.<br>

GamifiedICS's mission system utilizes Warwolf's "State Tree Mission System" from the FAB store:<br>
(https://www.fab.com/listings/54c2af5c-823f-4cc8-956a-1bab14c86855)

Plugin documentation can be found on the FAB page or here --> (https://drive.google.com/file/d/15mNJySRAT_XJ88POisBHDrQ9tIPT3rd5/view)


## Prerequisites
When inside the unreal editor, ensure that the “State Tree”, “Gameplay State Tree”, and "Warwolf Mission System" plugins are enabled in the project's plugins setting, as they are required for this plugin to work (As shown below).<br>
<img width="557" height="366" alt="511705648-fb93ebb4-e731-485c-a0f0-787405606f9b" src="https://github.com/user-attachments/assets/802e6497-e0ee-40f2-a502-5a951818d364" />
<img width="1253" height="517" alt="511705752-8bc78158-208b-4810-bf66-b07a802a522d" src="https://github.com/user-attachments/assets/29129458-a756-4dea-b686-bf91af856c51" />

If this popup appears after enabling the plugins, go ahead and restart the editor:<br>
<img width="896" height="71" alt="511712637-14ce0eab-b0c8-4723-9622-90ad98d9c3c5" src="https://github.com/user-attachments/assets/481d6b41-f232-43e9-87ca-1249eac9b9f7" />

### Debugging
There's a weird thing that happens where the text in some HUD elements doesn't display properly for anyone that just recently copied the repository onto their machine, so the following steps are to hopefully fix that:

Access the "City_Map" level asset found in "_GameMaps" & go to the "World Settings" in the right-hand side.<br>
<img width="585" height="416" alt="511721098-887a15e2-8e76-4de6-b34d-7aa3daa8c165" src="https://github.com/user-attachments/assets/d1f3b236-8ab4-4971-8777-1b287f862a25" /><br>
Scroll down until you find the "Game Mode" drop-down. Look for the HUD class "bphud" (with the folder-eye-glass icon) & it should take you to where the asset is in the Content Browser. Enter the blueprint.

Navigate to "Class Defaults" at the top & ensure that the the items under the "Warwolf Mission System" drop-down contains these exact things.
<img width="594" height="389" alt="511721266-a2121f71-e3ac-44a7-914c-8ff802fc5847" src="https://github.com/user-attachments/assets/162e15ae-b039-47bb-97a6-a25b8a2b9253" /><br>

## Setup (For Official Documentation Tutorial)
*Note: This section can be ignored if your not following the tutorial from the plugin's documentation. Although it is recommended in doing so to gain a better understanding of the workflow of this plugin.

_(The following are just some pointers to get the functions from the plugin's tutorial properly working.)_

The first function has “validated get” nodes. Here is how to set these up:<br>
<img width="249" height="478" alt="511713228-72f51cc6-f484-4168-a5ec-403923094bdd" src="https://github.com/user-attachments/assets/a94cb87f-3a87-4562-9622-4065724dc664" /><br>
Select your newly created variable (Selected Mission in this case) and drag it to an empty spot.

Then create a “Getter” node from the variable.<br>
<img width="431" height="279" alt="511713425-d55cbd55-9509-4108-a035-4fd51a307c4d" src="https://github.com/user-attachments/assets/6998160a-c265-40eb-987e-7bffe2c854eb" />

Which the variable then looks like this.<br>
<img width="293" height="193" alt="511713479-b7d80501-63e5-4c90-9231-18b512fadf63" src="https://github.com/user-attachments/assets/77f46921-a9c9-4711-ad65-c7fd754ec774" />

Right-click the node & select “Convert to Validated Get”.<br>
<img width="625" height="277" alt="511713714-dc4fa06f-4d6e-48cc-9b67-e14609d2bf03" src="https://github.com/user-attachments/assets/c0df15e4-257e-4cd4-96d0-d08156eba642" />

The node then should look like what’s in the documentation.<br>
*Note: This is similarly done for the “WarwolfMissionManager” variable found within the “Components” dropdown.<br>
<img width="386" height="290" alt="511713729-701c1772-21e4-4805-a79d-01e8ec82ddea" src="https://github.com/user-attachments/assets/10b15a8e-acf3-46d6-8d15-91c2b8a683ad" /><br>
<img width="383" height="197" alt="511713844-c8d3a634-fdc2-49c2-ad74-0bdf4045c72f" src="https://github.com/user-attachments/assets/f0d39aea-99f6-4162-93a8-7e5492bf9e59" /><br>
Getting the “Send Mission Event (Message)” node to appear can only happen after adding the “WarwolfMissionManager” variable shown in the tutorial.

## Gameplay Tags (In-progress)

## Mission State Trees (In-progress)


