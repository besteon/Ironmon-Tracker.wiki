### Installation Guide

1. **Download the release** 
   1. Download the latest `Ironmon-Tracker-X.Y.Z.zip` file at the bottom of the [latest release](https://github.com/besteon/Ironmon-Tracker/releases/latest)
   2. Move the extracted folder somewhere easy to find; anywhere is fine
   3. **If you are Upgrading your tracker** from a previous version, move the following files from your old Ironmon Tracker folder to the new release folder, choose 'Yes' to overwrite
      - `Settings.ini` - This file keeps all of your Tracker settings and themes
      - `*.tdat` - These files store all of the tracked data for your current game's playthrough

2. **Load the Ironmon Tracker script**
   1. Open [Bizhawk 2.8+](https://github.com/TASEmulators/BizHawk/releases/latest/) (EmuHawk.exe) and open a Pokémon game ROM
   2. On Bizhawk, click `Tools -> Lua Console`
      - If there are any existing Ironmon Tracker scripts, highlight them one at a time and remove them: click the `X` icon button or press the `Delete` key
   3. Click the folder icon or click `Script -> Open Script...`
      - ![image](https://user-images.githubusercontent.com/4258818/180903784-0690f15c-6327-477f-9930-cf07bb07a2d3.png) _(Be careful not to click the New file icon)_
   4. Locate and select the `Ironmon-Tracker.lua` script file from the new Ironmon-Tracker release folder you downloaded, and open it

3. **Setup the Ironmon Tracker**
   1. The Ironmon Tracker should now be loaded an appear on Bizhawk. If not, make sure your game isn't paused
   2. Click the Gear icon ![image](https://user-images.githubusercontent.com/4258818/181112754-0fdc3514-c2bc-4842-9dc6-1e0447f57939.png) near the top of the Ironmon Tracker to change options and customize your Tracker's theme
   3. If you want to use the quick-load feature to load up the next seed, then set the `ROMS_FOLDER` to the folder with all of your game ROMs/seeds. Quick-load activates when you press `A + B + SELECT + START` all at once on your controller