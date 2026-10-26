## What are Add-ons?
Occasionally a new feature will get added to the Tracker that is either quite large in file size or requires additional code that needs to be separate from the main project. These are add-ons and are available as an extension to the main project. Information on how to install the add-on to the Ironmon Tracker and any required files/downloads will be available on this page.

## Available Add-ons
 - [Animated Pokemon Pop-out](#animated-pokemon-pop-out)
 - [Custom Code Extensions](#custom-code-extensions)

## Animated Pokemon Pop-out

![image](https://user-images.githubusercontent.com/4258818/184241184-77186359-247e-422c-ace3-3cd4bf905bf5.png)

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
   - **Bizhawk:** Toggle the "Animated Pokemon Popout" setting in the [Tracker Extras](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Settings#tracker-extras) menu, which you can access by clicking the Gear icon near the top of the Ironmon Tracker -> Extras -> Options. 
      - If this option is highlighted in red (or your theme's "Negative Text" color), then the Tracker doesn't detect the `pokemonAnimated` folder. In this case carefully go through the previous steps again and make sure this folder is in the right place, extracted out of the zip file, and that you've reloaded the Tracker script.
         > ![image](https://user-images.githubusercontent.com/106463662/189154810-01140883-5f14-4f46-9f17-291d6cb179de.png)
   - **mGBA:** Toggle the option by entering the command `OPTION "9"` into the scripting console. The option number may have changed, so double-check. You can check if the setting is enabled under the `GENERAL SETUP` sidebar menu.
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

![image](https://user-images.githubusercontent.com/106463662/209175678-fe5393ef-96fd-4bee-bc3d-ddea69ea9a18.png)

## Custom Code Extensions

### About
**Version Compatibility**: v7.3.0+

Extensions allow the Tracker to load and execute custom code that other users have written. These extensions (code file packages) integrate with the Tracker script to allow for any number of customizations, whether they are new features or improvements to existing features. Developers can create and share their own extensions with ease. The possibility of what these scripts can do are limitless, have fun coding!

While custom extensions are not part of the main Tracker project code, they are upgrade-safe! This means that future Tracker updates won't remove these extensions or customizations.

### User-Created Extensions

The following extensions have been verified by the Tracker project team.
> Want to create and share your own custom extension? Open a [GitHub Issue](https://github.com/besteon/Ironmon-Tracker/issues/new?assignees=&labels=Custom+Code+Extension&template=extension.yaml&title=%5BCustom+Code+Extension%5D%3A+) and post your extension idea and/or code.

| Extension | Author | Description | Usage Instructions |
| :---: | :---: | :---: | :---: |
| [Emerald & FireRed Nat. Dex](https://github.com/CyanSMP64/NatDexExtension/releases/latest) | CyanSMP64 | The original ROM hack designed for the IronMON challenge with a total of 1209 different Pokémon. | [Wiki](https://github.com/CyanSMP64/NatDexExtension/wiki) |
| [Roguemon](https://github.com/something-smart/Roguemon-IronmonExtension/releases/latest) | Crozwords & something_smart | Tracker extension for tracking & automating Roguemon rewards & caps. | [README](https://github.com/something-smart/Roguemon-IronmonExtension/blob/main/README.md) |
| [Ironmon Connect](https://ironmonconnect.com/) | WaffleSmacker | Real-time Pokemon challenge run tracking for streamers and viewers | [README](https://github.com/WaffleSmacker/IronmonConnect-IronmonExtension) |
| [Smacker Tracker](https://github.com/WaffleSmacker/SmackerTracker-IronmonExtension/releases/latest) | WaffleSmacker | Keep data from all your Ironmon seeds and view them in a dashboard. | [README](https://github.com/WaffleSmacker/SmackerTracker-IronmonExtension/blob/main/README.md) |
| [Emerald Archipelago](https://github.com/MicheleLeva/ArchipelagoEmeraldExtension/releases/latest) | WollyTD | Tracker extension for compatibility with the Pokémon Emerald ROM generated through [Archipelago](https://archipelago.gg/) | [README](https://github.com/MicheleLeva/ArchipelagoEmeraldExtension/blob/master/README.md) |
| [Auto Pokémon Themes](https://github.com/Fellshadow/Ironmon-Tracker-AutoPokemonThemes/releases/latest) | Fellshadow | Automatically load unique custom themes for each of your lead Pokémon. | [README](https://github.com/Fellshadow/Ironmon-Tracker-AutoPokemonThemes/blob/main/README.md) |
| [Pokémon Stadium Brows](https://github.com/jtigues/BrowsTrackerAddOn/releases/latest) | ninjafriend | Puts eyebrows on all the Pokémon while on the Tracker Screen. | [README](https://github.com/jtigues/BrowsTrackerAddOn) |
| [Walking Pixel Pokémon](https://github.com/UTDZac/IronmonTracker-WalkingPixelPokemon/releases/latest) | eiphzor | Replaces the [Animated Pokémon Pop-out](#animated-pokemon-pop-out) sprites with walking pixel variants from HGSS. | [README](https://github.com/UTDZac/IronmonTracker-WalkingPixelPokemon/blob/main/README.md) |
| [I'm Attached](https://github.com/UTDZac/ImAttached-IronmonExtension/releases/latest) | UTDZac | This simple extension adds a heart button to the Tracker screen, to let you and your viewers know that you're "attached" to your Pokémon. | [README](https://github.com/UTDZac/ImAttached-IronmonExtension/blob/main/README.md) |
| [Auto-Pedometer](https://github.com/jtigues/AutoPedometerTrackerExtension/releases/latest) | ninjafriend | Automatically enables the Tracker's pedometer in Mt. Moon and the Underground Tunnels. | [README](https://github.com/jtigues/AutoPedometerTrackerExtension/blob/main/README.md) |
| [Tourney Point Tracker](https://github.com/UTDZac/CrozwordsTourney-IronmonExtension/releases/latest) | UTDZac | This extension adds extra functionality to the Tracker for counting and displaying points, great for friendly competitions. | [README](https://github.com/UTDZac/CrozwordsTourney-IronmonExtension/blob/main/README.md) |
| [Pokémon Infinite Fusion](https://github.com/UTDZac/InfiniteFusion-IronmonExtension/releases/latest) | UTDZac | Fuse two Pokémon together from the Pokémon Infinite Fusion game. | [README](https://github.com/UTDZac/InfiniteFusion-IronmonExtension/blob/main/README.md) |
| [Calc Atk Dmg Calculator](https://github.com/UTDZac/CalcAtk-IronmonExtension/releases/latest) | UTDZac | Estimate an enemy Pokémon's attacking stat using a reverse damage formula calculation. | [README](https://github.com/UTDZac/CalcAtk-IronmonExtension/blob/main/README.md) |
| [Sprite Is Me](https://github.com/UTDZac/SpriteIsMe-IronmonExtension/releases/latest) | UTDZac | You become the Pokémon! | [README](https://github.com/UTDZac/SpriteIsMe-IronmonExtension/blob/main/README.md) |
| [Death Quotes](https://github.com/UTDZac/DeathQuotes-IronmonExtension/releases/latest) | UTDZac | Let's you change the death quotes that appear on the Game Over screen. | [README](https://github.com/UTDZac/DeathQuotes-IronmonExtension/blob/main/README.md) |
| [Name That Pokemon](https://github.com/ratcityretro/NameThatPokemon-IronmonExtension/releases/latest) | ratcityretro | Using a stream command or a redeem, your chat can automatically queue up names for your Pokémon. | [README](https://github.com/ratcityretro/NameThatPokemon-IronmonExtension/blob/main/README.md) |
| [HP Ruler](https://github.com/WaffleSmacker/IronmonHpRuler-IronmonExtension/releases/latest) | WaffleSmacker | Overlays a fun little ruler on the enemy's HP bar, making it easy to estimate how much HP they have left at a glance. | [README](https://github.com/WaffleSmacker/IronmonHpRuler-IronmonExtension/blob/main/README.md) |
| [Favorites As Sources](https://github.com/UTDZac/FavoritesAsSources-IronmonExtension/releases/latest) | UTDZac | Automatically create and update image sources for your favorite Pokémon to use in streaming software. | [README](https://github.com/UTDZac/FavoritesAsSources-IronmonExtension/blob/main/README.md) |
| [Faster Battle Intro](https://github.com/mdmurphy2/Ironmon-fastforward/releases/latest) | Subwild | This simple extension fast forwards the battle animation. | [README](https://github.com/mdmurphy2/Ironmon-fastforward/blob/main/README.md) |
| [Encounter Automation](https://github.com/jciii91/ironmon-encounter-automation/releases/latest) | jciii91 | Automate encounter searching for IronMon players. (Pivot Hunter) | [README](https://github.com/jciii91/ironmon-encounter-automation/blob/main/README.md) |
| [Safari Info Command](https://github.com/rudypdev/Pivot-IronmonExtension/releases/latest) | rudyp | Adds a Stream Connect command that provides info about the Safari pivot and related items. (FRLG only) | [README](https://github.com/rudypdev/Pivot-IronmonExtension/blob/main/README.md) |
| [Pixel Font](https://github.com/Leopardly/PixelFontExtension/releases/latest) | Leopardly | Replaces the font rendering of the tracker with predefined characters, as a simple solution for Linux users experiencing blurry/badly scaled font | [README](https://github.com/Leopardly/PixelFontExtension/blob/main/README.md)

### Easy Install
1. Click the Gear icon on the Tracker screen to access the settings, then click the "Extensions" button
2. Click the "General" tab
3. Click "Install a new extension"
4. Copy/Paste the GitHub URL of a the extension you want to install into the textbox
5. Click "Install Extension"

![image](https://github.com/user-attachments/assets/72f6956f-10ac-4740-8818-dcabcf3f301d)

### Manual Install and Setup
1. Download any of the [User-Created Extensions](#user-created-extensions) above or create your own using the [`CodeExtensionTemplate.lua.txt`](https://github.com/besteon/Ironmon-Tracker/blob/main/extensions/CodeExtensionTemplate.lua.txt) example
2. Extract the downloaded zip file, using a program such as 7-zip or Windows -> Extract All
3. Move the contents of the extracted folder to the `extensions` folder found in your main Tracker folder
   > ![image](https://user-images.githubusercontent.com/4258818/217638749-918254cf-3871-471b-bc52-4b514a5e049c.png)
4. Click the Gear icon on the Tracker screen to access the settings, then click the "Extensions" button
5. Click the "Install a new extension" button to have the Tracker check for newly installed extensions
6. A pop-up box will appear. If any new extensions are found, it will display that those were installed.
7. Click OK/Cancel.
8. Click the "Extensions" tab, then click on each individual extension to turn it ON (enable).

### Usage Notes
- While it's unlikely that a Tracker update breaks any custom extensions, it is still a possibility given custom code is not maintained by the Tracker project team
- When creating a new custom extension, avoid using spaces or non-English characters/symbols in the filename of your extension; stick with alphanumeric characters only