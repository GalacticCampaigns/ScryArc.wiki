# Detailed Guide: /new_game

The `/new_game` command is the heart of Scryarc. It is the command that allows a user to create a fully-formed game space on your server, complete with dedicated channels and pre-configured permissions, all based on a server-specific blueprint.

The exact behavior of this command depends on how your server administrators have configured the available **Game Templates** and the server's **Game Creation Mode**.

---
### How to Use the Command

To begin, simply type `/new_game` in any channel where you have permission. This will present you with a series of options to define your new game.

---
### Command Options

#### **`template`** (Required)
* **Description:** The first and most important choice. This dropdown menu allows you to select the "blueprint" for your game.
* **Details:** Each template, created by your server's administrators, defines the entire structure of your game space—what channels are created, their names, and their default permissions. Read the description for each template to understand what it provides.

#### **`name`** (Required)
* **Description:** The official name of your game or campaign.
* **Details:** This is a required field and is limited to 100 characters. The name you provide will be used in placeholders to generate channel names.

#### **`access`** (Required)
* **Description:** Sets the visibility of your game for users who are not players.
* **Options:**
    * **`Public`:** Non-players (`@everyone`) will be able to see and read the main game channels.
    * **`Private`:** The game's channels will be completely invisible to anyone who is not explicitly a GM or a player in the game.

#### **`co_gm_1`, `co_gm_2`, `co_gm_3`** (Optional)
* **Description:** Allows you to designate up to three other users as co-Game Masters.
* **Details:** Any user you select here will be granted the full "GM" permission set for the game, as defined in the template you selected.

#### **`player1`, `player2`, `player3`, ...** (Optional)
* **Description:** Allows you to designate the initial players for your game.
* **Details:** When you create the game, Scryarc will automatically handle assigning these players. Based on your server's configuration, the bot will either grant these users a new, game-specific role or give them individual permission overwrites for the channels.

---
### The Creation Process

What happens after you click "Submit" depends entirely on your server's configuration:

* **If the server is in "Open" or "Role-Restricted" mode:** Your game space will be created instantly based on your chosen template. Scryarc will send a confirmation message with links to your new channels.

* **If the server is in "Moderator Approval" mode:** Your request will be sent to the server's moderation team for review. You will receive a private confirmation that your request is pending. If your request is approved, Scryarc will send you a DM to let you know your channels have been created.

---
### Where to Next?
* Need to make changes after a game is created? See the [[Detailed Guide: /manage_games|Detailed Guide: /manage_games]].
* Finished your campaign? Learn how to [[Detailed Guide: /archive_game|Detailed Guide: /archive_game]].