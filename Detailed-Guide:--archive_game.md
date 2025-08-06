# Detailed Guide: /archive_game

The `/archive_game` command is the primary tool for concluding a campaign on your server. It provides a clean and simple way to officially mark a game as "finished," which is crucial for server organization and for managing your active game slots.

---
### Purpose of Archiving

Archiving a game does **not** delete its channels. Instead, it serves two main purposes:

1.  **Frees Up an Active Game Slot:** For servers on the Free Tier, there is a limit of 10 active games. Archiving a completed game removes it from the "active" count, allowing a new game to be created in its place.
2.  **Server Organization:** It formally changes the game's status within Scryarc's database from `active` to `archived`. This is essential for the `/manage_games` dashboard, allowing administrators to easily distinguish between ongoing and completed campaigns.

---
### Who Can Use the Command?

Permissions for this command are straightforward:
* A **Game Master** can archive any game that they are the GM of.
* A server **Administrator** can archive any game on the server.

---
### How to Use the Command

1.  Type `/archive_game` in any channel.
2.  Scryarc will present you with a dropdown menu listing all the active games that you have permission to archive.
3.  Select the game you wish to archive from the list.
4.  You will be asked to confirm your choice.

Once confirmed, the bot will update the game's status in the database and send a confirmation message.

**Please Note:** This command currently only updates the bot's internal records. Future updates may include options to automatically adjust channel permissions to make them read-only for players as part of the archiving process.

---
### Where to Next?
* Need an admin to make a change to an archived game? See the **[[Detailed Guide: /manage_games (Premium)|Detailed Guide: /manage_games]]**.
* Want to start a new campaign? Head back to the **[[Detailed Guide: /new_game]]**.