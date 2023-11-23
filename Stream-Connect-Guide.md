# Stream Connect Guide
- [What is Stream Connect?](#what-is-stream-connect)
- [Install and Setup: Text Mode](#install-and-setup-text-mode)
- [Manage Events](#manage-events)
   - [Commands](#commands)
   - [Rewards](#rewards)
   - [Game Triggers](#game-triggers)
- [Developer Section](#developer-section)
   - [Integrating with Tracker Extensions](#integrating-with-tracker-extensions)
   - [Connection Folder Override](#connection-folder-override)

# What is Stream Connect
Stream Connect is a feature of the Ironmon Tracker that allows the Tracker to communicate with external programs, such as Streamerbot. It does so using a custom built network framework.

With Stream Connect, you and your stream viewers can use:
- **Chat Commands**: Twitch viewers can use chat commands to get data from the Tracker
- **Channel Point Redeems**: Twitch viewers can redeem rewards on your channel for fun Tracker effects
- **In-Game Events**: Build custom Streamerbot triggers using a Tracker extension to respond to in-game changes, like defeating a Gym Leader.

# Install and Setup: Text Mode
For now, the only supported network connection mode is through Text.

## Install Streamerbot
1. If you haven't already, download the Streamerbot application on your computer. [Download link](https://streamer.bot/downloads)
   - When you do, **avoid putting Streamerbot in a folder that syncs to the cloud, such as OneDrive or Dropbox.**
   - The Text mode makes frequent updates to text files on your computer; if you have them syncing to the cloud this can 1) prevent the network from working and 2) use a lot of data on your internet connection.
   - If you can't avoid putting it on a cloud-sync folder, you can [define an override](#connection-folder-override) for the Tracker to use instead.
2. After you download and extract the zip file, you can open the Streamerbot application, `Streamer.bot.exe`, from the extracted folder. Take note of the other folders nearby, we'll come back to these later.
3. Connect your Twitch account to Streamerbot by logging in. Click the "Platforms" tab near the top, then "Twitch", then "Accounts". If you have a bot account, connect that too. Learn more about setting up a [secondary bot account here](https://help.twitch.tv/s/article/creating-an-account-with-twitch?language=en_US#AdditionalAccounts).

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/1bb5c99b-0006-48ed-84bc-ccb595d15bc4)

## Setup Stream Connect on Streamerbot
Open Bizhawk, your Pokémon game, and the Ironmon Tracker.

1. Click the Tracker settings gear icon -> Streaming -> Stream Connect.
2. Under the Status tab, click "Get Streamerbot Code", then import the code string using Streamerbot's Import button.
   - To import in Streamerbot, click the "Import" button at the top of the Streamerbot application. Paste the code string in the top-most box. Then click Import / OK.
   - **Be sure to restart Streamerbot after importing.** This is required each time you import code from the Tracker.
3. Next to the Connection Folder, click the "Set" button. Then locate the "data" folder found inside your Streamerbot folder. Click on any JSON file in that folder and hit OK.
   - Example: `\Documents\Streamer.bot-x64-0.1.19\data\`

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/6c55c0c2-1723-48f9-82c3-ccc952d74db8)

## Connect the Tracker
Finally, it's time to connect the Tracker to Streamerbot.

1. Go to the Stream Connect screen overlay: Tracker settings -> Streaming -> Stream Connect.
2. Under the Status tab, click the "Connect" button near the top.
3. If done correctly, the Tracker should establish a connection after a few seconds.
   - If clicking the Connect button still shows a red "X" and "Offline", then the Connection Folder still needs to be "Set".
   - If the status stays yellow "Online: Waiting for connection...", then the Connection Folder is set to the wrong folder, or the Streamerbot application is not currently open and running (try restarting it).

> Note: By default, the Tracker will automatically try and connect each time it starts up. You can disable this by unchecking the "Auto-connect on startup" option. If you do, however, then the Tracker will not connect when you load a new game through the [New Runs](https://github.com/besteon/Ironmon-Tracker/wiki/New-Runs-Setup) Tracker feature.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/822b849b-bcea-4091-8a94-0ec20c7d4d01)

# Manage Events
The Tracker uses "events" to send information back to Twitch chat and change what's shown on the Tracker itself. Any external source (e.g. Streamerbot) or internal source (e.g. custom Tracker extensions) can trigger an event on the Tracker.

**Example Events:**
- Someone on your stream uses a channel point redeem to pick the left starter ball in the lab.
- Someone enters the chat command `!ability` to see info about you lead Pokémon's ability, displayed as text in chat.
- Someone enters the chat command `!heals` to see all of the healing items in your bag, displayed as text in chat.

## Commands
This screen shows all available chat commands commands that your stream viewers can use to communicate with the Tracker. The command description is on top (e.g. "Ability Info") while the command itself is below it (e.g. "!ability")

- You can **enable/disable** any individual command by clicking the checkbox on the left. Disabled commands won't be processed by the Tracker, and no response will be given if anyone tries to use it.
- You can **rename** any command if you want, but it's recommended to leave them as default. Renaming can be helpful if you have other chatbots with similar command names.
   - Note: commands must start with the character `!`, followed by any alpha-numeric combination; no spaces. 
- Click the "**Role Permissions**" to change who is allowed to use your commands. By default, everyone can use them, however for larger streams you may find restricting commands to only a certain sub-group of chat viewers is ideal.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/1582768b-41a9-451e-bebc-bd879160687f)

## Rewards
This screen shows all available channel point redeems that your stream viewers can use to interact with the Tracker. The reward description and function is on top (e.g. "Change Tracker Theme"), and the Twitch reward it's linked up to on your channel will be shown below it.

Reward events are optional to use; add as few or as many as you link. In order to use these Rewards events, you'll first need to link them to your Twitch Channel Rewards. In this way, when a stream viewer redeems a reward, the Tracker will detect that event and perform the associated action or change.

- **To link a reward, click the "Add" button next to the reward event you want to use**. Then select your Twitch channel point redeem to link it to. If you don't have one yet you want to use, simply create one through Twitch dashboard or Streamerbot "Channel Point Rewards"
   > Note: It's recommended to create or move your existing Twitch rewards to Streamerbot if you want automatically fulfill/cancel redeems for you.
- You can **enable/disable** any individual reward by clicking the checkbox on the left. Disabling a reward on the Tracker won't disable it on your Twitch rewards list, so you may want to disable it there too. 
- You can also change the "**Options**" for each individual reward, such as sending a message if the reward was successfully completed or allowing the Tracker/Streamerbot to fulfill or cancel the Twitch redemption for you.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/6ad6a105-ae28-4b5c-8cc4-3c1dab54bcbd)

## Game Triggers

Unlike chat commands or stream rewards, game events are triggered from the Pokémon game itself. At the moment, there aren't any game events available by default.

They can, however, be added through custom Tracker extensions. See the [Integrating with Tracker Extensions](#integrating-with-tracker-extensions) section below.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/078585d8-684e-48dd-952a-204b3c67bc72)

# Developer Section

The Stream Connect feature offers a handful of developer options for those knowledgeable with Tracker Code or who are more familiar with Streamerbot. Read more about them below.

## Integrating with Tracker Extensions

Custom Tracker extensions can add new Stream Connect events to enhance your stream viewers experience.

To add a new event, add code to your extension's `startup` function:
- For chat commands or stream rewards, use `EventHandler.addNewEvent(event)`
- For game triggers, use `EventHandler.addNewGameEvent(eventKey, fulfillFunc, name)`

You'll also want to remove this event when the extension is disabled. To do so, simply add this code to your extensions `unload` function: `EventHandler.removeEvent(eventKey)`

Command and Reward events will trigger automatically when a stream viewer uses them. For Game events, the Tracker extension will need to trigger these itself, based on whatever conditions you decide on. To trigger game events, use: `EventHandler.triggerEvent(eventKey, input)`

For more information on these Tracker code functions, check out the [code documentation on Github](https://github.com/besteon/Ironmon-Tracker/tree/main/ironmon_tracker/network/EventHandler.lua#L62-L125).

### Example Tracker Extension
My Custom In-Game Events: `CustomStreamEvents.lua` [(Download Link)](#)

## Connection Folder Override
By default, the Streamerbot application folder contains a "data" folder which is used to share data between Streamerbot and the Tracker. If you want to use a different folder located elsewhere on your computer, you can create an Action in Streamerbot to override this.

This will create a new Action for you with a trigger and a sub-action. Double-click the sub-action to change the override value, replacing "NONE" with the full folder path to the folder you wish to use.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/407a0c04-5f4a-4488-994a-ad81c66deb85)

### Import the below code into Streamerbot:

```
U0JBRR+LCAAAAAAABACNU8uO0zAU3SPxD1bWk8p5dNKyQwwDbDoSGkACzcKxb1oLxw6OPZ1q1H/HdpI26QOxSeR77vOce1/fvkEoegbdciWjdyi7CQZeN0qb7wdz2plrLnlt66M9wrN0lkQ9CoY426t/uKckNXiXR03ob9DoXgnmfg+umOYMuiDnR6zZKO09vz3e/ST0ABy7ipIZnuEDwKClmjemB39sQCKQpBTAbtCWC4FUXwSZDSAGFbHCIKqkBOqjUNX1YlRwUBJQ2wDlFQeGuAzG1pYxCd6RL7vvZmRkMmPn0DrLr86CBijAnPn+YJGxFMgiBsKSOE/KKl6SAsdlkpCCFMsCqnSYLYT9sWA9ddIKMbb3MzrEaAsT5IUKy+Beq/ozb43SuwtOgyAfjjzcuXF6YSYdrLWyzVi8L9LAWpNAx9iRiC3ZtV+tvFBPE8lU/Z72OlVEtBPc6UGt1iDNJdRovl67DRhze8LviOO8KJYl5EmcLXIS5+4blxgXcQbzChdVXuLydtx4V2LXeEIKfHuKXGX64tBjeH98PE2IOt+US9O41TZckp4yfFr5mWjuO1v1Uh5X2it5LmQIavwdtebqOK2ymvp0yXk5ERYxWj2sPp7l7Zhncww0kJ7k1H2KPF5UiaOfUMjmdDHHy+wsdAt8vfGyu7O+okqSpqfIsJUndxGwfyvGJYMXX+7/pfrkiwW9nqZLKwRpWmAjfID7hIN/d8eTFC68rt1ZTI2G1/2ih1Quzf4vbS0tFJgFAAA=
```