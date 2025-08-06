# PbP Activity Tracker (Premium)

**Note:** The PbP Activity Tracker is a premium feature.

The Activity Tracker is a powerful tool designed specifically to address one of the biggest challenges in Play-by-Post (PbP) TTRPGs: **maintaining game pace.** In the slow-moving, asynchronous world of PbP, it can be difficult for a Game Master to track who has posted recently and to know when a game has stalled. This feature provides an automated solution to that problem.

---
### What The Feature Does

The PbP Activity Tracker allows a GM to monitor posting activity within their game channels and have Scryarc send gentle, automated reminders when a channel goes quiet for too long. It helps keep the story moving without requiring the GM to constantly check post times and manually nudge players.

Because this feature requires the bot to constantly monitor channel activity and manage timers in the background, it adds a significant processing load. This continuous operational cost is why the Activity Tracker is a premium feature.

---
### How It Works

The system is managed through a simple suite of commands available to Game Masters within their game channels.

#### **Tracking Activity**
* **Command:** `/activity track`
* **How it Works:** A GM can use this command in one of their main in-character channels. The bot will prompt for a duration (e.g., 48 hours, 3 days). Scryarc will then monitor the channel. If no new messages are sent by anyone within that time frame, the bot will automatically post a pre-written, friendly reminder message in the game's out-of-character channel.

#### **Generating a Report**
* **Command:** `/activity report`
* **How it Works:** A GM can use this command at any time to get an instant overview of player activity. The bot will generate and send a private (ephemeral) message to the GM that lists all players with the game-specific role and shows the date and time of their last post in the game's channels. This makes it easy to see at a glance who is up-to-date and who might need a gentle nudge.

---
### Where to Next?
* Learn about all the admin commands: [[Detailed Guide: /config|Detailed Guide: /config]]
* See how premium features compare: [[Free vs. Premium Tiers|Free vs. Premium Tiers]]