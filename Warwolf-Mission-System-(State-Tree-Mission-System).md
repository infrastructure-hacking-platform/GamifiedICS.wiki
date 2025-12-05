An advanced mission system based on state trees with various customization.<br>

**GamifiedICS's mission system utilizes Warwolf's "State Tree Mission System" from the FAB store:**<br>
(https://www.fab.com/listings/54c2af5c-823f-4cc8-956a-1bab14c86855)

**Official documentation can be found on the FAB page or here** --> (https://drive.google.com/file/d/15mNJySRAT_XJ88POisBHDrQ9tIPT3rd5/view)

## Asset Locations
**Content Browser**<br>
<img width="213" height="398" alt="image" src="https://github.com/user-attachments/assets/06c9d947-2bd0-4c3d-8da5-9e425f4f066b" />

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

Navigate to "Class Defaults" at the top & ensure that the the items under the "Warwolf Mission System" drop-down contains these exact things.<br>
<img width="594" height="389" alt="511721266-a2121f71-e3ac-44a7-914c-8ff802fc5847" src="https://github.com/user-attachments/assets/162e15ae-b039-47bb-97a6-a25b8a2b9253" /><br>

**Warwolf Mission Example Content**<br>
Found here--> (../Engine/Plugins/WarwolfMissionSystem/ExampleContent)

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

## Gameplay Tags<br>
Within the plugin's documentation, the asset is noted to frequently use “Gameplay Tags” to utilize the state trees.<br>
<img width="373" height="365" alt="511714122-7c901eb2-b5ff-4c4a-b44b-fed0947930a0" src="https://github.com/user-attachments/assets/e1195d93-43e5-444e-be0a-96adb0bc634e" /><br>

To find these, head to the “Project Settings”<br>
<img width="255" height="345" alt="511714310-60218935-6712-4b77-a9bb-ed2d48304a80" src="https://github.com/user-attachments/assets/d0dac63b-bef1-4610-ba8d-2bf209ff3526" />

Navigate to “GameplayTags”<br>
<img width="255" height="345" alt="511714310-60218935-6712-4b77-a9bb-ed2d48304a80" src="https://github.com/user-attachments/assets/882e9a3d-0231-4c2c-8926-55325febb566" />


Within the settings, navigate to “Manage Gameplay Tags…” as shown above.<br>
<img width="624" height="447" alt="511714427-5cf231ef-f10c-4781-8c9d-d036bb3da770" src="https://github.com/user-attachments/assets/ed73316f-d05d-4be9-bfe8-6767a905cb84" />

Here are where the mission tags are located.<br>
<img width="804" height="162" alt="511714777-3894b592-a567-4f8e-a33a-78500da6c33c" src="https://github.com/user-attachments/assets/9c930d4f-7f32-43b3-9972-2acfb61b472d" />

Inside are the game tags used for the example mission (provided by the plugin) & the ones used for GamifiedICS.<br>
<img width="805" height="403" alt="511714731-1c153373-b4ec-4d1a-a40c-e9425ceb6c94" src="https://github.com/user-attachments/assets/3c5d83b1-3798-4eb6-b0c9-f0c99e2b4f77" />

If you click the green “+” sign at the top left...<br>
Here you can add your tags into a source .ini file (GamifiedICS uses the default one shown above).<br>
Note that these are case sensitive & must be typed the way that is shown in the above image.<br>
<img width="802" height="142" alt="511715058-92fa2818-a75a-4b56-b220-49d6aa4cde4c" src="https://github.com/user-attachments/assets/666f13e0-a79b-47a7-b455-3fb3d87cd175" />

To delete a tag, simply right-click one you don't want and select "Delete Tag."<br>
<img width="793" height="193" alt="511715296-205546e2-c833-4027-ab7b-538ff3af1ded" src="https://github.com/user-attachments/assets/249d9b92-72c4-44b0-bb12-c0a79223ea98" />


## Mission State Trees<br>
The entire mission/objective system uses Mission State Trees (MSTs) to construct the logic behind the HUD story elements.

The "_GameMissions" folder are where the MSTs are located. The yellow one is the MST itself & the pinkish-red one holds the MST's data.<br>
<img width="807" height="279" alt="511716299-b75c3a3d-39b0-4a2c-ad0c-b40249e009d4" src="https://github.com/user-attachments/assets/aa7a3c5b-0e8a-45c6-aac4-b6dfad3b758b" />

**Inside "MST_GamifiedICS"**<br>
<img width="982" height="772" alt="511716785-87ab26db-3cbe-4d8a-b19e-47449a319232" src="https://github.com/user-attachments/assets/b9f8b4b0-d1ca-43c9-99d5-e7e2e62b0148" /><br>
This is the mission state tree, with each color coded rectangle being a "state" that contains some properties for the system to perform.
Image

The "Asset Details" are on the left-hand side, which the corresponding Data Asset may be applied to and any other parameters or variables can be set up globally for the entire state tree.<br>
<img width="435" height="544" alt="511717712-0b139a22-bd92-4a44-bada-32cf685e8bae" src="https://github.com/user-attachments/assets/7804dc04-1172-4953-9518-8d88b5c79d7f" />

Clicking a state will open a details panel on the right-hand side. Here is where various options are displayed & where system event logic is applied.<br>
<img width="538" height="953" alt="511717126-570e0205-e39f-4fc0-9e8b-73b5bc7950bd" src="https://github.com/user-attachments/assets/d40c7d9d-922a-46c7-9d15-b97b4a6250b1" /><br>
Much of the available settings are self-explanatory & covered in the Plugin's documentation, so I'll focus on the "Mission01" MST to showcase some potentially confusing parts of the system.

**Inside "MST_Mission01"**<br>
<img width="856" height="762" alt="511717679-6d52fd4c-9b8f-49cf-bfac-1bee6ab66c5a" src="https://github.com/user-attachments/assets/915bc16c-b2da-4caf-b13e-6753acb02b5d" /><br>
This is what some of the "EV Charger's" mission state tree looks like.

Looking at the "Objective Start" state tasks, "Show Objective on HUD" is for the HUD elements in the top-left corner & "Toast Mission Task" is for the one in the center of the screen. Both of these must be linked to the Data Asset (as shown with "Parameters.MissionData") & for the former's "Objective Widget Guid" component (Parameter.ObjectiveWidgetGuid). The status of the state tree is set to "Not Finished" in the background.<br>
<img width="608" height="332" alt="511718033-87a726c9-10b8-4188-8aa8-e2ad57a4f1a3" src="https://github.com/user-attachments/assets/c7f475de-f78f-4b1c-af35-1c560efca3f9" /><br>
<img width="1209" height="637" alt="511718202-331cafdd-12de-4a3a-9a70-f467223cacf9" src="https://github.com/user-attachments/assets/7655cb78-390a-4fb9-8b2c-ffb61fb7b7d0" />


Now inside the "GoToRefuelStation" state, "Activate All Actors/Markers with Tags" are tasks that searches the entire game project for the specific gameplay tag you set onto an asset in-game. Also note that the "Show Sub-Objective on HUD" text shows up below the main Mission objective.<br>
<img width="608" height="421" alt="511719260-e739f9db-399a-4606-83da-1e70d6e44b7d" src="https://github.com/user-attachments/assets/f4cf7531-2d9a-48d2-ab80-675cf2bf8762" /><br>
<img width="1920" height="1080" alt="511718853-7fe4f511-bb7d-40e6-ac51-a77aeb96b791" src="https://github.com/user-attachments/assets/6294db23-4220-4ad1-85f5-632bbc1629f5" /><br>
<img width="1207" height="633" alt="511719501-f8e1ed70-e8b5-4775-8bf7-fbe262ebe984" src="https://github.com/user-attachments/assets/0566af5b-6a3a-4a3e-9bb2-e1572ab77c3f" /><br>
Here you can see the specific assets the MST is referencing when searching for the tags (The trigger boxes & the marker above the station).

<img width="591" height="263" alt="511719769-27e6bea2-471c-4005-a013-4b088052a22c" src="https://github.com/user-attachments/assets/1b2ec76d-8275-4e63-9417-c8280ad79525" /><br>
<img width="590" height="266" alt="511719624-2ddf6d7a-239f-4532-90a9-33bb21861445" src="https://github.com/user-attachments/assets/3ec7b6d2-6d71-4ca8-980b-71b34fea5de9" /><br>
For every asset you want to be seen by the mission system, they require a "Tag Component" or "WarwolfMissionTag" (either works) to be applied to the asset's components. They can be applied using the "+ Add" button shown in the image & searching for it. Also, under the "Warwolf Mission System" drop-down, put in the desired tag that the mission system is looking for so it can actually see it.

If you want to send an event tag to the mission system (say for trigger box events), navigate to the asset's "Details" panel and place the needed tag as shown above. The origin text is more so developers know what asset is sending the message.<br>
<img width="591" height="479" alt="511720245-9f3017af-cfac-4ca1-810f-edc3357105d5" src="https://github.com/user-attachments/assets/c342e2a5-f20c-4aa8-b19e-367857151998" />

***Disclaimer:** This is only available on the provided blueprint trigger boxes used on the refuel station & success triggers, so just copy/paste & rename the assets in the "Blueprints" folder under "_GameMissions" if more specialized variants are required with different logic.

For non-trigger box assets, to send a mission event to the mission system just add this base function within their blueprint.
(This is from the "Cybertruck" pawn asset blueprint, but can be hand constructed as well)<br>
<img width="1488" height="422" alt="511722110-ee8b427d-5ed7-4203-b2eb-24b8183770ab" src="https://github.com/user-attachments/assets/5f08d2ce-1d25-460a-9b3d-0d054e999bd2" />

***Note:**
* The "Cast to BP_WarwolfPS" node shown above should've been replaced with "Cast to BP_GamifiedICS_PS" for other assets like the Bluetooth USB & the Laptop.
* This was done due to required boolean values within the user's Player State getting erased on each developer's personal device, since plugin assets always start with their default values when being launched for the first time on individual devices.
* By having a newly created Player State blueprint (saved within "FPMovement/Player/Blueprints") all the necessary boolean values for missions should carry over to other developer's devices without any issues of resetting.
* If your going to copy/paste the above function from an asset that contains it, use the one that casts to "BP_GamifiedICS_PS" as this is the one that holds the boolean values needed for mission progression.

**Inside "DA_GamifiedICS"**<br>
<img width="1279" height="316" alt="511716509-f5949aa8-3e9b-4ba8-b44e-a0f70ee62790" src="https://github.com/user-attachments/assets/32baea92-06e4-457b-b24c-bebb8279a4ac" /><br>
As a side-note, here is the Data Asset for the GamifiedICS missions. It contains the name of the mission (which appears on toasts), a mission description (for developers eyes only; Isn't used anywhere), the mission tag (to allow the mission system to find it), the linked MST asset, and a drop-down which determines what kind of data asset it is.


