A handy UI plugin that implements most of the essential menu systems in-game.

**Tutorials & Additional in-depth info**--> (https://www.fab.com/listings/a91f6e67-5c2d-46ef-926d-00a35525579c)<br>

**Official Documentation**--> Located within the Content Browser with the following folder path:<br>
"Engine/Plugins/Ui_Navigation_Content/Docs/UiNavDocs (Widget Blueprint)"

## Asset Locations
**Content Browser**<br>
<img width="215" height="396" alt="image" src="https://github.com/user-attachments/assets/946c7c67-29ee-47e6-b65e-35d990c75990" />

**Widget Blueprints**<br>
<img width="554" height="156" alt="image" src="https://github.com/user-attachments/assets/2fb64708-c8e5-4896-b24d-b783b15c40a9" />

## Setup
Assuming the plugin has been added to the game engine, within the Unreal Editor, navigate to "Edit", then select "Plugins"<br>
<img width="631" height="412" alt="image" src="https://github.com/user-attachments/assets/f74da619-31d5-4952-86a5-ff8a324c18a1" />

Search for "UI Navigation" & enable it.<br>
<img width="1253" height="324" alt="image" src="https://github.com/user-attachments/assets/2c85a9ee-ffc9-432e-81c2-5697a00832f5" />

Restart the editor for plugin content to be added.<br>
<img width="895" height="66" alt="image" src="https://github.com/user-attachments/assets/9bf8d08d-d71a-4ab1-aa6f-6deccb5f592e" />


## UINav Widgets
### Credits
<img width="864" height="486" alt="image" src="https://github.com/user-attachments/assets/2ee97397-f856-4234-be8c-052c9ec0d3d7" />

### Main Menu
<img width="863" height="487" alt="image" src="https://github.com/user-attachments/assets/03db7e7b-5f35-4a2b-9194-6c53cc0b0894" />

### Pause Menu
<img width="864" height="487" alt="image" src="https://github.com/user-attachments/assets/c519c482-4660-4fd8-8d3c-4efbf362a5a9" />

### Options Menu
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0af8b309-82c6-4b2a-9751-81d7399a7aae" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b65c9fc8-cd1f-429e-afb3-98b2dafee167" />


### Controls
<img width="865" height="486" alt="image" src="https://github.com/user-attachments/assets/9ffcefba-e2f9-4490-98e0-1c6d00258762" />

### Set VM IP
<img width="863" height="486" alt="image" src="https://github.com/user-attachments/assets/bf1c940a-8a08-444b-b054-85377b600318" />

## Removing UI elements from a layout<br>
Within a widget blueprint’s designer, in the “details” tab at the top right, click the search box and type “visibility.”<br> 
Then in the dropdown options, choose “Collapsed.”<br>
<img width="500" height="454" alt="image" src="https://github.com/user-attachments/assets/31fa9e1b-4816-4251-9421-3a9d867fa991" />

You can also choose to hide it in the editor afterwards by going to the hierarchy & clicking the eye icon next to the element.<br>
(Note: This doesn’t hide it in-game if not disabling visibility first)<br>
<img width="294" height="474" alt="image" src="https://github.com/user-attachments/assets/69b9bd77-b2c2-4061-bcd5-bf7e36efd7dc" />

## Options Menu Order
_**Disclaimer:**_ The images shown below are from the branch when the options menu were modified, but the content got reset due to how plugins work in Unreal Engine.<br>

***Note:** This can hypothetically be permanently fixed if a custom options menu is desired, by copying the "UINavOptionsMenu" widget blueprint, and have it be placed within the "UINav" folder where the rest of the custom UI widgets are stored.<br>

(The options menu has since reverted to the default one in the plugin, but the logic still applies)<br>

Within the “UINavOptionsMenu” widget blueprint, there is an index order for the option menus.<br>
<img width="531" height="251" alt="image" src="https://github.com/user-attachments/assets/318bf02b-040a-468d-ab1e-0081657c8fb1" />

**What was done to customize the menu in-game:**<br>
First navigate to the “Designer” tab at the top right in the “UINavOptionsMenu” widget blueprint.<br>
(Located → Engine/UINavigation/Examples/UINavOptionsMenu)<br>
<img width="276" height="408" alt="image" src="https://github.com/user-attachments/assets/22f93066-b92f-4f4c-befe-0649b6b4e029" /><br>
(Navigate to “OptionsSwitcher” in hierarchy)

<img width="497" height="293" alt="image" src="https://github.com/user-attachments/assets/d379f1fc-9f43-4c5b-b17f-076b8b19bcad" /><br>
(Within the “Details” tab, there is a “Switcher” category. It was changed to “1” (Default: 0) in correspondence to the order established earlier)

## Debugging
**Game Main Menu not Displaying Properly**<br>
When opening the game for the first time, the player should be greeted with this main menu UI (Ignore the FPS tracker)
<img width="1920" height="1080" alt="508754718-0757b459-9c0e-46ac-b330-4fc26836f09c" src="https://github.com/user-attachments/assets/0e4f0d2d-d8f6-4c11-9917-790e6cca8660" />

However, new copies of the GamifiedICS repository would have the default "UINavigation 3.0" plugin's main menu example loaded up instead in the Unreal Editor. This is most likely due to the plugins default behavior of having all of its assets pre-configured before importation.

Here's a temporary fix, first have the Unreal Engine project loaded up and once inside the Unreal Editor, simply navigate within the "Content Browser", under the "Content" folder to the following folder path --> "Engine/Plugins/UI Navigation Content/UINavPC" and look for this particular function:<br>
<img width="999" height="264" alt="508755883-9d583d6e-fd44-4f6d-a6a9-97f500fbbc01" src="https://github.com/user-attachments/assets/850a642b-dcbb-49e2-b845-2bf87e4cb270" />
