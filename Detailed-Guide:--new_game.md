# Detailed Guide: /new_game

The `/new_game` command is the heart of Scryarc. It is the command that allows a user to create a fully-formed game space on your server, complete with dedicated channels and pre-configured permissions, all based on a server-specific blueprint.

The exact behavior of this command depends on how your server administrators have configured the available **Game Templates** and the server's **Game Creation Mode**.

---
### Who Can Use This Command?

Access to the `/new_game` command is tiered:
1.  **Discord Guild Administrators:** Any member with Discord's built-in `Administrator` permission can always use `/new_game`.
2.  **Scryarc Game Administrators:** If configured by a server administrator using `/config modify game_admin_role: @YourRole`, members with this designated role can always use `/new_game`.
3.  **Server-Specific Game Creation Mode:** If you do not have either of the above roles, your ability to create a game depends on the server's `game_creation_mode` setting (configured via `/config modify mode:`):
    *   **`Open` mode:** Any server member can use `/new_game`.
    *   **`Role Restricted` mode:** Only members with a specific role (set via `/config modify allowed_role:`) can use `/new_game`.
    *   **`Moderator Approval` mode:** Any server member can initiate a game creation request, but it will require moderator approval before channels are created.

---
### How to Use the Command

To begin, simply type `/new_game` in any channel where you have permission. This will present you with a series of options to define your new game.

---
### Command Options

#### **`template`** (Required)
*   **Description:** The first and most important choice. This dropdown menu allows you to select the "blueprint" for your game.
*   **Details:** Each template, created by your server's administrators, defines the entire structure of your game space—what channels are created, their names, and their default permissions. Read the description for each template to understand what it provides.

#### **`name`** (Required)
*   **Description:** The official name of your game or campaign.
*   **Details:** This is a required field and is limited to 100 characters. The name you provide will be used in placeholders (e.g., `{GameName}`) to generate channel names and topics.

#### **`system`** (Optional)
*   **Description:** The TTRPG system being used (e.g., "D&D 5e", "Pathfinder 2e", "Call of Cthulhu").
*   **Details:** This is an optional field. The system name can be used in channel naming templates (e.g., `{GameSystem}`) or in the channel topic.

#### **`description`** (Optional)
*   **Description:** A brief overview or pitch for your game.
*   **Details:** This description will be displayed in the game's welcome message and can be included in the channel topic.

#### **`private`** (Optional)
*   **Description:** Sets the visibility of your game for users who are not players.
*   **Details:**
    *   **`True` (Private):** The game's channels will be completely invisible to anyone who is not explicitly a GM or a player in the game.
    *   **`False` (Public):** Non-players (`@everyone`) will be able to see and read the main game channels.

#### **`max_players`** (Optional)
*   **Description:** The maximum number of players allowed in your game (including yourself as GM).
*   **Details:** This is an informational field displayed in the game's welcome message. It does not automatically restrict player invitations.

---
### The Creation Process

What happens after you click "Submit" depends entirely on your server's configuration:

*   **If you are a Discord Guild Administrator or a Scryarc Game Administrator:** Your game space will be created instantly based on your chosen template. Scryarc will send a confirmation message with links to your new channels.

*   **If you are not an Admin/Scryarc Admin, and the server is in "Open" or "Role-Restricted" mode:** Your game space will be created instantly if you meet the criteria (e.g., having the allowed role). Scryarc will send a confirmation message with links to your new channels.

*   **If the server is in "Moderator Approval" mode:** Your request will be sent to the server's moderation team for review. You will receive a private confirmation that your request is pending. If your request is approved, Scryarc will send you a DM to let you know your channels have been created.

---
### Where to Next?
* Need to make changes after a game is created? See the [[Detailed Guide: /manage_games|Detailed Guide: /manage_games]].
* Finished your campaign? Learn how to [[Detailed Guide: /archive_game|Detailed Guide: /archive_game]].