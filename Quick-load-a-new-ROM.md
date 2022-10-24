## Quick-load a new ROM
The Ironmon Tracker offers a feature to allow you to Quick-load (reset) a new ROM. This is especially helpful if you are playing a randomized Pokémon game and want to restart your game to a different randomized ROM with different Pokémon.

> NOTE: To activate the Quick-load reset, press the `A + B + Start` buttons all-at-once on your controller. These use the same buttons you mapped in the Bizhawk emulator under Bizhawk -> Config -> Controllers.

### Setup
To setup the Quick-load feature, click on the Gear icon ![image](https://user-images.githubusercontent.com/106463662/184146554-f69c05f1-ace5-4ece-b6ef-96a86a8fe0a0.png) on the Tracker screen to access the settings menu. Then navigate to `Tracker Setup` -> `Quick-load`.

**The Quick-load feature offers two different ways use it, each requiring it's own setup:**
1. From a set of premade ROMs stored in a folder
2. By automatically generating a new randomized ROM each time

![image](https://user-images.githubusercontent.com/4258818/186506615-bfa9da6a-deaf-46b1-83e5-0667995b610e.png)

### Option 1: Quick-load from a set of premade ROMs
You can create a bunch of seeds (ROMs) ahead of time, and then use a button combination to instantly restart your game to load the next seed in order. For example, if you are currently playing the seed "Fire Red 103" then a quick-load reset will attempt to load up the ROM `Fire Red 104.gba`

To setup this feature, you'll need to:
   1. Tell the Tracker where your ROMs folder is, the folder that contains all your randomized seeds. Click the SET button and select any of your seeds in the folder you want to set, the Tracker will use this folder when looking for the next seed to load up.
   2. Next, make sure all of your seeds are in a numerical order. For example: you can start at 13 with a file name like `kaizo13.gba`. Pressing the button combination would then load `kaizo14.gba`. Press it again and `kaizo15.gba` is loaded, and so on.
   3. Finally, make sure the ROM you currently have loaded is a ROM in this folder. If you're unsure, simply close your current ROM through Bizhawk, then open a ROM from this folder.

### Option 2: Quick-load by auto-generating a new ROM each time
You can setup the Tracker to use the Randomizer ZX program, along with randomization settings and a source game ROM, to generate a new ROM for you when you activate Quick-load reset. This uses the same process that the Randomizer ZX batch randomization feature uses and takes about 2-4 seconds depending on your computer's hardware.

**Requirements to use this feature:**
- You must have [Java - 64-bit Offline](https://www.java.com/en/download/manual.jsp) version installed
- If you use the Settings files that come preloaded with the Tracker, you must use a matching Randomizer ZX version (`.jar` file)
   - The preloaded Settings files are created with the [latest Randomizer ZX program](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/releases/latest), currently v4.5.1

> NOTE: If you notice old save data from a previous game keeps appearing, you can clear it out by pressing the following button combo on the opening screen before starting a game: `SELECT + UP + B` 

To setup this feature, you'll need to:
   1. Click the SET button for "Randomizer JAR". A file prompt will appear asking you to select the `.jar` file used by your randomizer program, usually named: `PokeRandoZX.jar`
   2. Click the SET button for "Source ROM". A file prompt will appear asking you to select the `.gba` file which will be used by the randomizer program. This is usually a vanilla, unmodified Pokémon game ROM; do *not* use an already randomized ROM
   3. Click the SET button for "Settings File". A file prompt will appear asking you to select one of the preloaded IronMon rule sets, or you choose your own Randomizer Settings file ending in `.rnqs`

As each setup requirement is completed (a file has been properly selected) a check mark will appear to indicate that it has been setup properly. The Quick-load feature is ready for use once all required files have check marks. If you encounter any errors when using the Quick-load feature, double-check that each file is the correct file (note the file extension).