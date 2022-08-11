## Common questions and responses

---

Question: "Will the tracker show my pokémon's EVs/IVs"

Answer: No, that data is not available to the player in-game so the tracker will not reveal it.

## Common errors and solutions

---

Error: `Nothing happens and no error messages or output is shown in the Lua Console`

Cause: The `Ironmon-Tracker.lua` script was erased or overwritten. This often occurs when clicking the NEW button instead of OPEN.

Fix: Download the Tracker again from the release and replace your existing files.

---

Error: `Can't have lua running in two host threads at a time!`

Cause 1: Outdated version of Bizhawk.

Fix: Use [Bizhawk emulator](https://tasvideos.org/BizHawk/ReleaseHistory) version 2.8 or higher.

Cause 2: Having the "Autoload Last Slot" toggle turned on in `File -> Load State` when quick-loading seeds with savestates.

Fix: Disable the "Autoload Last Slot" toggle.