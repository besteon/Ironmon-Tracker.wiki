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

With Stream Connect, you can use:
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

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/6c55c0c2-1723-48f9-82c3-ccc952d74db8)

## Connect the Tracker
Finally, it's time to connect the Tracker to Streamerbot.

1. Go to the Stream Connect screen overlay: Tracker settings -> Streaming -> Stream Connect.
2. Under the Status tab, click the "Connect" button near the top.
3. If done correctly, the Tracker should establish a connection after a few seconds.
   - If clicking the Connect button still shows a red "X" and "Offline", then the Connection Folder still needs to be "Set".
   - If the status stays yellow "Online: Waiting for connection...", then the Connection Folder is set to the wrong folder, or the Streamerbot application is not currently open and running (try restarting it).

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/822b849b-bcea-4091-8a94-0ec20c7d4d01)

# Manage Events

... WORK IN PROGRESS ...

## Commands

... WORK IN PROGRESS ...

## Rewards

... WORK IN PROGRESS ...

## Game Triggers

... WORK IN PROGRESS ...

# Developer Section

... WORK IN PROGRESS ...

## Integrating with Tracker Extensions

... WORK IN PROGRESS ...

## Connection Folder Override
By default, the Streamerbot application folder contains a "data" folder which is used to share data between Streamerbot and the Tracker. If you want to use a different folder located elsewhere on your computer, you can create an Action in Streamerbot to override this.

**Import the below code into Streamerbot:**

```
U0JBRR+LCAAAAAAABACNU8uO0zAU3SPxD1bWk8p5dNKyQwwDbDoSGkACzcKxb1oLxw6OPZ1q1H/HdpI26QOxSeR77vOce1/fvkEoegbdciWjdyi7CQZeN0qb7wdz2plrLnlt66M9wrN0lkQ9CoY426t/uKckNXiXR03ob9DoXgnmfg+umOYMuiDnR6zZKO09vz3e/ST0ABy7ipIZnuEDwKClmjemB39sQCKQpBTAbtCWC4FUXwSZDSAGFbHCIKqkBOqjUNX1YlRwUBJQ2wDlFQeGuAzG1pYxCd6RL7vvZmRkMmPn0DrLr86CBijAnPn+YJGxFMgiBsKSOE/KKl6SAsdlkpCCFMsCqnSYLYT9sWA9ddIKMbb3MzrEaAsT5IUKy+Beq/ozb43SuwtOgyAfjjzcuXF6YSYdrLWyzVi8L9LAWpNAx9iRiC3ZtV+tvFBPE8lU/Z72OlVEtBPc6UGt1iDNJdRovl67DRhze8LviOO8KJYl5EmcLXIS5+4blxgXcQbzChdVXuLydtx4V2LXeEIKfHuKXGX64tBjeH98PE2IOt+US9O41TZckp4yfFr5mWjuO1v1Uh5X2it5LmQIavwdtebqOK2ymvp0yXk5ERYxWj2sPp7l7Zhncww0kJ7k1H2KPF5UiaOfUMjmdDHHy+wsdAt8vfGyu7O+okqSpqfIsJUndxGwfyvGJYMXX+7/pfrkiwW9nqZLKwRpWmAjfID7hIN/d8eTFC68rt1ZTI2G1/2ih1Quzf4vbS0tFJgFAAA=
```

This will create a new Action for you with a trigger and a sub-action. Double-click the sub-action to change the override value, replacing "NONE" with the full folder path to the folder you wish to use.

![image](https://github.com/besteon/Ironmon-Tracker/assets/4258818/407a0c04-5f4a-4488-994a-ad81c66deb85)