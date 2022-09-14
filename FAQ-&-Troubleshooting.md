## Common questions and responses

---

**Question:** "Will the tracker show my pokémon's EVs/IVs"

**Answer:** No, that data is not available to the player in-game so the tracker will not reveal it.

---

**Question:** "How do I separate the tracker and game on my stream layout?"

**Answer:** Make multiple window captures of Bizhawk. Crop one capture to just the game screen and the other capture to the tracker. This will result in separate sources that you can move around and resize however you like for your layout.

## Common errors and solutions

---

**Error:** `Nothing happens and no error messages or output is shown in the Lua Console`

**Cause:** The `Ironmon-Tracker.lua` script was erased or overwritten. This often occurs when clicking the NEW button instead of OPEN.

**Fix:** Download the Tracker again from the release and replace your existing files.

---

**Error:** `Can't have lua running in two host threads at a time!`

**Cause 1:** Outdated version of Bizhawk.

**Fix:** Use [Bizhawk emulator](https://tasvideos.org/BizHawk/ReleaseHistory) version 2.8 or higher.

**Cause 2:** Having the "Autoload Last Slot" toggle turned on in `File -> Load State` when quick-loading seeds with savestates.

**Fix:** Disable the "Autoload Last Slot" toggle. Alternatively, you can bind a hotkey to load savestates in `Config -> Hotkeys -> Save States`, and press this hotkey after loading the next seed.

---

**Error:** `I saved in-game and used the tracker to generate a new seed, now my old in-game save is showing on new seeds`

**Cause:** Emulators usually match saves (in-game and savestates) to ROMs by filename. Since the tracker re-uses the same filename for its auto-generated seeds, in-game saves and savestates will carry over since Bizhawk "thinks" it's the same ROM.

**Fix:** Press `Up + B + Select` on the title screen of the game, you should see a menu like below to delete the in-game save.

> ![Testing Maps 2022-09-14 12 17 12](https://user-images.githubusercontent.com/106463662/190140655-bcd2da74-1c35-44cb-8fb2-7b2499d0d414.png)
