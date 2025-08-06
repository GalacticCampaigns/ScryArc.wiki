# Detailed Guide: /config

The `/config` command is the central control panel for Scryarc on your server. It is a powerful, administrator-only command that allows you to customize every aspect of the bot's behavior to fit your community's needs.

All configuration options are managed through subcommands (e.g., `/config mode`, `/config categories`). Only members with the `Administrator` permission can use these commands.

---
### Subcommand: `view`
* **Description:** Displays the current configuration settings for Scryarc on your server.
* **Usage:** `/config view`
* **Details:** This command provides a comprehensive, read-only embed that summarizes all current settings, including the game creation mode, configured channels and roles, the channel naming template, and your server's premium status and game limits. It's the best way to get a quick overview of how the bot is configured.

---
### Subcommand: `mode`
* **Description:** Sets the game creation mode for the server.
* **Usage:** `/config mode type: <Mode>`
* **Options:**
    * **`Open`**: Allows any server member to use `/new_game` to create games instantly.
    * **`Role Restricted`**: Only members with a specific, designated role can create games instantly.
    * **`Moderator Approval`**: All game creation requests are sent to a moderator channel to be approved or denied.

---
### Subcommand: `role`
* **Description:** Designates the specific role that is allowed to create games when the server is in `Role Restricted` mode.
* **Usage:** `/config role role: <@YourRole>`
* **Details:** This command is only necessary if you have set the game creation mode to `Role Restricted`. You must select a single, existing role from your server.

---
### Subcommand: `categories`
* **Description:** Tells Scryarc where to create new game channels.
* **Usage:** `/config categories public: <#Public Category> private: <#Private Category>`
* **Details:** You must specify a category for public games. The category for private games is optional. If a user creates a private game and no private category is set, it will be placed in the public one.

---
### Subcommand: `moderator_channel`
* **Description:** Designates the channel where new game approval requests are sent when the server is in `Moderator Approval` mode.
* **Usage:** `/config moderator_channel channel: <#YourModChannel>`
* **Details:** This command is only necessary for the `Moderator Approval` workflow. The channel must be a standard text channel.

---
### Subcommand: `naming`
* **Description:** Sets the template used for naming all new game channels.
* **Usage:** `/config naming template: <Your Template>`
* **Details:** Your template must include at least one placeholder to be valid.
* **Available Placeholders:**
    * `{game_name}`: The name of the game provided by the user.
    * `{gm_name}`: The server display name of the user creating the game.
    * `{system}`: The TTRPG system provided by the user.

---
### Subcommand: `permissions`
* **Description:** Allows you to view and manage permission profiles for Game Masters.
* **Usage:** `/config permissions`
* **Details:** This command will display a list of the custom permission profiles you have created for your server. A permission profile is a saved set of Discord permissions (e.g., "Manage Messages", "Kick Members") that can be automatically applied to GMs. The creation and management of these profiles will be handled through this command's future interactive components.

---
### Where to Next?
* Now that you're configured, see the user-facing side of things in the **[[Detailed Guide: /new_game]]**.
* Learn how to archive a game with the **[[Detailed Guide: /archive_game]]**.