## What are Add-ons?
Occasionally a new feature will get added to the Tracker that is either quite large in file size or requires additional code that needs to be separate from the main project. These are add-ons and are available as an extension to the main project. Information on how to install the add-on to the Ironmon Tracker and any required files/downloads will be available on this page.

## Available Add-ons
 - [Animated Pokemon Pop-out](#animated-pokemon-pop-out)
 - [Custom Code Extensions](#custom-code-extensions)

## Animated Pokemon Pop-out
> ![image](https://user-images.githubusercontent.com/4258818/184241184-77186359-247e-422c-ace3-3cd4bf905bf5.png)

### About
**Version Compatibility**: v0.6.1+

This feature add-on allows the Tracker display the lead Pokémon in your party as a 3D animated mode, opened in a separate transparent window (Bizhawk) or by creating a GIF in the tracker folder (mGBA). You can add this window/GIF as a source to your stream setup and display it anywhere on your overlay.

### Required Files
 - [AnimatedPokemonModels-Addon.zip](https://github.com/besteon/Ironmon-Tracker/releases/download/v0.6.1/AnimatedPokemonModels-Addon.zip) (47 MB)
   - Last updated Aug 19th, 2022 - Fixed: Farfetch'd, Scizor, Scyther, Typhlosion

### Install and Setup
1. Download and extract the required files, using a program such as 7-zip or Windows -> Extract All
2. Open the extracted folder and locate the `pokemonAnimated` folder
3. Move the entire `pokemonAnimated` folder to your Tracker by placing it in the `/ironmon_tracker/images` folder:
   > ![image](https://user-images.githubusercontent.com/4258818/184327263-7bfc2b25-89bb-4228-86a3-221728b9f7f5.png)
4. Reload the Tracker script in the Lua Console, or simply turn it off and on again
5. Enable the Feature:
   - **Bizhawk:** Toggle the "Animated Pokemon Popout" setting in the [Tracker Setup](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Settings#tracker-setup) menu, which you can access by clicking the Gear icon ![image](https://user-images.githubusercontent.com/106463662/184146554-f69c05f1-ace5-4ece-b6ef-96a86a8fe0a0.png) near the top of the Ironmon Tracker. 
      - If this option is highlighted in red (or your theme's "Negative Text" color), then the Tracker doesn't detect the `pokemonAnimated` folder. In this case carefully go through the previous steps again and make sure this folder is in the right place, extracted out of the zip file, and that you've reloaded the Tracker script.
         > ![image](https://user-images.githubusercontent.com/106463662/189154810-01140883-5f14-4f46-9f17-291d6cb179de.png)
   - **mGBA:** Toggle the option by entering the command `OPTION "7"` into the scripting console. You can check if the setting is enabled under the `GENERAL SETUP` sidebar menu.
      > ![image](https://user-images.githubusercontent.com/106463662/209174345-c25bd60f-d26c-4794-b24b-9293c50a5a0d.png)

6. Finally, check out the Usage Notes below for adding the animated pokemon to your stream layout.

### Usage Notes
**Bizhawk**
- Currently the 3D Pokémon models can only be drawn from the bottom-up on the pop-out window
- Use `Window Capture` when adding the pop-out window source to your stream setup. Recommended settings for the capture are:
   - **[Emuhawk.exe]**: Animated Pokemon
   - **Capture Method**: Automatic
   - **Window Match Priority**: Window title must match
   - **Capture Cursor**: OFF
- The pop-out window uses a `Magenta` transparency color key. You can use this same color as a Chroma Key filter in your stream setup. You may need to tweak the filter attributes a bit to get it just right, but a good starting point is:
   - **Key Color Type**: Magenta
   - **Similarity**: 300
   - **Smoothness**: 80
   - **Key Color Spill Reduction**: 100

**mGBA**
- mGBA's lua scripting does not currently have the functionality to open the 3D model in a pop-out window, instead an `AnimatedPokemon.gif` file will be created in the tracker's folder for the lead Pokémon in your party.
- You can add this GIF to your stream layout as an `Image Source` in OBS/similar.
- This GIF will already have a transparent background, so you don't need to worry about Chroma Key filters.
   > ![image](https://user-images.githubusercontent.com/106463662/209175678-fe5393ef-96fd-4bee-bc3d-ddea69ea9a18.png)

## Custom Code Extensions

### About
**Version Compatibility**: v7.3.0+

This feature add-on allows the Tracker to load and execute custom code extensions. These extensions (code file packages) integrate with the Tracker script to allow for any number of customizations, whether they be new features or improvements to existing features. Developers can create and share their own extensions with ease. The possibility of what these scripts can do are limitless! Have fun coding!

### Required Files
 - **CustomCodeExtensions-Addon.zip** _(Currently unavailable; will be added in 7.3.0)_ (2 KB)
   - Last updated Feb 7th, 2023

### Install and Setup
1. Download and extract the required files, using a program such as 7-zip or Windows -> Extract All
2. Open the extracted folder and locate the `Custom` folder
3. Move the entire `Custom` folder to your Tracker by placing it in the `/ironmon_tracker` folder:
   > ![image](https://user-images.githubusercontent.com/4258818/217381139-15631c79-8d5a-46e6-ac7e-ac065526722b.png)
4. Add your custom code extensions that you want to use to the `Custom` folder
5. Inside this folder, edit the `CustomCodeSettings.lua` file by opening it an editor program, such as Notepad
   1. Enable or disable **all** custom code extensions by changing `settings.enabled` to **true** or **false** respectively
   2. Add the LUA file name for each custom code extension to the list defined by `settings.filenames`
      > ![image](https://user-images.githubusercontent.com/4258818/217382001-e7b41e85-0887-4314-8094-a5483ea76d65.png)
6. Reload the Tracker script in the Lua Console, or simply turn it off and on again

### Usage Notes
- Custom code extensions in general are upgrade safe. This means that upgrading the Tracker version will not remove your extensions. They stick around just like your Tracker settings and themes.
   - While it's unlikely that a Tracker update breaks existing extensions, it is still a possibility given custom code is not maintained by the Ironmon Tracker project
- To enable or disable individual custom code extensions, you'll need to remove each one from the `settings.filenames` list in the `CustomCodeSettings.lua` file or simply comment them out.