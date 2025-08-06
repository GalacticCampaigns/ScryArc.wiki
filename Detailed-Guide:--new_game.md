# Detailed Guide: /new_game

The `/new_game` command is the heart of Scryarc. It allows users to create a fully-formed game space on your server, complete with dedicated channels and pre-configured permissions. The exact behavior of this command depends on how your server administrators have configured Scryarc using the `/config` command.

---
### How to Use the Command

To begin, simply type `/new_game` in any channel where you have permission. This will open a pop-up form (a Discord Modal) with several fields for you to fill out.

---
### Command Options

Here is a breakdown of each option available in the form:

#### **`name`** (Required)
* **Description:** The official name of your game or campaign.
* **Details:** This is a required field and is limited to 100 characters. The name you provide will be used to generate the channel name based on the server's configured template.

#### **`system`** (Optional)
* **Description:** The tabletop roleplaying game system you will be using (e.g., D&D 5e, Pathfinder 2e, Call of Cthulhu).
* **Details:** This field is optional and can be used as a placeholder in the channel naming template. It helps players quickly identify the type of game being run.

#### **`description`** (Optional)
* **Description:** A brief, one-or-two-sentence pitch for your game.
* **Details:** This description will be used as the topic for the newly created game channel, making it easy for users to see what the campaign is about at a glance.

#### **`private`** (Optional)
* **Description:** If set to `True`, the created game channels will be private and only visible to the Game Master and any players they manually invite.
* **Details:** This determines whether the game is created in the server's public or private game category, as defined by the server administrator.

#### **`max_players`** (Optional)
* **Description:** The maximum number of players you are looking for in your game, including the GM.
* **Details:** This is a purely informational field that can be displayed to potential players. It must be a number between 2 and 20.

---
### The Creation Process

What happens after you click "Submit" depends entirely on your server's configuration:

* **If the server is in "Open" or "Role-Restricted" mode:** Your game channels and role will be created instantly. Scryarc will send a public confirmation message with a link to your new channel.

* **If the server is in "Moderator Approval" mode:** Your request will be sent to the server's moderation team. You will receive a private confirmation that your request is pending. If your request is approved, Scryarc will send you a DM to let you know your channels have been created. If it is denied, you will also be notified via DM.

### Important Notes & Limits

* **Free Tier Limit:** On servers using the free tier of Scryarc, there is a limit of 10 active games. If this limit is reached, you will not be able to create a new game until an old one is archived.
* **Cooldown:** To prevent spam, there is a 30-second cooldown on using the `/new_game` command.

---
### Where to Next?
* Need to make changes after a game is created? See the **[[Detailed Guide: /manage_games (Premium)|Detailed Guide: /manage_games]]**.
* Finished your campaign? Learn how to **[[Detailed Guide: /archive_game]]**.