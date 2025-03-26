# Porting the Hair Mesh to other Outfits
## Introduction
This tutorial should act as a good place to start for anyone new to modding FFVII Remake. The edits we are making to the actual game files aren't too difficult so the main thing to learn from this tutorial is the process from start to finish on how to make a mod.

## Overview
Below are the steps we will take, they have been abbreviated, here and will be expanded upon further below.

**1. Setup**
- **Download** and **Setup** the required resources
- Download the **Tifa Outfit mod** you want to use 
- Download [**ShorterHair.zip**](https://www.nexusmods.com/finalfantasy7remake/mods/1892?tab=files) for the **Shorter Hair Mesh** blender file and texture files

**2. Umodel FFVII Remake Intergrade**
  - Unpack the **Tifa Outfit mod** to get to the game files

**3. Blender**
  - Open the game files in **Blender 3.6** (using the **Blender Uasset Addon**)
  - Delete the old hair.
  - Purge all Orphan Data
  - Paste in the **Shorter Hair Meshes**
  - Re-parent it to the **Tifa Outfit Mod**
  - Export the **Outfit Mod with Shorter Hair** to an FBX file

**4. Unreal Engine 4.18**
  - Import the **Outfit Mod with Shorter Hair** FBX file
  - Click the Cook Contents button to generate the new game files in Unreal Engine from the model

**5. FF7R Mesh Importer**
  - Inject the new game files back into the original mod game files so the game can read them
  - Place the 4 Texture files for the Shorter Hair into the injected folder

**6. Unreal Pak**
  - Repackage the game files back into a mod file

Don't worry if that seems like a lot of steps, once everything is setup and you know what you are doing, this whole process can be done in less than 10 minutes.

## 1. Setup
### 1.1 Downloads
---
The direct download link for Windows are below in each bullet point, to be taken just to the download website to download yourself use the [*]().
- [**Umodel**](https://www.gildor.org/down/47/umodel/umodel_win32.zip) - Download comes with `SDL2.dll` and `SDL2_64.dll` which we need[ *](https://www.gildor.org/en/projects/umodel#files).
- [**Umodel FFVII Remake Intergrade**](https://drive.google.com/file/d/1ddbPfQX5HtkxRi-FoeG_EswZTTceVOTC/view) - Contains the application we need to use which has been tailored to this game[ *](https://www.gildor.org/smf/index.php/topic,6925.120.html).
- [**Blender 3.6**](https://www.blender.org/download/release/Blender3.6/blender-3.6.21-windows-x64.msi) - Application we'll use to edit the models[ *](https://www.blender.org/download/lts/3-6/#versions).
- [**Blender Uasset Addon**](https://github.com/matyalatte/Blender-Uasset-Addon/releases/download/v0.2.1/blender_uasset_addon_v0.2.1.zip) - Used to open the Game Assets in blender[ *](https://github.com/matyalatte/Blender-Uasset-Addon/releases).
- [**Unreal Engine 4.18 (via Epic Games Store)**](https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncherInstaller.msi) - We use this to convert the models back into the game optimised format[ *](https://store.epicgames.com/en-US/download).
- [**FF7R Mesh Importer**](https://github.com/matyamod/FF7R-mesh-importer/releases/download/v0.2.1/FF7R-MeshImporter-exe-v0.2.1.zip) - Injects the new cooked game files back into the original mod game files so the game can read them[ *](https://github.com/matyamod/FF7R-mesh-importer/releases).
- [**Unreal Pak**](https://www.fluffyquack.com/tools/unrealpak.rar) - Used to create the .Pak file needed to load the mod[ *](https://www.fluffyquack.com/tools)
- [**ShorterHair.zip**](https://www.nexusmods.com/finalfantasy7remake/mods/1892?tab=files) for the **Shorter Hair Mesh** mod[ *](https://www.nexusmods.com/finalfantasy7remake/mods/1892).

### 1.2 Umodel Setup
---
The Final Fantasy VII Remake Intergrade version of Umodel doesn't come with 2 required files. We need to get these files from the main download.
  - Download the [**Umodel**](https://www.gildor.org/down/47/umodel/umodel_win32.zip) application
  - Download the [**Umodel FFVII Remake Intergrade**](https://drive.google.com/file/d/1ddbPfQX5HtkxRi-FoeG_EswZTTceVOTC/view) application
  - Unzip them to their own individual folders
  - Move the files `SDL2.dll` and `SDL2_64.dll` from the **Umodel** folder to the **Umodel FFVII Remake Intergrade** folder

### 1.3 Blender Setup
---
 - Download [**Blender 3.6**](https://www.blender.org/download/release/Blender3.6/blender-3.6.21-windows-x64.msi)
 >- Note: As of the time of writing, the Uasset Addon isn't compatible with Blender 4 and above
 - Unzip Blender-3.6 and install it
 - Open Blender 3.6
 - Open the Preferences window (Edit > Preferences).

<img src="https://github.com/user-attachments/assets/f093e4b4-b1ae-4385-9a28-8e40c8a0e9f9" height="200">

 - Select the Add-ons tab on the left side of the **Blender Preferences** window.
 - Click Install...

<img src="https://github.com/user-attachments/assets/9326e3e0-87ec-4ce0-9a4e-c9fadc3fcbfd" height="300">

 - Select the zip file you downloaded and click Install Add-on.
 - Enable the installed addon by ensuring the `Check Box` next to `Import-Export: Uasset format` is checked like below.

<img src="https://github.com/user-attachments/assets/314260c2-af0f-4751-88bd-cdd312c39965" height="200">

### 1.4 Unreal Engine Setup
---
#### Epic Games Store
 - Download the [**Epic Games Store**](https://launcher-public-service-prod06.ol.epicgames.com/launcher/api/installer/download/EpicGamesLauncherInstaller.msi) application
 - Open Epic Games Store
 - Select Unreal Engine tab on the left
 - Click on the + (next to ENGINE VERSIONS) and then choose 4.18 from the drop down menu
 - Once installed, launch Unreal Engine 4.18

<img src="https://github.com/user-attachments/assets/aad5ad5c-e308-4680-8500-336e8505bb6f" height="200">

#### Unreal Engine 4.18
 - Go to the New Project tab at the top:
    - Select Blueprint Tab
    - "Blank"
    - "Desktop/Console"
    - "Maximum Quality"
    - "No Starter Content".
 >- Important : The "Name" of the project should be "End", as in the screenshot
  - Open the project

<img src="https://github.com/user-attachments/assets/0cbc32cf-2a06-4290-aa3b-5689b7e2a1cc" height="200">

#### Setting up the End Project
- Click the "Show sources" panel highlighted in the image below.

<img src="https://github.com/user-attachments/assets/74db7422-8cf3-4015-89fd-9a9ff2ab0e4c" height="300">

- Right click on Content and create a new folder called "GameContents".

<img src="https://github.com/user-attachments/assets/8de8e562-4e64-400f-bd2f-8d58394c8350" height="400">

- Proceed creating the folder hierarchy as show in the image below.

<img src="https://github.com/user-attachments/assets/604844d1-bc8e-4902-9742-e3974cec55c2" height="200">

> Important: Double check everything is spelled correctly

> Later on you will notice that this is the same folder structure that you will output from Umodel, so if you need a reference to what you should be doing, you can look there.

> This Folder structure is important and must be layed out exactly as shown both in Unreal and later when recombining into the mod using UnrealPak.

## 2. Umodel FFVII Remake Intergrade
> Goal: Unpack the Tifa Outfit mod to get to the game files (.uasset, .uexp)
 - Place the .Pak Outfit mod file you downloaded and place it in the same folder as the Umodel FFVII Remake Intergrade application

<img src="https://github.com/user-attachments/assets/068aa5bc-5360-46b9-90ec-9e2c1089340c" height="200">

 - Open the Umodel FFVII Remake Intergrade application
 - Fill in as the image below then click "OK"

<img src="https://github.com/user-attachments/assets/0243157a-aad8-4de7-83fd-01741aed3e82" height="200">

 >- Take a note of the Folder Structure, specifically, whether the Outfit Mod you've opened uses "PC0002_00_Tifa_Standard" or "PC0002_01_Tifa_PurpleDress" as that is the model that the Outfit mod overwrites when loaded. These names will pop up further down, use the one that matches the name in the folder.
 - Right Click on "All Packages" and select "Save Folder Packages"

<img src="https://github.com/user-attachments/assets/0548e976-b427-4674-8845-0558e0175cd1" height="400">

 - Choose where you want to save the Game File. Ensure that "Keep Directory Structure" is checked.

<img src="https://github.com/user-attachments/assets/6d48e689-71fb-4369-a19e-aa3c14a45478" height="200">

 - Click "OK" and let it save the files into the designated folder
 - In Windows Explorer, navigate to where you just saved these files.
   - Create a new folder and name it whatever the mod was originally called.
   - Move the "End" folder we just extracted from Umodel into the new folder
   - Create a duplicate of the new folder and name it whatever you want, this will be the files that we edit to include the Shorter Hair.
   - So now you should have 2 folder, one of the extracted original mod files and the other a copy for us to edit.

<img src="https://github.com/user-attachments/assets/03c83ac1-cf75-43a1-9323-789e05c5e17a" height="80">

>**Important:** Below I'll refer to the Tifa mesh as "`PC0002_0X`" where the X can be substituted for either `00` for Standard Outfit or `01` for the PurpleDress

## 3. Blender
 - Open Blender, if there is a pop-up click General
 - Click on the Uasset tab as shown in the image below

<img src="https://github.com/user-attachments/assets/c5a92e05-755d-45f9-a268-9575a46f506b" height="200">

 - Click "Import Uasset", make sure all settings in the right hand tab matches the image below
   - Specifically "Keep Sections" and "Centimeters"

<img src="https://github.com/user-attachments/assets/a299c915-d360-459e-b013-c28c59b557be" height="300">

 - Navigate to where you saved the Outfit Mod files from Umodel
   - Select the "`PC0002_0X.uasset`" in the "Model" folder depending on which one the Outfit Mod used
 - Delete "`PC0002_0X_Hair`" in the "Outliner" as below

<img src="https://github.com/user-attachments/assets/28a3a004-f575-43f1-9b34-89fdffab7844" height="200">

 - Click on the "Display Mode" drop down, then Click on "Orphan Data"

<img src="https://github.com/user-attachments/assets/cbbcbfe0-4af1-4f6a-92ec-df0dce597d6d" height="200">

 - On the top right, click on "Purge"

<img src="https://github.com/user-attachments/assets/758c8cce-9625-4413-9120-43de2bb6d539" height="100">

 - Click back on "Display Mode", then go back to the "View Layer"
 - Now open another instance of Blender and load the `ShorterHair.blend` we downloaded above.
   - Select both "`PC0002_0X_Hair`" and the "`PC0002_0X_Hair.001`" in the "Outliner" on the right and Click "Copy"

<img src="https://github.com/user-attachments/assets/53b5febb-a7aa-4ef2-a37b-8422cae4f00d" height="400">

 - Back in the Outfit Mod blender file, Right click in the "Outliner" and click "Paste Data-blocks"

<img src="https://github.com/user-attachments/assets/2e05fe05-d095-4bc3-90a8-3393b93a1dae" height="200">

 - Select both "`PC0002_0X_Hair`" and the "`PC0002_0X_Hair.001`" that we just pasted in the "Outliner"
 - Hovering in the 3D viewport to the left,  use "Alt+p", then select "Clear and Keep Transform"

<img src="https://github.com/user-attachments/assets/8851b85e-840e-4344-be56-3d07c1867910" height="200">

 - Now in the Outliner
 - Right click on the "`Armature.001`" in the Outliner and select "Delete Hierarchy"

<img src="https://github.com/user-attachments/assets/67dd9e90-bcdd-45fa-83e7-0f1c27dc15dc" height="200">

 - Click "Armature" then shift click on "`PC0002_0X_Hair`" and the "`PC0002_0X_Hair.001`" so everything is selected. Just make sure you click on "Armature" first, then "Shift Click" down to the last item.
 - Hover over the 3D viewport and use "Control + P", then select "Object"

<img src="https://github.com/user-attachments/assets/88418299-71a5-497a-a2a1-b4fc1b0b03cd" height="200">

 - Click on "`PC0002_0X_Hair`" then go to modifiers in the tab below (Looks like a wrench)
 - Under the Armature modifier, at "Object" select "Armature"

<img src="https://github.com/user-attachments/assets/285ece01-cf13-4ee4-8b1c-a31e7829c378" height="200">

 - Do the same for "`PC0002_0X_Hair.001`".
 - Go to `File->Export->FBX`, select a folder to save the model file in
   - In the settings under "Armature", make sure that "Add Leaf Bones" is off and uncheck "Bake Animation"
   - Ensure that the file is named "`PC0002_00.fbx`" or "`PC0002_01.fbx`", depending on if the Outfit Mod used the Standard (_00) or the PurpleDress (_01) as the base model to modify

<img src="https://github.com/user-attachments/assets/bb6a18cb-3eaa-4a3d-8acb-4e066bf338ae" height="300">

<img src="https://github.com/user-attachments/assets/eda191f9-bb24-42ad-9fb5-39a0b4ecda36" height="300">

 >**Important:** From now on I'll only refer to "`PC0002_01_Tifa_PurpleDress`", but you can substitute to "`PC0002_00_Tifa_Standard`" wherever it is mentioned.

## 4. Unreal Engine 4.18
 - Open the "End" project we created earlier
 - Click on the "Material" folder we created earlier under either "`PC0002_01_Tifa_PurpleDress`", again depending on which the original Outfit Mod used
 - Click "Import", just above the folder structure

<img src="https://github.com/user-attachments/assets/69ec4492-fa7e-4c1e-bb0f-832c2fabaa46" height="300">

 - Select the FBX file we exported from Blender
 - In the "FBX Import Options", under "Mesh" click the arrow to show "Advanced"
   - Make sure "Normal Import Method" is selected as "Import Normals and Tangents" then click "Import All"

<img src="https://github.com/user-attachments/assets/8adb63fb-becb-4b51-a5e9-50e28b81d5a7" height="300">

 - The message log that appears should have 1 warning about smoothing groups, we can ignore this and close that window.
 - Under the files we just imported, we want to select "`PC0002_01`", "`PC0002_01_PhysicsAsset`" and "`PC0002_01_Skeleton`"
   - Drag and drop them (clicking "Move Here") into the "`PC0002_01_Tifa_PurpleDress/Model`" folder

<img src="https://github.com/user-attachments/assets/d036f8c7-3c30-4a99-835a-bb0ec4f0b496" height="300">

 - Do "Control + Shift + S" to Save All, you should notice the "*" disappear from the materials.
 - Go File->Cook Contents for Windows and wait for it to complete

<img src="https://github.com/user-attachments/assets/6b5d6b01-6252-4f5b-968c-124c14794b7c" height="300">

 - You can then find the cooked files in `\<yourfolder>\End\Saved\Cooked\WindowsNoEditor\End\Content\GameContents\Character\Player\PC0002_01_Tifa_PurpleDress\Model` for later

## 5. FF7R Mesh Importer
 - Open `FF7R-MeshImporter-GUI.exe`
 - Select `FF7R Injection`
 - Set "Select 7R Input .uexp File" to the original Outfit Mod game files we extracted using Umodel
   - So that should be the `PC0002_01.uexp` from the Umodel extracted game file
   >- Important: This is **not** the file we just cooked in Unreal Engine
 - Set "Select 4.18 Input .uexp File" to the `PC0002_01.uexp` we just cooked in Unreal Engine in the folder path below
   - `\<your-folder>\End\Saved\Cooked\WindowsNoEditor\End\Content\GameContents\Character\Player\PC0002_01_Tifa_PurpleDress\Model`
 - Now you'll want to create a 
 - For "Select Output Path" set it to the duplicate of the folder we created at the Umodel step and go down to the "Model" folder
   - `\<Duplicate-Outfit-Mod-Folder>\End\Content\GameContents\Character\Player\PC0002_01_Tifa_PurpleDress\Model`
 - Ensure "Inject" is checked
 - Make sure that "Import Bones" and "Keep KDI" or unchecked
 - Then click "Start Injection"

<img src="https://github.com/user-attachments/assets/9e107abd-d2ac-4757-a8ab-3aa324022926" height="400">

 - You should hopefully see "Success!" etc
 -  Then in `\<Duplicate-Outfit-Mod-Folder>\End\Content\GameContents\Character\Player\PC0002_01_Tifa_PurpleDress\Texture` drop the four texture files `PC0002_01_Hair_NB.uasset`, `PC0002_01_Hair_NB.uexp`, `PC0002_01_Hair_O.uasset` and `PC0002_01_Hair_O.uexp` included in the .zip file with the ShorterHair.blend file

## 6. Unreal Pak
 - Unzip the Unrealpak.rar (use 7zip) to its own folder
 - Drag and drop the `<Duplicate-Outfit-Mod-Folder>` onto the `UnrealPak-With-Compression.bat`
 - A cmd window should pop up, watch it for the status and wait for it to tell you to hit enter to close it
 - Now in that folder you should have a `.pak` file

<img src="https://github.com/user-attachments/assets/433e1b1f-ee20-4431-91a0-59dc536fd73f" height="200">

 - For the `.pak` file, the number of `z` at the start of the name determines how late in the load order it will be loaded. So more `z` will load later on. Also `_P` at the end will take priority.
 - Now as usual move the `.pak` to your `~mods` folder and enjoy!

## 7. Additional Information
### Texture Files
- There are two texture files (4 files total) included in the ShorterHair.zip
#### Bent Normals & Occlusion Maps
 - The `_NB` files is called a Bent Normal texture map.
 >- A "Bent Normal" is like a guide that tells the game where not to display shiny reflections — much like how shadows block light - so that highlights appear only where light isn’t blocked by the object, making surfaces look more realistic.
 - The `_O` file is called and Occlusion Map
 >- An occlusion map is like a simple black-and-white guide that tells the computer which parts of an object should look darker because they naturally receive less light—much like how the corners of a room are usually shadowed even on a sunny day. This helps give surfaces more depth and realism by mimicking the way light gets blocked in crevices and recesses, even if the object is evenly lit overall.

[Source: How do Bent Normals work](https://forums.unrealengine.com/t/how-do-bent-normals-work-and-do-studios-actually-use-them/1850850/3)

### Switching Between Models (Standard -> Purple Dress)
- There is one more thing we would need to take into account if we are trying to transfer this hair mesh to an Outfit it wasn't designed for, that is weight painting.
>- Weight painting in Blender is like using a digital paintbrush to decide how much each bone in a character’s skeleton affects different parts of its skin. Imagine you’re painting on a mask where the darker areas mean that bone has little influence and the brighter areas mean it has a lot—this helps create smooth, natural movements when your character bends or stretches. When you move the model into Unreal Engine, these painted weights carry over to control how the character deforms during animations, ensuring that everything moves realistically in the game. 
>- So as the animation or physics systems moves the character's bones, the weighting that was painted on will bend or twist the mesh based on the weighting.

<img src="https://github.com/user-attachments/assets/a1087bc0-957b-4d12-87f6-dc58feb4384b" height="200">

- So as you can imagine, when we move a mesh from one model to another, the two models might have entirely different skeletons. So if you painted a weight onto the bone of one mesh (with a skeleton) and then moved it to anotehr model with a different skeleton, then that weight painting has no where to go as that bone might no longer exist.
- So in the example above, we have two Tifa Skeletons `PC0002_00` and `PC0002_01`, while they do share alot of bones, there are specific bones for the purple hair mesh that aren't used in the Standard hair mesh and vice versa.
- So we can't directly transfer the PC0002_00_hair (shorter version) into the PC0002_01 model (skeleton).
- The easiest place to start this process, is to transfer the existing weight painting from the current hair to the new hair using interpolation.
- This will transfer the weight to nearby bones. It doesn't give perfect results but gives a good place to start.
- This works best when the bones are in a similar positions.

### Weight Painting Example
- Start by selecting the original hair mesh.
- Then Control + Click the new Shorter Hair mesh.

<img src="https://github.com/user-attachments/assets/25d11fda-e5c4-4218-915a-543caeb33fed" height="200">

- Change to the Weight Paint mode in the dropdown at the top right

<img src="https://github.com/user-attachments/assets/3b2c27da-e4d4-47a6-87d8-1a50c3c63ffb" height="200">

- Now you should see the Shorter Hair mesh in a deep blue color with the original hair mesh overlayed

<img src="https://github.com/user-attachments/assets/0904e508-0535-43f8-89f8-a506544ee781" height="200">

- Go to the weights dropdown menu and select `Transfer Weights`

<img src="https://github.com/user-attachments/assets/827643e0-3732-47f5-8727-7c09b3c2a62a" height="200">

- You should now be able to expand a Options menu in the bottom left corner of the screen
- Use the options show below.

<img src="https://github.com/user-attachments/assets/4831660d-bac5-47cd-8c8f-07529172d4cc" height="200">

- The exit out back to Object Mod from the dropdown in the top right again.

<img src="https://github.com/user-attachments/assets/3b2c27da-e4d4-47a6-87d8-1a50c3c63ffb" height="200">

This will transfer the weights over from the original hair mesh to the shorter hair mesh. When brought in game you might see some breakup in the hair as it moves, that usually mean you'll need to go in and manully paint and tweak each bone and what it influences. That is out of the scope of this tutorial but there are plenty on youtube to understand how to weight paint.

## Further Resources
- Reach out to the [OpenFFVII Discord Server](https://discord.gg/WjQQ2zhG7c) for help
- For a very comprehensive video tutorial on Final Fantasy VII Remake modding see [Ninjagrime's tutorial](https://www.youtube.com/watch?v=_H8C8BA7F08)