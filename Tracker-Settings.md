## Navigation Menu
**Click the Gear icon at the top of the Tracker screen to access the Tracker Settings menu**
- Changes you make are stored in the `Settings.ini` file which can be found in your main Tracker folder

<img width="890" height="473" alt="TrackerSettings_9 4 0" src="https://github.com/user-attachments/assets/0a58c733-c40b-4296-b795-8b3d17c65558" />

As of Tracker v9.4.0, the settings screen contains the following menus:

| Menu | Description |
| :-- | :-- |
| [Setup](#tracker-setup) | Configuration options for the main Tracker screen, such as Pokémon icon sets |
| [Extras](#tracker-extras) | Toggles for Tracker extras, such as the [Animated Pokémon popouts](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Add-ons#animated-pokemon-pop-out)<br />Extra features such as viewing randomizer logs and the [Time Machine](https://github.com/besteon/Ironmon-Tracker/wiki/Feature-List#time-machine) |
| [Gameplay](#gameplay-options) | Toggle options for gameplay-related features of the Tracker |
| New Runs | Setup options for the Tracker's [New Runs feature](https://github.com/besteon/Ironmon-Tracker/wiki/New-Runs-Setup)|
| Notebook | Allows you to access notes about Pokémon seen or trainers fought in the game |
| [Theme](#theme-library) | Configuration options for customizing your Tracker's color themes |
| Update | Informs you when an automatic update is available<br />You can also manually check for updates and/or opt-in to dev branch updates |
| Streaming | Allows you to [customize the new game screen](https://github.com/besteon/Ironmon-Tracker/wiki/Streamer-Setup-Tips#customize-the-new-game-screen), particularly useful for streamers |
| Extensions | Allows you to manage [Custom Code Extensions](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Add-ons#custom-code-extensions) |
| Language | Allows you to manage the tracker's displayed language (translations are WIP) |

## Tracker Setup
- Select an icon set for Pokémon from the available options. Click on the pokémon to cycle through random preview pokémon.
- Click on the `Carousel` tab to edit the rotating carousel at the bottom of the tracker screen.
- Click on the `Controls` to edit what buttons are used to toggle the view, or load the next seed. The buttons in this menu are GBA buttons, check your Bizhawk controls config in `Config -> Controllers..` for what these are mapped to.
- Click on [Manage Data](#manage-tracked-data) to manually manage the game data tracked while you play.

<img width="441" height="472" alt="image" src="https://github.com/user-attachments/assets/fc778ac2-658e-45c6-acc2-a87983847223" />
<img width="443" height="476" alt="image" src="https://github.com/user-attachments/assets/3be896f2-ff9c-4802-bef9-694238e34693" />
<img width="439" height="477" alt="image" src="https://github.com/user-attachments/assets/928c6797-00f4-40ab-8d0c-f10ec2451645" />

## Manage Tracked Data

- Contains information on how tracker data is saved and stored.
- Use the "Save Data" button to manually save the tracker data to a `.TDAT` file. This is useful if you wish to start a new game on the same Pokémon version but keep the tracker data from a previous game (for example, switching from FireRed kaizo runs to FireRed survival runs while a kaizo run is still on-going).
- Use the "Load Data" button to manually load in a saved `.TDAT` file.

<img width="443" height="478" alt="image" src="https://github.com/user-attachments/assets/7f41746a-3a2f-43de-94e0-fe19dd33468e" />

## Tracker Extras
- You can enable the [Animated Pokémon popouts feature](https://github.com/besteon/Ironmon-Tracker/wiki/Tracker-Add-ons#animated-pokemon-pop-out), if you have downloaded the required files.
- You can view the log files for the current and the previous randomized seed.
- You can use the [Time Machine](https://github.com/besteon/Ironmon-Tracker/wiki/Feature-List#time-machine) to create/load restore points (in the event of a game freeze, for example).
- Click on `Estimate Pokémon IV Potential` to judge a pokémon similarly to the in-game [stats judge](https://bulbapedia.bulbagarden.net/wiki/Stats_judge).

<img width="444" height="475" alt="image" src="https://github.com/user-attachments/assets/b483d09e-d76b-4461-ac5a-bfaf684a75e6" />
<img width="446" height="478" alt="image" src="https://github.com/user-attachments/assets/2ec62f8f-798a-47f0-ade7-009c1a837fca" />

## Gameplay Options
- You can toggle various gameplay-related features of the tracker.
- `Hide info until summary shown` will make the tracker not display your Pokémon's stats until you check its summary page in-game.
- `Calculate variable damage` will calculate the resulting base power of moves like Low Kick, Eruption, and Flail. If `Determine friendship readiness` is also enabled, the power of Return/Frustration will be shown when they are close to or at max power.
- `Show random move/type data` toggles whether to show randomized move pp, power, accuracy, and/or randomized pokémon types if you are playing with any of those randomization settings. If the setting is disabled they will appear as unknown values.
- `Open Book play mode` will display all information about enemy pokemon, as though you are playing along with the log file for the seed open on the side.

<img width="445" height="473" alt="image" src="https://github.com/user-attachments/assets/517c31ec-6ab5-4e4d-a1c7-0976f55e01a6" />
<img width="438" height="478" alt="image" src="https://github.com/user-attachments/assets/8ec74304-b39b-4764-90e8-c724314eaa9a" />
<img width="446" height="478" alt="image" src="https://github.com/user-attachments/assets/f6a7959b-65eb-45f1-8734-f8ac87f65ef9" />

## Theme Library
- Choose from any of the premade themes in the Theme Library to change your Tracker's appearance.
- Use the "Import" button to load in a theme string.
- Use the "Export button to get a string to copy and share with others!
- Click "Edit Theme Colors" to edit individual colors for any theme, a preview will be shown of the tracker screen as you edit the color.

<img width="440" height="476" alt="image" src="https://github.com/user-attachments/assets/5301c52c-82ad-44f5-9fb6-4912f74a0ca4" />