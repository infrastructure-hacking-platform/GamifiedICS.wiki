A light weight GPU-powered mini-map/world map system.<br>
**Official Documentation for more in-depth details**--> (https://www.fab.com/listings/0db9a37f-5c36-46ac-92af-5fc514e0a88d)

(The following information assumes you are already inside an Unreal Engine game project that contains this asset)

## Asset Locations (Within GamifiedICS)
**Outliner**<br>
<img width="577" height="125" alt="image" src="https://github.com/user-attachments/assets/6a874484-4ba4-4c83-9ece-5fde8a5c53e5" />

**Content Browser**<br>
<img width="208" height="362" alt="image" src="https://github.com/user-attachments/assets/bb4b5836-57f7-4bc9-955b-38b467d218eb" />


## How it Works
- The system utilizes multiple “SceneCapture2D” assets to capture real time data of environment objects (map assets)
- Within the official documentation, it is noted that _**tags**_ are mandatory for objects needed to be captured by a specific scene capture camera
- These tags are arbitrary written and can be applied onto practically any object in the environment (Not to be confused with "Gameplay Tags" for the Mission System)
- Objects sharing the same tag as a scene capture camera can be seen by said camera, and be used to update the mini-map/big map accordingly
- Markers can be used to show certain objects on the minimap / big map (Asset's demo level showcases this & is mentioned in the official doc)

To find where to apply tags, navigate within a selected object’s “Details” section, go to the “Actor” tab, then under the “Advance” drop-down menu, find the “Tags” drop-down.<br>
<img width="499" height="742" alt="image" src="https://github.com/user-attachments/assets/42520744-d420-4cf4-8e6c-5c966217b9af" />
<-- The tag is applied here

To find the assigned tag of a specific scene capture camera, navigate to "BP_MainMapManager" in the project's Outliner.
In the "Details" tab, open the "UMS" drop-down, then the "Map Data" drop-down, and any of the index values are where the scene captures are stored with their respective tag.<br>
<img width="592" height="572" alt="image" src="https://github.com/user-attachments/assets/2eab1f50-4fc5-4700-b0bf-242f7261a597" />


## Making Sub-maps
Making a new map area within the world map is relatively simple.<br>
First, some need to knows (Using an example project):

_**To Adjust Map Topography Structure**_<br>
Using the world map “BP_MainMapManager”, adjusting the height transform (Blue Value) determines the landscape structure on both the mini-map & big map.

<img width="470" height="163" alt="image" src="https://github.com/user-attachments/assets/decea194-a277-4b76-86ad-627112655530" /><br>
<img width="478" height="110" alt="image" src="https://github.com/user-attachments/assets/e0fee9c7-0a19-4b2d-84e7-c54199396a21" /><br>
<img width="626" height="298" alt="image" src="https://github.com/user-attachments/assets/e3048768-fa6d-473a-9ddb-07230c370316" />

**Big Map**<br>
<img width="492" height="494" alt="image" src="https://github.com/user-attachments/assets/c58d2840-eb74-4b29-933b-a6382f7c7170" />

**Mini-Map**<br>
<img width="493" height="493" alt="image" src="https://github.com/user-attachments/assets/0a3cc78b-9445-4d6a-a9d7-4e325eb761ce" />

_Height = 10000_<br>
<img width="626" height="317" alt="image" src="https://github.com/user-attachments/assets/fdf39b58-e3e2-4ced-a80a-75267eed290b" />

**Big Map**<br>
<img width="457" height="457" alt="image" src="https://github.com/user-attachments/assets/1c6127fb-8032-447f-a305-f35e9b11da9e" />

**Mini-Map**<br>
<img width="492" height="493" alt="image" src="https://github.com/user-attachments/assets/86005ebc-37b0-47ff-9d51-07dc75c8939c" />

_Height = 20000_<br>
<img width="625" height="333" alt="image" src="https://github.com/user-attachments/assets/51f32d71-c02e-4f97-b6e8-3bf18e1c4cf2" />

**Big Map**<br>
<img width="467" height="468" alt="image" src="https://github.com/user-attachments/assets/204cf58d-2a80-4960-9aec-40c7568189fa" />

**Mini-Map**<br>
<img width="494" height="494" alt="image" src="https://github.com/user-attachments/assets/81b54fdf-042a-480d-b1ac-796124f7eb4c" />

_**Every “SceneCapture” Component needs its own “Render Texture” (RT)**_<br>
“OpenAreaMapManager” (A copy of “BP_MainMapManager”) is the area map manager for the start area in a level called “OpenMap” (Shown below).<br>
<img width="482" height="373" alt="image" src="https://github.com/user-attachments/assets/6adc2a87-65c1-422f-b3fc-834a461f02a5" />
<img width="560" height="371" alt="image" src="https://github.com/user-attachments/assets/66e559b8-f512-499f-bc34-b802a9e53018" />

For the “SceneCapture2D_Structures” & “SceneCapture2D_Road2”, their Render Textures were created within the file path [../UltimateMapSystem/Texture/RT] (shown below)<br>
<img width="624" height="215" alt="image" src="https://github.com/user-attachments/assets/df51a0f5-7d42-4095-8b87-11afa5a85a88" /><br>
These specific RTs (“RT_roads1” & “RT_Structures”) were copied from the related default RT’s, renamed to their respective scene capture actors.<br>


To apply the RTs, navigate to a scene capture's “Details” tab, search “Scene Capture” in the search bar & within “Texture Target” change the RT to the needed one (As shown below).<br>
<img width="477" height="539" alt="image" src="https://github.com/user-attachments/assets/742f057c-e70a-4425-bbaa-d49431e1645c" /><br>
The reason for doing this is to separate the processes done by the editor when rendering different objects of certain areas using the map managers.


After doing the above, make a new Material Instance (MI) based on the “MM_Map” found at [../UltimateMapSystem/Material/MasterMaterial], this will be your new map used for the mini-map & big map.<br>
<img width="684" height="143" alt="image" src="https://github.com/user-attachments/assets/c101b45d-42d4-43d0-8af5-8fe323d91664" /><br>
**Ex:** “MI_StartRoom3” was the newly created MI for the OpenMap start room 
(I simply copy/paste “MI_StartRoom2” for this example [Highly recommended for simplicity])

Double clicking the newly created MI should take you to this screen. Here you can see on the right-hand side, within the “General” drop-down, the parent material is “MM_Map” 
(This was automatically done from the copy/paste).

Within the “Landscape” drop-down, the RT can be seen here with the copied floor texture.<br>
<img width="1133" height="648" alt="image" src="https://github.com/user-attachments/assets/040c33b6-82fe-459c-8244-1fb48deef89c" />


To use your custom ones, you first have to set up a few things.<br>
First, navigate to your map manager that you want to make a map for.<br>
<img width="483" height="377" alt="image" src="https://github.com/user-attachments/assets/0a914c34-c22f-41f4-9c6c-65a2bd7f43c8" />

Within the “Details” tab, under “UMS”, then “Map Data” (This should initially be empty unless you copied from the main map manager), add your SceneCapture as shown below & within “CaptureActorsOfTag”, make a tag you’ll assign to objects within the game that will be seen by the specified scene capture actor.<br>
<img width="430" height="449" alt="image" src="https://github.com/user-attachments/assets/b68b5cc4-1dc0-4732-bdc6-fe2599870e2d" />

Scrolling down a bit you’ll see “Map Layers”, if you copied from the main map manager these will already be set with the respective maps as shown below (Otherwise you’d have to manually set this up the same way).<br>
<img width="485" height="541" alt="image" src="https://github.com/user-attachments/assets/4df3248a-87e5-46b9-9df8-e8b89569ec14" />

A little further down, you can change the “Map Tag” for later marker usage. Other options here are explained within the official documentation.

Click “Capture” under “Default” to activate the map manager scene capturing (Don’t forget to tag your desired objects in-game).<br>
<img width="485" height="497" alt="image" src="https://github.com/user-attachments/assets/cb3b04b8-3263-4c50-861f-aba318b2a1b1" />

Your map MI from earlier should then be updated with all the tagged objects meant to be seen by their respective scene capture actors.<br>
<img width="751" height="433" alt="image" src="https://github.com/user-attachments/assets/cdd829f5-d6fa-4723-befa-a108b65eb272" /><br>
On the right hand side, there are various drop-downs relating to the main four layers provided by this asset. Simply change the RT’s to the desired ones, then save all changes to create the map.



