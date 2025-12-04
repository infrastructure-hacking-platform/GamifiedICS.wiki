# Ultimate Map System
A light weight GPU-powered mini-map/world map system.<br>
Official Documentation for more in-depth details--> (https://www.fab.com/listings/0db9a37f-5c36-46ac-92af-5fc514e0a88d)

(The following information assumes you are already inside the Unreal Engine game project)

## Asset Locations
**Outliner**<br>
<img width="577" height="125" alt="image" src="https://github.com/user-attachments/assets/6a874484-4ba4-4c83-9ece-5fde8a5c53e5" />

**Content Browser**<br>
<img width="208" height="362" alt="image" src="https://github.com/user-attachments/assets/bb4b5836-57f7-4bc9-955b-38b467d218eb" />


## How it Works
- The system utilizes multiple “SceneCapture2D” assets to capture real time data of environment objects (map assets).
- Within the official documentation, it is noted that _**tags**_ are mandatory for objects needed to be captured by a specific scene capture camera
- These tags are arbitrary written and can be applied onto practically any object in the environment (Not to be confused with "Gameplay Tags" for the Mission System).
- Objects sharing the same tag as a scene capture camera can be seen by said camera, and be used to update the mini-map/big map accordingly.

To find where to apply tags, navigate within a selected object’s “Details” section, go to the “Actor” tab, then under the “Advance” drop-down menu, find the “Tags” drop-down.<br>
<img width="499" height="742" alt="image" src="https://github.com/user-attachments/assets/42520744-d420-4cf4-8e6c-5c966217b9af" />
<-- The tag is applied here

To find the assigned tag of a specific scene capture camera, navigate to "BP_MainMapManager" in the project's Outliner.
In the "Details" tab, open the "UMS" drop-down, then the "Map Data" drop-down, and any of the index values are where the scene captures are stored with their respective tag.<br>
<img width="592" height="572" alt="image" src="https://github.com/user-attachments/assets/2eab1f50-4fc5-4700-b0bf-242f7261a597" />


