# First Time Server Setup

Welcome, Administrator! Once Scryarc has been invited to your server, you need to configure it to match your community's specific needs. This guide will walk you through the essential setup commands.

All configuration is handled through the `/config` slash command, which is only usable by members with the `Administrator` permission.

---
### Step 1: Set Your Game Categories

This is the most important step. You need to tell Scryarc where to create the new game channels.

1.  Create at least one category in your server for public games (e.g., a category named "Active Campaigns").
2.  (Optional) Create a second category for private games (e.g., "Private Sessions").
3.  Use the following command:
    * `/config categories`
    * **public:** Select your public games category.
    * **private:** (Optional) Select your private games category.

Scryarc will now know where to place new channels. If a category is ever deleted, Scryarc will automatically create a default one to prevent errors.

---
### Step 2: Choose Your Game Creation Mode

Scryarc offers three distinct modes for managing how new games are created. Choose the one that best fits your server's moderation style.

* Use the command: `/config mode`

#### Mode 1: Open
* **Description:** Allows any server member to use `/new_game` and have their channels created instantly.
* **Best For:** Small, trusted communities.
* **Command:** `/config mode type: Open (Anyone can create games)`

#### Mode 2: Role-Restricted
* **Description:** Only allows members with a specific role to use `/new_game` for instant creation.
* **Best For:** Servers that want to designate specific members as "Approved GMs."
* **Setup:**
    1.  `/config mode type: Role Restricted`
    2.  `/config role role: @YourGMRole`

#### Mode 3: Moderator Approval
* **Description:** The safest mode for large communities. Any user can *request* a new game with `/new_game`, but the request is sent to a private moderator channel where staff must approve or deny it using buttons.
* **Best For:** Large public servers that need to screen new games.
* **Setup:**
    1.  `/config mode type: Moderator Approval`
    2.  `/config moderator_channel channel: #your-mod-channel`

---
### Step 3: Customize Channel Naming

You can define a template for how all new game channels will be named.

* Use the command: `/config naming`
* **template:** Create your desired naming pattern.
* **Available Placeholders:**
    * `{game_name}`: The name of the game.
    * `{gm_name}`: The server display name of the Game Master.
    * `{system}`: The TTRPG system being used.

*Example Template:* `[{system}]-{game_name}` would create a channel named `[dnd-5e]-the-dragon-heist`.

---
### You're All Set!

Your server is now configured. Users who meet the criteria you've set can now use the `/new_game` command to create their campaigns!

---
### Where to Next?
* Curious about more advanced options? Learn about **[[Bot Permission Profiles (Premium)|Bot Permission Profiles]]**.
* Want to see the creation process in action? Check out the **[[Detailed Guide: /new_game]]**.