## 1. Download the latest release
### Perform a Fresh Install
   1. Download the latest `Ironmon-Tracker-#.#.#.zip` file at the bottom of the [latest release](https://github.com/besteon/Ironmon-Tracker/releases/latest) page
   2. Extract the contents of the `.zip` file using a program such as 7-zip, or right-click "Extract All" in Windows
      > ![image](https://user-images.githubusercontent.com/4258818/183278070-f7ff3d40-8254-4aeb-90ca-b7acbeef7a80.png)
   3. _Optional_: Move the entire folder somewhere easy to find, such as "My Documents"
      - Note: Avoid keeping the Tracker folder and files inside a OneDrive folder. This often causes issues.

### Upgrade From a Previous Version
   1. Close Bizhawk entirely
   2. Take the **new** Tracker files and move them into your **old** Tracker folder
      - Optional: copying over the `ThemePresets.txt` file is not necessary if you already have one with custom theme presets
   3. When prompted to overwrite file(s), choose "Yes"
   4. Open Bizhawk and [Load the Ironmon Tracker script](https://github.com/besteon/Ironmon-Tracker/wiki/Installation-Guide#2-load-the-ironmon-tracker-script)

#### Notes about Upgrading
   - Upgrading will preserve all of your Tracker's Settings, Themes, and any tracked data (TDAT) for your current game session
   - Depending on what version you are upgrading from, the timing for *when* you perform the upgrade is important:
      - **v0.5.2 or older**: Wait until after you finish your entire current game playthrough before upgrading
      - **v0.5.3 or newer**: You can upgrade at any time, even in the middle of a playthrough, but only outside of battle. End any current battles first and save your game

### Linux Users
   1. You will also want to download and install the [Franklin Gothic Medium](https://fontsgeek.com/fonts/Franklin-Gothic-Medium-Regular) font if you don't have it installed already, otherwise the font size / UI scaling will be all messed up.
   2. If the é character in Pokémon doesn't render correctly, you can try the following:
      1. Disable/Remove the tracker script in the Lua Console if it is currently running.
      2. Go to the `ironmon_tracker` folder within the tracker folder and open `Constants.lua` in a text editor.
      3. Locate the following section of code in the file:
         ```lua
         Constants.Words = {
	         POKEMON = "Pok\233mon",
	         POKE = "Pok\233",
         }
         ```
      4. Try manually replacing `\233` with a direct copy-paste of the é character, save the file and re-load the tracker. See if that renders correctly.
      5. If the above doesn't work, feel free to try other modifications to `Constants.Words.POKEMON` and `Constants.Words.POKE` and see if anything works for you, or at very least you can simply spell it out as "Pokemon" and "Poke" respectively.
      6. If you find something that works, let us know so we can add it here to potentially help others.

## 2. Load the Ironmon Tracker script
   1. Open [Bizhawk 2.8+](https://github.com/TASEmulators/BizHawk/releases/latest/) (EmuHawk.exe) and open a Pokémon game ROM
   2. On Bizhawk, click `Tools -> Lua Console`
      > ![image](https://user-images.githubusercontent.com/4258818/183259257-36493551-bfa0-46df-92c9-d19903bfd68f.png)

   3. If there are any existing Ironmon Tracker scripts, highlight them one at a time and remove them: click the `X` icon button or press the `Delete` key
   4. Click the folder icon or click `Script -> Open Script...`
      > ![image](https://user-images.githubusercontent.com/4258818/183259130-f312bb3b-2454-44e6-85fc-d6e425308367.png)
   5. Locate and select the `Ironmon-Tracker.lua` script file from the new Ironmon-Tracker release folder you downloaded, and open it
      > ![image](https://user-images.githubusercontent.com/4258818/183259095-5a1f0f20-e4b4-4a6c-9031-a6b1684a1980.png)

## 3. Setup the Ironmon Tracker
   1. The Ironmon Tracker should now be loaded an appear on Bizhawk.
   2. At this point, you can load up a game ROM and/or unpause your game.
   3. Click the Gear icon ![image](https://user-images.githubusercontent.com/106463662/184153110-3a7e3e96-454b-4830-b774-c9eb58caac7e.png) near the top of the Ironmon Tracker to edit [tracker settings](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Settings) and customize your Tracker's theme
   4. If you want to use the [quick-load feature](https://github.com/besteon/Ironmon-Tracker/wiki/Quick-load-a-new-ROM) to load up the next seed, then be sure to set this up under Tracker Setup -> Quick-load.
      - Quick-load activates when you press `A + B + START` all at once on your controller

## 4. Start Playing!
   1. Now that you've got everything setup, you're ready to start playing and enjoy using the Tracker.
   2. If this is your first time using it, check out the [Quickstart Guide](https://github.com/besteon/Ironmon-Tracker/wiki/Quickstart-Guide) to learn more about the type of information that it shows as well as all of it's features