## Contents
- [Common questions and responses](#common-questions-and-responses)
   - ["Will the tracker show my pokémon's EVs/IVs"](#will-the-tracker-show-my-pok%C3%A9mons-evsivs)
   - ["How do I separate the tracker and game on my stream layout?"](#how-do-i-separate-the-tracker-and-game-on-my-stream-layout)
- [Common errors and solutions](#common-errors-and-solutions)
   - ["Nothing happens and no error messages or output is shown in the Lua Console"](#nothing-happens-and-no-error-messages-or-output-is-shown-in-the-lua-console)
   - ["Can't have lua running in two host threads at a time!"](#cant-have-lua-running-in-two-host-threads-at-a-time)
   - ["I saved in-game and used the tracker to generate a new seed, now my old in-game save is showing on new seeds"](#i-saved-in-game-and-used-the-tracker-to-generate-a-new-seed-now-my-old-in-game-save-is-showing-on-new-seeds)
- [Quick-Load randomization errors](#quick-load-randomization-errors)
   - ["Invalid maximum heap size: -Xmx4608M"](#invalid-maximum-heap-size--xmx4608m)
   - ["java.lang.UnsupportedOperationException: Cannot read settings from a newer version of the randomizer."](#javalangunsupportedoperationexception-cannot-read-settings-from-a-newer-version-of-the-randomizer)

---

## Common questions and responses

### "Will the tracker show my pokémon's EVs/IVs"

- No, that data is not available to the player in-game so the tracker will not reveal it.

---

### "How do I separate the tracker and game on my stream layout?"

- Make multiple window captures of Bizhawk in OBS/alternative.
- Crop one capture to just the game screen (hold Alt and drag from the edges to crop) and the other capture to just the tracker.
- This will result in separate sources that you can move around and resize however you like for your layout.

---

## Common errors and solutions

### "Nothing happens and no error messages or output is shown in the Lua Console"

> ![image](https://user-images.githubusercontent.com/106463662/199059153-73b2e0b8-5f32-470b-8775-a98d38213e1c.png)

**Cause:**
- The `Ironmon-Tracker.lua` script was erased or overwritten, this often occurs when clicking the NEW button instead of OPEN.
- You can confirm this is the case by checking the filesize of the `Ironmon-Tracker.lua` file. If it is 0KB or 1KB then it's been overwritten.
   > ![image](https://user-images.githubusercontent.com/106463662/199059381-e72a5b2e-a155-496c-baa5-34674d709122.png)

**Fix:**
- Download the Tracker again from the release and replace your existing files.
- Be sure to carefully click on `Script -> Open Script` in the Lua Console to load the tracker.

---

### "Can't have lua running in two host threads at a time!"

**Cause:**
- Having the "Autoload Last Slot" toggle turned on in `File -> Load State` when quick-loading seeds with savestates.

**Fix:**
- Disable the "Autoload Last Slot" toggle.
- You can instead bind a hotkey to load savestates in `Config -> Hotkeys -> Save States`, and press this hotkey after loading the next seed to load the savestate.

---

### "I saved in-game and used the tracker to generate a new seed, now my old in-game save is showing on new seeds"

**Cause:**
- Emulators usually match saves (in-game and savestates) to ROMs by filename.
- Since the tracker re-uses the same filename for its auto-generated seeds, in-game saves and savestates will carry over since Bizhawk "thinks" it's the same ROM.

**Fix:**
- Press `Up + B + Select` on the title screen of the game, you should see a menu like below to delete the in-game save.
   > ![Testing Maps 2022-09-14 12 17 12](https://user-images.githubusercontent.com/106463662/190140655-bcd2da74-1c35-44cb-8fb2-7b2499d0d414.png)
- If you don't want to have to keep doing this, you could use savestates to save progress mid-run instead, which would still carry between seeds but not show on the main menu / be as intrusive.

---

## Quick-Load randomization errors
> Meanings of common errors shown in the `RandomizerErrorLog.txt` file

### "Invalid maximum heap size: -Xmx4608M"

**Cause:**
- You don't have 64-bit offline Java installed.

**Fix:**
- Download and install 64-bit offline Java from the [official website](https://www.java.com/en/download/manual.jsp).
- If you currently have another version of Java installed you may want to uninstall it completely before installing 64-bit offline Java, in case they interfere with each other.

---

### "java.lang.UnsupportedOperationException: Cannot read settings from a newer version of the randomizer."

**Cause:**
- The `randomizer.jar` file you have provided is an older version of the randomizer than what the chosen settings file is for.

**Fix 1:**
- Update your randomizer to the [latest version](https://github.com/Ajarmar/universal-pokemon-randomizer-zx/releases/latest).

**Fix 2:**
- Open your own randomizer version. Load up your ROM and the right randomization settings using e.g. a settings string from the Ironmon Discord.
- Click on "Save Settings" to save a `.rnqs` settings file.
- Select your new `.rnqs` file for the settings file option in the tracker quick-load settings.

