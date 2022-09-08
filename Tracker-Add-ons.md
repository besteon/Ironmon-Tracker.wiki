## What are Add-ons?
Occasionally a new feature will get added to the Tracker that is either quite large in file size or requires additional code that needs to be separate from the main project. These are add-ons and are available as an extension to the main project. Information on how to install the add-on to the Ironmon Tracker and any required files/downloads will be available on this page.
## Available Add-ons
 - [Animated Pokemon Pop-out](#animated-pokemon-pop-out)

## Animated Pokemon Pop-out
> ![image](https://user-images.githubusercontent.com/4258818/184241184-77186359-247e-422c-ace3-3cd4bf905bf5.png)

### About
**Version Compatibility**: v0.6.1+

This feature add-on allows the Tracker display the lead Pokémon in your party as a 3D animated mode, opened in a separate transparent window. You can add this window as a source to your stream setup and display it anywhere on your overlay.
### Required Files
 - [AnimatedPokemonModels-Addon.zip](https://github.com/besteon/Ironmon-Tracker/releases/download/v0.6.1/AnimatedPokemonModels-Addon.zip) (47 MB)
   - Last updated Aug 19th, 2022 - Fixed: Farfetch'd, Scizor, Scyther, Typhlosion
### Install and Setup
1. Download and extract the required files, using a program such as 7-zip or Windows -> Extract All
2. Open the extracted folder and locate the `pokemonAnimated` folder
3. Move the entire `pokemonAnimated` folder to your Tracker by placing it in the `/ironmon_tracker/images` folder:
   > ![image](https://user-images.githubusercontent.com/4258818/184327263-7bfc2b25-89bb-4228-86a3-221728b9f7f5.png)
4. Reload the Tracker script in the Lua Console, or simply turn it off and on again
5. Now enable the feature by toggling the "Animated Pokemon Popout" setting in the [Tracker Setup](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Settings#tracker-setup) menu, which you can access by clicking the Gear icon ![image](https://user-images.githubusercontent.com/106463662/184146554-f69c05f1-ace5-4ece-b6ef-96a86a8fe0a0.png) near the top of the Ironmon Tracker. 
   - If this option is highlighted in red (or your theme's "Negative Text" color), then the Tracker doesn't detect the `pokemonAnimated` folder. In this case carefully go through the previous steps again and make sure this folder is in the right place, extracted out of the zip file, and that you've reloaded the Tracker script.
      > ![image](https://user-images.githubusercontent.com/106463662/189154810-01140883-5f14-4f46-9f17-291d6cb179de.png)
6. Finally, check out the Usage Notes below for setting up transparency color keys for your stream layout

### Usage Notes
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

