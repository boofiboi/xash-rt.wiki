







# Mod adaptation
This wiki page shows the process of adapting a mod to be compatible with xash-rt.
It also serves as a kind of "tutorial" - users are expected to read through and follow along.

It is not expected that the first mod adaptation a user creates will be perfect.
It is also a multi day process, do not expect to be done within a few hours.

### Basic workflow diagram
<img width="476" height="768" alt="Workflow_diagram" src="https://github.com/user-attachments/assets/571738e8-4fae-4250-8698-3c4c845a95d8"/>


## 1. Downloading x64 builds of mod DLL files
To adapt a mod to be compatible you need x64 builds of the mod DLL files.
These can be usually found in [hlsdk-portable](https://github.com/fwgs/hlsdk-portable) 

#### xash-rt expects the dlls to be named `dlls/hl_amd64.dll` and `cl_dlls/client_amd64.dll` respectively.
#### For ease of releasing an adaptation - place these DLL files into a folder in the `rt/` folder with a matching folder name:
- E.g: If the original mod folder is called `bshift`, the folder created will be `rt/bshift`
#### In this folder, create 2 new folders:
- `cl_dlls` - place `client_amd64.dll` here.
- `dlls` - place `hl_amd64.dll` here.

The engine is configured to search through paths in this order:
```
1. $GAME_ROOT/rt/$MOD_FOLDER
2. $GAME_ROOT/$MOD_FOLDER
```
- If the DLL files cannot be found in either of these directories, the engine will throw an error and refuse to launch.
# 2. Initial setup
Theres a few initial setup steps that are required to even start adapting a mod

- 1. **Enabling RTGL1 devmode**
	  - There is 2 ways to do this:
		1. Run xash3d.exe with the `-rtgldevmode` argument (Recommended way)
		2. Create a file called `RayTracedGL1.json` in the game root
			- Put this into the newly created file
				```
				{
				"version": 0,
				"developerMode": true,
				"vulkanValidation": false,
				"dlssValidation": false,
				"fpsMonitor": false
				}
				```
- 2. **Setting up a blender environment**
		1. Open Blender
		2. Right click `File>Export>glTF 2.0 (.glb/.gltf)` 
		3. Press `Set a keybind`
		4. Bind it to a key you will remember (e.g `CTRL + E`)
		5. Press the keybind, an export window will open up
		6. Toggle these options:
			```
			Format: glTF Separate (.gltf + .bin + textures)
			Keep Original
			Include>Data>Custom Properties + Punctual Lights
			Data>Mesh>Tangents
			```
			<img width="200" height="300" alt="blender_bB5LDKH8Yo" src="https://github.com/user-attachments/assets/762d8862-121a-4cd0-bda7-36d90a2323ed" />
		7. Press the `+` button next to the `Operator Presets` drop down
		8. Save the preset.
		9. You should now be set to import&export GLTF scenes for RTGL1
# 3. Open the map .gltf scene in Blender
Now you need to get the actual scene to modify.

1.   Open the actual map in game (Either by using the console or starting a new game when adapting an entire mod) - I will be using `stalkyard` for this showcase
2. Alt-Tab to the RTGL1 devmode window>Go to the import/export tab>Click `Export frame geometry`
<img width="1920" height="1080" alt="xash3d_CEllLgSCgH" src="https://github.com/user-attachments/assets/9e018c7c-81ce-4155-b927-d67bfefa1afc" />
3. You should now have a `*MAPNAME*.gltf` file in `rt/scenes/*MAPNAME*`
4. Go back to Blender and delete every thing in the scene (Press `A` and then `DELETE`)
5. Press `File>Import>glTf 2.0 (.glb/.gltf)`
6. Locate the file mentioned above and press import.
7. Change `Viewport Shading` to `Material Rendered`
8. Go into the render properties and change `Sampling>Viewport>Samples` to 1

You should now have the map in blender with a light preview so you can see how your level will look in game.
# 4. Get familiar
First get familiar with the scene, map, Blender controls and workflow.
1. Fly around the map (I recommend using the Game camera mode, activated by pressing `Shift + ;`
2. Try moving some lights around, editing their properties.
# 5. Get to work
The workflow usually boils down to this:
1. Find a light 
2. Delete any useless lights that do not match up with the map (Lights randomly scattered throughout the map that arent visibly attached to any in-game light source, lights in the middle of open areas that are lit by sunlight etc.)

Example of an incorrectly generated light:

<img width="1575" height="892" alt="blender_DJnZnvSCgm" src="https://github.com/user-attachments/assets/8382051d-1aa1-4139-bbc4-3086afd8ad8d" />

Lights like these (using light to indicate a secret/light up a secret area) should be replaced with something more sensible, for this there are 2 .gltf files included: `glowstick.gltf, flashlight.gltf` - Importing these into the scene is the more sensible solution

Example of a corrected no-sense light:

<img width="1571" height="889" alt="blender_DjbcuhgobQ" src="https://github.com/user-attachments/assets/2613de45-9bf4-4a79-a362-f15a1b6fab4f" />

Another example of an incorrectly generated light (There should only be one spotlight here, under the lamp.

<img width="1578" height="886" alt="image" src="https://github.com/user-attachments/assets/7f11dc58-1694-4301-9480-75e892473025" />

Corrected version (Has only one spotlight, spotlight has a sensible strength (I recommend around 0-1000, any higher and the light is too bright)

<img width="1917" height="886" alt="blender_at7BOABAO5" src="https://github.com/user-attachments/assets/9be828f6-b61d-49ab-97de-b9d6abed2728" />

Another example of an incorrectly generated light (Random point light between two ceiling lights that already have spotlights)

<img width="1574" height="919" alt="blender_SquknDHZwk" src="https://github.com/user-attachments/assets/d31262a3-b8b6-4482-970e-602ee68a2c18" />

Corrected version

<img width="1576" height="917" alt="image" src="https://github.com/user-attachments/assets/0d373c75-2bac-4aed-9d41-93c8179f36a2" />

You shoud also go to the actual light you are editing in the map and look at its texture color - use that for the actual light color (E.g a texture of a light is yellow in game, make sure the light in the scene is also yellow)

3. Do this for every light on the map until every light source only has one point/spot light.
4. After you are done/want to preview your changes in game:
	1. In Blender click `File>Export>glTF 2.0 (.glb/.gltf)` or press the keybind you set earlier
	2. Navigate to `$GAMEROOT$/rt/scenes/$MAPNAME$`
	3. Click the `Operator Presets` button and select the preset you created earlier
	4. Click on the `$MAPNAME.gltf` file and press `Overwrite`
	5. RTGL1 should catch the scene file change and should reload it in game
