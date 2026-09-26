## Contents

1. [Download the latest release](#step-1-download-the-latest-release)
   1. [Already have the Tracker?](#already-have-the-tracker)
   2. [Easy/Express Install Method](#easyexpress-install-method)
   3. [Manual Install Method](#manual-install-method)
2. [Load the Tracker script into your emulator](#step-2-load-the-tracker-script-into-your-emulator)
   1. [Install for Bizhawk](#install-for-bizhawk)
      - [Notes for Linux Users](#notes-for-linux-users)
      - [Note for Parallels on Mac OS Users](#note-for-parallels-on-mac-os-users)
   2. [Install for mGBA](#install-for-mgba)
3. [Setup the Ironmon Tracker](#step-3-setup-the-ironmon-tracker)
4. [Start Playing!](#step-4-start-playing)

## Step 1: Download the latest release

### Already have the Tracker?

   1. If you already have the Ironmon Tracker and are on version 7.0.0 or higher, you can automatically update to the latest Tracker version using the Tracker itself
   2. To do so, open your emulator with a game ROM and the Ironmon Tracker loaded
   3. Click the Gear icon at the top of the Tracker screen, then click Update. You may have to click "Check for Updates"
   4. Click "Update automatically", wait for the update to download and install, then click "Restart Tracker"
      > ![image](https://user-images.githubusercontent.com/4258818/209233666-9ec3ae38-fc94-4567-9d76-eb4849e7c611.png)
   5. If something doesn't work quite right, you can try the alternative method.
      1. Restart the emulator and Lua scripting window, and remove any active Tracker scripts
      2. Load the `UpdateOrInstall.lua` file from the Tracker folder or [latest release](https://github.com/besteon/Ironmon-Tracker/releases/latest) page
      3. Follow the prompts to complete installation

### Easy/Express Install Method

   1. Download the `UpdateOrInstall.lua` file at the bottom of the [latest release](https://github.com/besteon/Ironmon-Tracker/releases/latest) page
   2. Move the downloaded file to the folder in which you want the Tracker to be installed
      - Note: **Do not place inside a OneDrive folder** or similar cloud storage folder
   3. Open up your emulator (Bizhawk/mGBA)
   4. From the menus at the top, locate and open the Lua Console / Lua Scripting Window
   5. Load the script file you downloaded: `UpdateOrInstall.lua`
   6. Follow the prompts to complete installation

### Manual Install Method

   1. Download the latest `Ironmon-Tracker-#.#.#.zip` file at the bottom of the [latest release](https://github.com/besteon/Ironmon-Tracker/releases/latest) page
   2. Extract the contents of the `.zip` file with right-click -> "Extract All" in Windows, or by using a program such as 7-zip
      > ![image](https://user-images.githubusercontent.com/4258818/183278070-f7ff3d40-8254-4aeb-90ca-b7acbeef7a80.png)
   3. _Optional_: Move the **entire** folder somewhere easy to find, such as "Documents". Avoid the following:
      - **OneDrive** folders (Note that OneDrive can take over your user folders such as "Desktop" and "Documents").
         - `C:\Users\username\OneDrive\Desktop\Tracker` will not work as OneDrive will restrict access to the Tracker's files.
      - Filepaths where any folder name has non-english characters such as ü and é.
         - `C:\Users\üsernáme\Pokémon\Tracker\` will not work as the Tracker is unable to handle non-english characters when looking for its files.
      - System folders.
         - Directly on `C:\` or in `C:\Program Files` will not work as the Operating System can restrict access to files in these locations.

## Step 2: Load the Tracker script into your emulator

### Install for Bizhawk

   1. If you haven't already, download the [latest Bizhawk version](https://github.com/TASEmulators/BizHawk/releases/latest/) (2.8 or higher is required) and [install necessary prereqs](https://github.com/TASEmulators/BizHawk-Prereqs/releases/latest/)
   2. Open the Bizhawk emulator _(EmuHawk.exe)_ and load a Pokémon game ROM (See supported games [here](https://github.com/besteon/Ironmon-Tracker#supported-games).)
   3. In the Bizhawk menus at the top, click `Tools -> Lua Console`
      > ![image](https://user-images.githubusercontent.com/4258818/183259257-36493551-bfa0-46df-92c9-d19903bfd68f.png)
   4. If there are any existing Ironmon Tracker scripts, highlight them one at a time and remove them: click the `X` icon button or press the `Delete` key
   5. Click `Script -> Open Script...` or press `Ctrl+O`
      > ![image](https://user-images.githubusercontent.com/4258818/195912340-c5082d0c-74d8-4285-9273-f3a245f79b27.png)
   6. Locate and select the `Ironmon-Tracker.lua` script file from the new Ironmon-Tracker release folder you downloaded, and open it
      > ![image](https://user-images.githubusercontent.com/4258818/183259095-5a1f0f20-e4b4-4a6c-9031-a6b1684a1980.png)
   7. The Ironmon Tracker should now be loaded and appear on Bizhawk
      - If you haven't loaded a ROM yet, the Lua Console should look something like this:
         > ![image](https://github.com/besteon/Ironmon-Tracker/assets/106463662/743e0213-4346-4290-9bb6-90179fbd9430)
      - Once you load a ROM, then it should look something like this:
         > ![image](https://github.com/besteon/Ironmon-Tracker/assets/106463662/0a6b409c-5039-47cd-bd71-380a27821add)
      - If you see no output at all, see [here](https://github.com/besteon/Ironmon-Tracker/wiki/FAQ-&-Troubleshooting#nothing-happens-and-no-error-messages-or-output-is-shown-in-the-lua-console) as you may have accidentally clicked on `New Script` instead of `Open Script`

### Notes for Linux Users

>[!NOTE]
>It is recommended to use Bizhawk 2.9 or later due to a number of compatibility updates allowing many of the Tracker features to work. Bizhawk 2.8 may cause unexpected issues.

We have seen some users attempt to run the Windows build of Bizhawk under Wine/Proton, resulting in certain icons on the Tracker like the physical/special move icons not being rendered at all. Running Bizhawk in this way is not supported by the Bizhawk devs, and it is recommended instead to use the Linux build of Bizhawk and follow the [instructions on their main README](https://github.com/TASEmulators/BizHawk#unix).

The Ironmon Tracker uses the [Franklin Gothic Medium](https://fontsgeek.com/fonts/Franklin-Gothic-Medium-Regular) font. It is recommended to download and install this as other fonts may not display correctly.

If you have blurry or badly scaled font even after installing the above font, this has been brought up to the Bizhawk devs [here](https://github.com/TASEmulators/BizHawk/issues/1430#issuecomment-1920460686). Until there is a fix in Bizhawk itself (or its dependencies), there are a couple of workarounds the Ironmon community have come up with:
  - A simple solution is Leopardly's [Pixel Font](https://github.com/Leopardly/PixelFontExtension) extension, which replaces the tracker's font rendering with predefined characters.
    > See more about tracker extensions in general [here](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Add-ons#custom-code-extensions)
  - Others have also had success by running Bizhawk within a container, such as champred's [IronDECK](https://github.com/champred/ironDECK).

### Note for Parallels on Mac OS Users

Very occasionally we've seen people attempting to run Bizhawk on Mac OS via Parallels Desktop and having issues (particularly file permission issues like "unable to save custom theme" errors). While we're not too familiar with using Parallels or how to set things up there, usually what fixed the issues for these people is putting the tracker folder on "This PC" instead of "Documents" / elsewhere.

### Install for mGBA

>[!NOTE]
>The mGBA version of the tracker is text-based in the scripting window itself due to current limitations with mGBA's lua scripting. It cannot currently be drawn on the emulator window like on Bizhawk

   1. If you haven't already, download the [latest mGBA version](https://mgba.io/downloads.html) (0.10.0 or higher is required)
   2. Open the mGBA emulator and load a Pokémon game ROM (See supported games [here](https://github.com/besteon/Ironmon-Tracker#supported-games).)
   3. From the emulator menus at the top, click `Tools -> Scripting`
      > ![image](https://user-images.githubusercontent.com/106463662/216153538-206a8c25-f761-4ece-81ec-149e7c91c5fd.png)
   4. In the console window, click `File -> Load Script`
      > ![image](https://user-images.githubusercontent.com/106463662/216153577-a4e13ea7-cf4f-429c-a6e4-66df7dec3623.png)
   5. Then locate the `Ironmon-Tracker.lua` file in the Tracker folder, and open it
      > ![image](https://user-images.githubusercontent.com/4258818/183259095-5a1f0f20-e4b4-4a6c-9031-a6b1684a1980.png)
   6. Once the tracker is loaded and you've loaded a ROM into mGBA the scripting window should look something like this:
      > ![image](https://github.com/besteon/Ironmon-Tracker/assets/106463662/e8e72e77-f635-4940-b6d6-bbad47657956)

## Step 3: Setup the Ironmon Tracker

   1. At this point, you can load up a game ROM and/or unpause your game if you haven't already
   2. Select your Tracker settings and theme:
      - If you are using **Bizhawk**, click the Gear icon near the top of the Ironmon Tracker screen to edit [tracker settings](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Settings) and customize your Tracker's theme
         > ![SettingsGear](https://user-images.githubusercontent.com/106463662/227987938-c9e42a52-f33d-436a-a989-ce36536d136f.png)
      - If you are using **mGBA**, click on the different screens that appear on the left sidebar to see available options. You can turn an option ON or OFF by typing a command into the bottom of the script window. For example: `OPTION "2"` will toggle the option labeled with #2 to ON/OFF.
   3. If you want to use the [New Runs feature](https://github.com/besteon/Ironmon-Tracker/wiki/New-Runs-Setup) to load up the next seed, then be sure to set this up under Tracker Setup -> New Runs
      - When you activate the Tracker's New Runs feature, it automatically creates a new randomized ROM or loads the next one from a batch you provide
      - Load a New Run by pressing and holding `A + B + START` all at once on your controller

## Step 4: Start Playing!

   1. Now that you've got everything setup, you're ready to start playing and enjoy using the Tracker
   2. If this is your first time using it, check out the [Quickstart Guide](https://github.com/besteon/Ironmon-Tracker/wiki/Quickstart-Guide) to learn more about the type of information that it shows as well as all of it's features
   3. If you are a streamer, check out our [Streamer Setup Tips](https://github.com/besteon/Ironmon-Tracker/wiki/Streamer-Setup-Tips)!